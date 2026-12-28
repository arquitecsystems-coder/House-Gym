# Forge · Desarrollo de la app

Este documento arranca un chat de **desarrollo de la app** Forge (PWA): funciones nuevas, pantallas, diseño, usuarios, sync o la estructura de los datos. Aquí se describe cómo está construida y cómo se trabaja en ella.

**Primer mensaje sugerido:** "Lee `docs/app.md`. Quiero…". Se abre en una sesión de **Claude Code** con el repo `arquitecsystems-coder/House-Gym`; fuera del repo no hay acceso al código.

**Los ajustes del plan de entrenamiento y los arreglos que bloquean el entrenamiento** (el generador falla, una sugerencia sale mal) se pueden hacer también desde el chat de entrenamiento. Ver `docs/entrenamiento.md`, sección 0.

**El porqué de las reglas de entrenamiento** y el contexto del usuario están en `docs/entrenamiento.md`. Se consultan, pero no se rediscuten aquí.

**Preferencias del usuario:**
- respuestas en español, en modo clínico;
- separar hecho, inferencia y supuesto;
- en las tarjetas de la app, nada de textos largos;
- si pregunta para revisar o pensar, no se toca el código;
- un cambio que pide aplicar se implementa, se valida y se publica en el mismo turno.

**Cómo publicar:**
1. Desarrollar en una rama `claude/…` (la de la sesión).
2. Merge de `origin/main-/-/-(root)`.
3. `node --check` sobre los `<script>` extraídos, más una prueba con Playwright.
4. Push a `main-/-/-(root)` (publica GitHub Pages) y a la rama de trabajo.
5. El usuario actualiza con ↻ update.

Actualizado al 9 dic 2026.

---


## 1. Arquitectura

**Archivos:**
- **`index.html`:** toda la app (HTML + CSS + JS en línea). No tiene build ni frameworks.
- **`sw.js`:** service worker con estrategia network-first.
- **`manifest.json`** e íconos: la PWA "Forge".

**Datos:** `data-samuel.json` en el mismo repo. Es la fuente de verdad del sync. Hay un archivo por usuario: samuel, dolly y nata.

**Sync con la API de GitHub,** usando un token que se pega en Config:
- **↑** sube todo el estado local (`pushToGithub`).
- **↓** descarga y mezcla (`pullFromGithub`). Por registro gana el `timestamp` más reciente; la movilidad mezcla por día.
- **Orden:** push antes que pull. Si es al revés, un remoto vacío pisa lo local.

**Deploy:**
- GitHub Pages publica desde la rama `main-/-/-(root)`.
- El desarrollo va en una rama `claude/…`; cada cambio se fusiona y se sube a las dos.
- **↻ update** trae el `index.html` nuevo sin reinstalar la PWA.

**Validación antes de cada push:**
- extraer los `<script>` y correr `node --check`;
- pruebas con Playwright: Chromium ya está instalado, con `NODE_PATH=$(npm root -g)` y el servidor `python3 -m http.server 8765`.

## 2. Modelo de datos del entrenamiento

- **Registro de serie:** `registros["M8-S3-b-Sentadilla (barra + cuña)-2"] = {peso, reps, rir, checked, timestamp}`.
  - Formato de la clave: `{meso}-S{semana}-{día}-{nombre}-{serie}`.
  - El peso puede venir con coma decimal ("87,3").
- **Mesociclo:**
  - `MESOCICLOS[clave] = {label, semanas: 6, fechas[6], modelo: "doble_progresion", mancuernas?, flotante?, dias[{key,label,titulo}], plan{dia: [ejercicio]}}`.
  - El pico es la semana `semanas - 1` y la descarga, la última.
  - Los mesociclos generados llevan además `generado` y, por ejercicio, `mejorE1` y `sinMejora`.
  - La semana y el día que se abren salen de `fechas`, comparando con la fecha real.
- **Ejercicio:**
  - **campos base:** `{nombre, series, rol, semanas[6], prog?, ancla?, ref?, inc?, clase?, variantes?, info?, equipo?}`;
  - **el texto de `semanas[i]`:** define el rango ("x 8-12") y el peso de arranque ("45 lb x 8-12", "73.4kg x 5");
  - **el motor de progresión, en `prog`:**
    - `prog.tipo = "lineal"`, con `reps, inc, cierre: "amrap"|"triple", ref{peso, reps, rir, label}`;
    - `prog.tipo = "rir"`, con `reps, rirPlan[5]`;
    - `prog.tipo = "respaldo"`, con `de, reps, pct`;
    - sin `prog`: doble progresión.
- **Usuario:** `USUARIOS.samuel.mesociclos` es la lista de mesociclos visibles.

## 3. Motor de progresión

| Función | Qué hace |
|---|---|
| `combinarDiscos(objetivo, min, max)` | La carga cargable más cercana, con barra, discos de 5 kg y un par de cada microdisco. Devuelve el total y el texto ("65kg en barra + par 2.5lb") |
| `analizarLineal` | Motor lineal (4.1). Devuelve sugerencia, peso de hoy y fase: subida, test, reinicio o fin |
| `analizarRir` | RDL (4.2) |
| `analizarRespaldo` | Respaldo de la banca (4.5) |
| `sugerenciaMancuerna` | Salto de perilla (4.3) |
| `sugerenciaProgresion` | Elige el motor; para las anclas, añade en el pico la comparación con la referencia |
| `chipsSemanas` | Chips de las semanas: pasadas = lo registrado; futuras = proyección desde el peso real |
| `claseEjercicio` | Básico, ancla o accesorio, que decide el descanso: 180, 150 o 120 s, ajustables en Config |
| `fmtSeries` | Muestra lo registrado en kg, en lb (perilla) o con el nombre de la variante. Sin peso anotado muestra igual las reps ("x 13/11/9") |
| `rirObjetivo` | RIR objetivo por tipo y semana (mesociclos con `rirObjetivo: true`) |
| `generarSiguienteMeso` / `generarEjercicio` | Generador (sección 4) |
| `registrarMesosGenerados` | Suma a `MESOCICLOS` los generados guardados (al abrir la app y tras cada ↓) |

**Todos los mensajes de carga muestran los discos,** incluido "Mantén X". Si es mancuerna, muestran la perilla ("25 lb · 11.3 kg").

**Reglas que conviene recordar:**
- **La primera semana registrada del bloque es calibración:** un fallo repite el peso y no cierra la subida.
- **En los lineales,** una serie 2+ por debajo del mínimo del RIR objetivo mantiene el peso.
- **En el RDL:**
  - si se cumplió el RIR, el peso nunca baja;
  - en las semanas que repiten el RIR objetivo (S2, S4), sube +1.13 kg.
- **Sin peso anotado,** la doble progresión asume el último peso del bloque (o el de arranque) y avisa "anótalo".
- **Peso corporal en mancuerna ajustable:** se anota 0. No sugiere perilla hasta el tope del rango.
- **`opcional: true`** (nórdico inverso): no cuenta para `diaCompleto` ni genera avisos en el generador.
- **Días flotantes (`flotante: true`):** al abrir la app se muestra el primer día de la semana sin completar.
- **Reiniciar bloque:** `reiniciarBloque()` no borra nada. Guarda la hora en `reinicios[meso]`, que viaja en el sync, y `regVigente()` oculta los registros anteriores de ese bloque. Todas las lecturas de registros de sesión deben usar `regVigente`.
- **Reps sin peso en un lineal:** esa semana no cuenta para la progresión (antes rompía `combinarDiscos`).

## 4. Generador de mesociclos (M9 en adelante)

**Objetivo:** que la app arme sola el bloque siguiente a partir de los datos del anterior. El chat queda para **revisar** lo que generó, no para escribirlo.

### 4.1 Cuándo y dónde

- **Lugar:** Config > Generador.
- **Cuándo:** el botón se habilita con datos del pico (S5) del último mesociclo. Avisa si el pico no tiene registros.
- **Qué produce:** el mesociclo siguiente (M8 → M9). Usa los mismos días y ejercicios, con pesos, referencias y fechas nuevas. Las fechas son 6 semanas seguidas desde el lunes siguiente al fin del bloque anterior.
- **Dónde lo guarda:** como **datos**, no como código.
  - En local va en `mesos-generados`.
  - En el sync va en la clave `mesociclos` de `data-samuel.json`.
- **Al abrir la app:** los mesociclos generados se suman a `MESOCICLOS` y a la lista del usuario.
- **Lo que queda en código:** del M1 al M8. Los generados conviven con ellos.
- **Quién lo ve:** solo aparece para usuarios con `tieneEquipo` (hoy, Samuel).
- **Fechas:** pueden llevar el año al final ("4–9 ene 2027"); sin año se asume 2026. Ojo: el M9 caería del 21 dic al 30 ene, con Navidad y Año Nuevo en las S1-S2.

### 4.2 Reglas, por motor

| Motor | Arranque del bloque nuevo | Nueva `ref` |
|---|---|---|
| **Lineal** | Mejor 1RM estimado del bloque → reps objetivo a **RIR 3** → redondeo hacia abajo a carga real | La mejor serie del bloque (peso, reps, RIR) |
| **RIR (RDL)** | 1RM estimado promedio de la mejor sesión → 5 reps al RIR de la S1 → hacia abajo | — |
| **Respaldo** | Se copia: sale solo de la serie pesada | — |
| **Ancla** | Doble progresión: último peso; si llegó al tope en todas las series, una subida | La mejor serie del bloque |
| **Doble progresión (barra)** | Último peso registrado; si llegó al tope, +`inc`; si la primera serie quedó bajo el mínimo, recalibra | — |
| **Doble progresión con kg sin barra** (crunch) | Se mantiene el peso; si llegó al tope, avisa "subir carga a mano" | — |
| **Mancuerna ajustable** | Misma regla de la perilla (`sugerenciaMancuerna`) | — |
| **Con variantes** (dragon flag) | Último nivel registrado | — |
| **Sin carga** (nórdico) | Se copia | — |

**La semana de descarga se escribe sola:** ~70% del arranque en los básicos lineales y el respaldo, ~75% en el resto, con las reps mínimas. El dragon flag baja un nivel.

**El generador también avisa** (avisa, no decide):
- **Estancamiento:** el mejor 1RM estimado del bloque no mejoró contra el anterior.
  - **Contra qué se compara:** la `ref` (básicos y anclas); si no hay `ref`, el `mejorE1` que el generador guarda en cada ejercicio; si tampoco hay, el mejor del bloque anterior por nombre.
  - **Por nombre no compara** cuando el nombre se repite en el bloque (curl y francés: ancla en A y técnico en C), ni con mancuernas de unidades distintas.
  - **Un bloque sin mejora:** aviso. **Dos seguidos** (marca `sinMejora`): cambiar variante o rango.
- **Sin datos:** un ejercicio sin registros en el bloque queda con su arranque anterior, marcado.
- **Adherencia:** sesiones hechas contra planeadas.

### 4.3 Lo que no hace, a propósito

- **No cambia ejercicios.** Equipo nuevo, una lesión o un estancamiento repetido quedan a criterio humano. Para eso está la revisión.
- **No cambia el volumen** ni la estructura de los días.

### 4.4 Resumen para revisar

Cada mesociclo generado guarda `generado = {desde, fecha, resumen[], avisos[], adherencia}`. Cada línea del resumen dice:
- ejercicio;
- arranque anterior → nuevo;
- en qué se basa;
- el motivo.

Ese resumen se ve en Config y viaja en `data-samuel.json`.

## 4b. Otros módulos

**Movilidad** (vista interna `rehab`; los ids no se renombran porque romperían el storage y el sync):
- **Ejercicios:** en `REHAB_EJERCICIOS`, con `desde`/`hasta`. Los retirados van a `REHAB_LEGACY` para no castigar los días pasados.
- **Progresión:** `rehabEstado` repasa el historial; 5 sesiones completas suben un nivel. `prog.cargas` repite el ciclo de niveles con cada carga o variante.
- **Cronómetro por fila:** `rehabCronometro` usa `startTimer(seg, label, onDone, onCancel)`. Al terminar marca el objetivo; si se corta, guarda `timerTranscurrido()`. Respeta la pausa.
- **Mediciones:** con fecha editable.
- **Pull:** mezcla por día con `_ts` (`mergeRehabDatos`).

**Cut:**
- **`calcPlanCut`** es la fuente única del asistente, la edición y "Reiniciar fechas". Calcula:
  - el % de grasa con los 7 pliegues;
  - el FFMI y el FFMI normalizado;
  - la ganancia de masa magra (`CUT_FFMI_GANANCIA`, sin factor por % de grasa: decisión del usuario; no reintroducirlo sin que lo pida);
  - un calendario semana a semana que baja (grasa − músculo).
- **"Reiniciar fechas"** guarda el plan anterior en `datos.historial`.
- **`setup.ts`:** en el pull, el setup local más nuevo gana junto con sus semanales.

**Demos animadas** (todos los usuarios, solo en su mesociclo activo, `demoVisible`):
- Botón ▶ grande a la derecha de la tarjeta: GIF ilustrado de ExerciseDB (enlazado desde `static.exercisedb.dev`, carga al abrir), más el enlace "Buscar GIF ↗".
- Mapa `DEMOS` (nombre sin tildes → id o lista de ids) o `ej.demo`. Sin entrada, solo el enlace. Verificar que el id tenga GIF (algunos dan 404). Detalle en `CLAUDE.md`.

**Tarjetas de ejercicio:** no se pliegan (se quitó `toggleCard`); sin el contador "4s" (eran series y repetía la línea de abajo); el RIR de la sesión va en una pastilla al lado del nombre (`rirPillHtml`).

**Series de aproximación** (Samuel, `aproximacion: true`; ensayo en el MC desde el 22 dic):
- El botón ↗ reemplaza al GIF. `apxSeries` las calcula desde el peso de trabajo de hoy, con la regla por patrón de movimiento (`APX_PATRON`, `apxTipo`): completa, corta o nada. `ej.aproximacion` permite fijar una rampa escrita.
- Los check van solo en memoria y arrancan un descanso corto. Detalle y esquemas en `CLAUDE.md`.

**Temporizador:**
- Descanso por clase: básico 180, ancla 150, accesorio 120 s, ajustables en Config.
- `startTimerForKey` lee la clave `{meso}-S{w}-{día}-{nombre}-{serie}`: el día está en `parts[2]`.

## 5. Flujo con Claude: la app decide y el chat revisa

1. Se termina el bloque, registrando el pico completo.
2. En la app: Config > Generador > **Generar**, y después **↑**.
3. En una conversación nueva: "revisa el M{n} generado". Claude lee:
   - `docs/entrenamiento.md`;
   - `CLAUDE.md`;
   - `mesociclos.M{n}.generado` en `data-samuel.json`.
4. Claude da su veredicto: está bien o hay que cambiar algo. Los cambios son de criterio humano (ejercicio, volumen, lesión).
   - **Si hay ajustes:** se editan los datos del mesociclo generado, o se cambia una regla del generador y se regenera.

**Objetivo de fondo:** que el sistema sea autorregulado. La app mide (1RM estimado, RIR, kilos totales, adherencia), aplica las reglas y genera el bloque. Claude interviene solo donde hace falta juicio:
- estancamientos de dos bloques;
- cambios de equipo o de lesión;
- desequilibrios de volumen;
- datos sospechosos, como series sin anotar o un RIR inflado.

## 6. Errores ya resueltos (no reintroducir)

- **Caracteres en el JS:** el guion largo (—), el guion medio (–) y las comillas invertidas anidadas dentro de una plantilla de texto rompen el JS. Validar siempre con `node --check`.
- **Fechas:** se arman con `new Date(año, mes-1, día)`, nunca con un texto "YYYY-MM-DD". Ese formato se lee en UTC y en Colombia corre las fechas un día.
- **Vistas nuevas:** van en tres lugares: el botón del bottom-nav, el array de clases activas y la rama de `render()`.
- **Pull de movilidad:** mezcla por día con `_ts`, no pisa lo local.
- **Clon superficial del repo:** si el merge dice "unrelated histories", correr `git fetch --deepen=1000`.
- **Push rechazado** porque la app subió datos mientras tanto: `git fetch`, merge de `origin/main-/-/-(root)`, otra vez `node --check`, y push.
- **Datos del usuario:** no editar `data-samuel.json` a mano salvo que se pida. Si se edita, se pisa con el próximo ↑ de un dispositivo que no haya hecho ↓.
- **Temporizador (13 nov):** la clave se leía en la posición equivocada y siempre daba 180 s.

## 7. Checklist para un chat de cambios en la app

1. Leer `CLAUDE.md` y este documento. Para el porqué de las reglas de entrenamiento, ver `docs/entrenamiento.md`; no hace falta repetirlo aquí.
2. Datos: `git show "origin/main-/-/-(root)":data-samuel.json`. Los registros del entrenamiento están en `registros`.
3. Para revisar un bloque:
   - 1RM estimado por ejercicio y sesión completa (reps y kilos totales), contra el bloque anterior;
   - adherencia;
   - series sin anotar;
   - RIR 0 en el RDL.
4. Antes de cambiar código: `node --check`, una prueba con Playwright, y push a `main-/-/-(root)` y a la rama de trabajo.
5. **Preferencias del usuario:**
   - respuestas en español, en modo clínico y sin complacencia;
   - separar hecho, inferencia y supuesto;
   - en la app, nada de textos largos en las tarjetas;
   - si pregunta para revisar o pensar, no se toca el código.
