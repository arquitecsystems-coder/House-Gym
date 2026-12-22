# Forge · Entrenamiento de Samuel

Este documento arranca un chat **solo de entrenamiento**: macrociclo, revisión de sesiones y bloques, movilidad y composición corporal.

## 0. Al abrir este chat

**Primer mensaje sugerido:** "Lee `docs/entrenamiento.md` y dime cómo voy."

**Dónde abrirlo:** en una sesión de **Claude Code** (claude.ai/code o la terminal) con el repo `arquitecsystems-coder/House-Gym`. Ahí `CLAUDE.md` se carga solo, y se pueden leer los datos y el código.
- **En un chat normal de claude.ai con GitHub conectado:** sirve para **revisar y decidir** si se agregan este documento, `CLAUDE.md` y `data-samuel.json`.
  - `CLAUDE.md` no se carga solo: hay que agregarlo.
  - Los datos son una foto del momento en que se sincronizaron: hay que volver a sincronizar para ver lo último.
  - Para editar mesociclos o arreglar la app hace falta Claude Code, porque ahí se puede probar antes de publicar.
- **Si este documento llegó pegado o adjunto a un chat sin el repo:** Claude no tiene acceso a los datos actualizados ni a la app. Tiene que decirlo, trabajar solo con lo que el usuario le dé, y no suponer registros que no ve.

**Qué hace Claude al empezar, antes de responder:**
1. Leer este documento y `CLAUDE.md`.
2. Bajar los datos actuales (sección 11) y ubicar en qué mesociclo, semana y día va el usuario.
3. Revisar los pendientes (sección 10) y lo registrado desde la última actualización de este documento:
   - sesiones hechas;
   - series sin peso o sin RIR;
   - fallos;
   - días que faltaron.
4. Responder con el estado y lo que toca. Si algo de este documento quedó desactualizado, corregirlo al final del chat.

**Qué cambios se hacen en este chat y cuáles no:**

| Tipo de cambio | ¿Aquí? | Ejemplos |
|---|---|---|
| **Del plan de entrenamiento** | **Sí** | Ajustar un mesociclo (ejercicios, series, rangos, arranques), corregir o editar el M{n} que generó la app, cambiar una regla de progresión porque no funciona para el usuario |
| **Arreglos que bloquean el entrenamiento** | **Sí** | El generador falla o propone algo absurdo, una sugerencia de peso sale mal, un ejercicio no se registra o no se muestra |
| **Funciones nuevas o cambios de la app como producto** | **No: van al chat de la app** (`docs/app.md`) | Una pantalla o módulo nuevo, cambiar cómo se ven los usuarios, el diseño, el sync, el multiusuario |

**Cuando aquí se toca el código:** se siguen los pasos de publicación de `docs/app.md` (validar, probar y publicar). Además se actualizan este documento y `CLAUDE.md` con el cambio y su porqué. Si la duda es "¿esto es entrenamiento o producto?", decide el motivo: si nace de cómo entrena el usuario, va aquí.

**Leer la app** (datos, reglas y lo que generó) está en la sección 11.

Convenciones: **Hecho** = medido o registrado. **Inferencia** = conclusión razonada a partir de los hechos. **Supuesto** = valor elegido para avanzar, que se corrige con el primer registro.

**Preferencias del usuario:**
- respuestas en español, en modo clínico y sin complacencia;
- separar hecho, inferencia y supuesto;
- cerrar con un plan concreto;
- si pregunta para revisar o pensar, no se cambia nada.

Actualizado al 22 dic 2026: M8 cerrado y revisado (sección 9); corre el **MC**, miniciclo de calibración del 22 dic al 4 ene (sección 9.1); el M9 arranca el 5 de enero y **no se construye hasta tener los datos del MC**.

---

## 1. Contexto del atleta

- **Usuario:** Samuel. Entrena en casa y vive en Colombia (UTC-5).
- **Lesión:** fractura trimaleolar del tobillo izquierdo, operada el 1 feb 2026. Sigue con la placa y los tornillos del maléolo lateral.
  - **Hecho:** la dorsiflexión izquierda está limitada.
  - **Hecho:** en la sentadilla usa una **cuña bajo el talón izquierdo**. Sin ella, el cuerpo compensa abriendo la postura (sumo funcional).
- **Hombro:** el derecho limita en rotación interna, al llevar el brazo por detrás de la espalda desde abajo.
- **Adherencia real:** el objetivo son 4 días. En el M7 salieron 4.2/semana; en el M8, **2.8** (17 sesiones A-D en 6 semanas), y 3.0 incluso antes de la mudanza. El M8 coincidió con la búsqueda de vivienda rural (visitas a 2-3 h de Jamundí) y con la mudanza, así que el déficit es circunstancial y no una línea base nueva. **El MC lo prueba:** si no sostiene 4 días en dos semanas sin progresión y con cargas moderadas, el M9 se diseña para 3.
- **Densidad por sesión:** el M7 movía 42 series/semana en 10.2 por sesión; el M8, 45 en **15.8**. Mismo volumen semanal, sesiones 55% más largas. De ahí las dos horas del día A contra un techo declarado de 45-55 min.
- **Sesiones:** largas lo agotan. Tope de **~45-55 min**.
- **Fase:** cutting en curso (módulo Cut de la app). Ver la sección 8.
- **Nivel:** intermedio. Con el método Nippard progresa semana a semana en los básicos, pero ya no de forma lineal indefinida.

## 2. Equipo

La fuente única es el objeto `EQUIPO` en `index.html`, visible en Config > Equipo.

**Barra y discos:**
- Barra de 15 kg.
- El disco en kg más chico es de 5 kg, así que la carga en kg sube de 10 en 10: 15, 25, 35…
- **Un par** de cada microdisco: 0.5 / 1.25 / 2.5 / 5 lb, que suman +0.45 / +1.13 / +2.27 / +4.54 kg. Se combinan entre sí.
  - Ejemplo: 60 kg = 55 + par de 5 lb + par de 0.5 lb.
  - El máximo con todos los microdiscos es +8.39 kg. Por eso a veces el siguiente peso cargable salta un poco más de lo pedido.

**Mancuernas:**
- Ajustables Sportfitness de 10-90 lb, que llegaron el 26 oct 2026.
- Posiciones de la perilla (lb): 10, 15, 20, 25, 28.5, 33, 41.5, 45, 50, 55, 60, 65, 70.5, 75, 80, 85, 90.
- Saltos de ~2.3 kg, salvo dos tramos:
  - 25 → 28.5 → 33, más finos;
  - 33 → 41.5, que son +3.9 kg (+26%).
- Antes había pares fijos de 5/10/20 kg, que solo permitían progresar por reps.

**Otros:** hay bandas de asistencia para dominadas. No hay dónde anclar una banda horizontal, así que todo lo que necesite anclaje queda descartado.

## 3. Medición: cómo se juzga el progreso

- **1RM estimado con Epley, sumando el RIR:** `e1RM = peso × (1 + (reps + RIR) / 30)`. Es la métrica común para comparar semanas y bloques con distintos pesos y reps.
  - Por encima de ~15 reps pierde precisión. En laterales a 18-20 reps es solo orientativo.
- **RIR** (reps en reserva) se anota en cada serie, de 0 a 4. Si no se anota, la app asume uno: 0 en los tests, o el planeado en el RDL. Sin RIR la app subestima.
- **Comparar sesiones completas, no solo la mejor serie.** Corrección del 28 oct, que el usuario tenía razón en pedir: además del mejor e1RM se miran las reps y los kilos totales de la sesión.
  - Ejemplo: sentadilla del pico M6 = 795 kg. Pico M7 = 950 kg (+19%), con 95 kg en las tres series a RIR 1, cuando en el M6 salía una sola al fallo.
- **Estancamiento:** dos bloques seguidos sin mejorar el 1RM estimado → cambiar variante o rango. No se aplica a un solo bloque flojo.

## 4. Reglas de progresión

Hay cuatro motores. Cada ejercicio usa uno según su clase.

### 4.1 Básicos pesados: progresión lineal (banca 1×5, Pendlay 3×8, sentadilla 3×3)

**Peso:** reps fijas, y el peso sube cada semana un incremento fijo (`inc`). Se calcula desde el **último registro real**, no desde el calendario: si se salta una semana, el peso no avanza solo.

**Regla del RIR**, cuando la semana sale completa:

| Lo que pasó | Siguiente semana |
|---|---|
| RIR 4+ en todas las series | Doble subida |
| Última serie a RIR 0 | Se mantiene el peso una semana |
| Cualquier otro caso | Subida normal |

**Tolerancia a fallos:**
- Falta **1 rep**, y es la primera vez: se repite el peso.
- Faltan **2+ reps**, o es el segundo fallo: **se cierra la subida solo de ese ejercicio.** La semana siguiente es test:
  - **AMRAP** (máximas reps) con el último peso completado;
  - o **triple pesado** (máximo × 3 a RIR 0-1) si el ejercicio tiene `cierre: "triple"`, como la sentadilla.

  El resultado se compara por 1RM estimado contra la referencia (`ref`) del bloque anterior.
- **Después del test** la subida se **reinicia** desde ese 1RM, con las reps objetivo a RIR 2, hasta el pico. En esa segunda subida un fallo solo repite el peso.
- **Si nunca falla,** el test es en el pico (S5).

### 4.2 RDL: reps fijas a 5 con RIR planeado por semana

- **RIR por semana:** S1-S2 a RIR 3, S3-S4 a RIR 2, S5 a RIR 1.
- **Peso:** sale del 1RM estimado promedio de la última sesión, redondeado **hacia abajo** a una carga real.
- **Corrección del M8:** si se cumplió el RIR planeado, el peso **nunca baja**. En el M7 el redondeo hacia abajo lo dejó 4 semanas en 65-66.5 kg.
- **Corrección del 24 nov:** en una semana que repite el RIR objetivo de la anterior (S2 y S4), si se cumplió el RIR, sube **+1.13 kg**.
  - **Por qué:** el peso salía solo del 1RM estimado, y un RIR anotado en números enteros no detecta mejoras de 1-2 kg. Repetía el peso aunque hubiera progreso.
- **Límite duro: nunca RIR 0.** Es redondeo lumbar bajo carga máxima. En la S5 del M7 la tercera serie fue a RIR 0: en el M8, si la serie va a quedar en RIR 0, se corta en la rep anterior.

### 4.3 Doble progresión (el resto de los ejercicios con carga)

- **Funcionamiento:** cada ejercicio tiene un rango de reps (ej. 8-12). Se sube carga solo cuando **todas** las series llegan al tope. Al subir, las reps vuelven al mínimo.
- **Recalibración:** si la primera serie queda por debajo del mínimo, se recalcula el peso desde el 1RM estimado, para el mínimo a RIR 2.
- **Incrementos en barra:**
  - curl y francés: +1.13 kg;
  - banca pausada: +1.13 kg;
  - el resto: +2.27 kg.
- **Mancuernas ajustables** (desde el M8): se anotan **en libras**, el número de la perilla. Se sube a la siguiente posición cuando la serie más floja predice, por Epley, al menos el mínimo del rango con ese peso. La app dice cuántas reps hacen falta.
  - Ejemplo: pullover 33 lb × 20/20/19 → "21+ reps para subir a 41.5".

### 4.4 Anclas (curl barra y press francés)

- **Qué son:** el indicador de fuerza de brazo, medido bloque a bloque. Cumplen para el brazo el papel que la banca cumple para el pecho.
- **Funcionamiento:** doble progresión en un rango estrecho (6-8).
  - Con RIR 4+ en todas las series al llegar al tope: **doble subida**.
  - En el pico (S5), la app dice cuántas reps superan la referencia del bloque anterior.
- **Sistema por músculo, igual para bíceps y tríceps:**
  - **Ancla** pesada 3×6-8 en el día A;
  - **el mismo ejercicio técnico** 2×10-15 en el día C, con ejecución estricta;
  - **accesorio** 2 series en B/D: martillo para bíceps, copa a una mano para tríceps.

### 4.5 Respaldo de la banca

- **Estructura:** banca 1×5 pesada (lineal) + 2×8 de respaldo.
- **Peso del respaldo:** **85% del peso que toca ese día** en la serie pesada, redondeado hacia abajo. Si la pesada sube, el respaldo sube solo.
  - **Antes era el 92%:** en la S1 del M8 salieron 5 y 6 reps en vez de 8.
  - **Si la primera serie de respaldo ya queda en RIR 1,** la segunda va con una rep menos. No se lleva al fallo.

### 4.6 RIR objetivo por semana (desde el 13 nov)

Cada tarjeta muestra el RIR en el que debería quedar la serie esa semana.

| Tipo | S1 | S2 | S3 | S4 | S5 (pico) | S6 |
|---|---|---|---|---|---|---|
| Básicos lineales | 3 | 2-3 | 2 | 1-2 | Test | 4+ |
| Respaldo | 2-3 | 2-3 | 2-3 | 2-3 | 2 | 4+ |
| Anclas | 2 | 2 | 1 | 1 | 0-1 | 4+ |
| Técnicos | 2 | 2 | 2 | 2 | 1-2 | 4+ |
| Secundarios | 1-2 | 1-2 | 1-2 | 1-2 | 1-2 | 4+ |
| Accesorios | 0-1, la última al fallo | | | | | |

**Por qué los básicos no van al fallo:** el peso sube cada semana con reps fijas, así que el RIR baja solo hasta el pico.

**Accesorios al fallo en la última serie** (powerbuilding, decisión del usuario).
- **Hecho (meta-análisis recientes):** entrenar al fallo y quedarse a 1-2 reps da una hipertrofia parecida, pero el fallo cuesta más fatiga.
- Por eso el fallo va solo en la última serie, no en todas.

**Reglas asociadas:**
- **En los lineales:** si una serie queda 2 o más reps por debajo del objetivo, se mantiene el peso.
- **La primera semana del bloque es calibración:** un fallo repite el peso y no cierra la subida.

## 5. Historia de los bloques

- **M4-M6:** varias estructuras (full body, push/pull/legs).
  - **Referencias del M6** que se usaron en el M7:
    - banca 65×8;
    - Pendlay 70×4;
    - sentadilla 95×3 a RIR 0 (antes de la lesión: 115×2);
    - francés 35×6.
  - **Dato corrupto:** el hip thrust del M6 (25×9) no es confiable; en el M5 hacía 32.5 kg.
- **M7** (28 sep - 7 nov): push / pull / pierna × 2, 6 días en el papel.
  - En la práctica se hicieron **4 días**: lunes, martes, miércoles y jueves.
  - Introdujo la progresión automática (sección 4).

### 5.1 Resultados del M7 (hechos, en 1RM estimado)

| Ejercicio | Inicio → pico | Cambio | Lectura |
|---|---|---|---|
| Press banca | ~84 → **~90** (75×5 RIR 1) | **+7%** | Funcionó la apuesta neural |
| Remo Pendlay | ~74.5 → **~80** (60×9 RIR 1) | **+7.4%** | Supera por primera vez al M6 (~79.3) |
| Sentadilla (cuña) | ~99 → **~111** (95×4 RIR 1, 95×3, 95×3) | **+12%** (+6% contra el M6) | Sesión +19% en kilos totales. Está a ~90% de antes de la lesión |
| RDL | ~82 → ~86 (70×6/5/5) | **+3% en la mejor serie**, +7% en kilos totales contra el M6 | Mejora moderada y real. No está estancado |
| Hip thrust | ~53 → **~63** (45×12/10, sin RIR) | **+18%** | Hecho solo 3 de 5 semanas |
| Curl barra | ~38 → ~41 (30×11) | **+8%** | Ancla que funciona |
| Press francés | ~39 → ~40 | Plano; por debajo del M6 (~42) | 2 series directas por semana: volumen insuficiente |
| Inclinado con barra | ~74.8 → ~74.8 | **0%** | Se reemplaza por mancuernas |
| Remo supino | ~78.8 → ~80.2 | +1.8% | Se reemplaza por remo a una mano |
| Pullover | 10 kg ×20 → **33 lb ×12×3** | Cambio de equipo | Carga real por primera vez |
| Dragon flag | Tuck en todo el bloque (registrado como "negativas") | — | Ver 6.6 |

**Jueves S5 del M7 (hecho):** cayó respecto al jueves S4.
- Banca 55×15/15/12 → 55×15/10/9.
- Inclinado 47.5×11×3 → 45×8×3.

**Inferencia:** es fatiga acumulada después de la semana pico. Confirma que la descarga de la S6 hace falta.

## 6. El M8 (9 nov - 19 dic 2026)

### 6.1 Estructura

- **4 días que flotan** en la semana, siempre en el mismo orden: **A → B → C → D**.
- Así entre los dos días de torso siempre hay uno de pierna, aunque entrenes 4 días seguidos.
- La app abre el primer día de la semana que esté sin completar.
- **Duración:** ~45-55 min por sesión.

| Día | Ejercicio | Series × reps | Arranque | Motor |
|---|---|---|---|---|
| **A · Torso pesado** | Press banca | 1×5 | 73.4 kg | Lineal +1.13, ref M7 75×5 RIR 1 |
| | Press banca respaldo | 2×8 | 67.3 kg | 85% de la pesada (era 92%) |
| | Remo Pendlay | 3×8 | 59.5 kg | Lineal +1.13, ref M7 60×9 RIR 1 |
| | Press inclinado con mancuernas | 3×8-12 | 45 lb | Doble progresión, perilla |
| | Curl barra (**ancla**) | 3×6-8 | 31.1 kg | Ancla, ref M7 30×11 |
| | Press francés (**ancla**) | 3×6-8 | 31.1 kg | Ancla, ref M6 35×6 |
| **B · Pierna pesada** | Sentadilla con cuña | 3×3 | 91.8 kg | Lineal +2.27, triple al cierre, ref M7 95×4 RIR 1 |
| | RDL | 3×5 | 67.3 kg | RIR planeado 3-3-2-2-1 |
| | Elevación lateral | 3×12-20 | 20 lb | Perilla |
| | Curl martillo | 2×8-15 | 25 lb | Perilla |
| | Elevación de talón a una pierna | 3×6-15 | Peso corporal (anotar 0) | Izquierda excéntrica (ver 6.3, punto 8) |
| | Dragon flag | 3×6-10 | Nivel 3 (muslo a 90°) | Por nivel (6.6) |
| **C · Torso técnico** | Banca pausada (1-2 s en el pecho) | 3×6-8 | 62.3 kg | Doble progresión +1.13 |
| | Remo a una mano | 3×8-12 por lado | 50 lb (**supuesto**) | Perilla |
| | Aperturas | 3×10-20 | 20 lb (**supuesto**) | Perilla |
| | Pullover | 3×10-15 | 33 lb | Perilla |
| | Curl barra técnico | 2×10-15 | 25 kg | Doble progresión |
| | Press francés técnico | 2×10-15 | 25 kg | Doble progresión |
| **D · Pierna volumen** | Búlgara | 3×8-12 | 25 lb (**supuesto**) | Perilla; reps de la pierna izquierda |
| | Hip thrust | 3×8-12 | 45 kg | Doble progresión |
| | Nórdico asistido | 3×5-8 | Banda | Reps, después menos asistencia |
| | Nórdico inverso (**opcional**) | 2×6-10 | Banda (70 lb al inicio) | No cuenta para dar el día por completo |
| | Elevación lateral | 3×12-20 | 20 lb | Perilla |
| | Copa a una mano | 2×10-15 | 25 lb (**supuesto**) | Perilla |
| | Elevación de talón a una pierna | 2×6-15 | Peso corporal | Igual que en B |
| | Crunch | 2×12-20 | 20 kg | Doble progresión |
| **G1 · G2 · G3 · Gemelo izquierdo** (desde la S5; la misma sesión en cada día sin entreno, ~10 min) | Isométrico arriba, solo izquierda | 4×20-30 s | Peso corporal | Segundos en la casilla de reps; con 30 s en las 4, mancuerna |
| | Parciales desde el piso, solo izquierda | 3×máx | Peso corporal | Hasta donde suba; anotar la altura en la nota |
| | Sóleo sentado con el talón colgando | 3×12-15 | 45 lb | Perilla |

**Descarga (S6):** ~60-75% de la carga y menos reps.

### 6.2 Cómo salieron los arranques

**Básicos:** el 1RM estimado del pico, llevado a las reps objetivo con RIR 2-3.
- Sentadilla: ~111 a 3 reps con RIR 3 → 92.3 → **91.8** cargable.
- Banca: ~90 a 5 reps con RIR 2 → ~73.
- Pendlay: ~80 a 8 reps con RIR 2 → ~60 → **59.5**.

**Anclas:**
- Curl: 1RM ~41 → **31.1 kg**.
- Francés: 1RM M6 ~42 / M7 ~40 → 31.1 kg.

**Mancuernas sin datos** (supuestos): la primera sesión calibra. Si la primera serie no llega al mínimo, la app baja la perilla.

### 6.3 Decisiones y por qué

1. **Banca 1×5 + 2×8, no 3×5.**
   - **Hecho:** el mejor estímulo histórico vino de series a más reps (3×15).
   - **Inferencia:** el fallo técnico a 5 reps resta volumen de calidad.
   - Una sola serie pesada mide la fuerza; las de respaldo dan volumen sin llegar al fallo técnico.
2. **Punto débil de la banca:** la salida del pecho, con la barra yéndose hacia los pies.
   - Por eso la **banca pausada** va en el día C.
   - **Recomendación:** grabar la serie de lado.
3. **Inclinado con mancuernas en A y aperturas en C, no uno en lugar del otro.**
   - El press **transfiere a la banca**.
   - Las aperturas cargan el pecho estirado, que es justo la posición del punto débil.
   - **Hecho:** hay evidencia emergente a favor de entrenar en posición larga, y para pecho todavía es limitada.
   - **Cuidado:** bajar solo hasta un estiramiento cómodo, por el hombro derecho.
4. **Tríceps:** el francés se estancó por volumen (2 series directas por semana), no por el ejercicio. Se arma el sistema completo (ancla + técnico + accesorio).
   - La copa a una mano entra como **accesorio**, no como ancla.
   - **Hecho:** Maeo y colaboradores (2023) encontraron más crecimiento del tríceps con la extensión con el brazo por encima de la cabeza.
5. **Remo a una mano reemplaza al supino:** más rango, corrige asimetría y carga menos los erectores. **El pullover se queda.**
6. **RDL:** se mantiene 3×5 por RIR. El corte por estancamiento se retiró porque sí mejoró.
7. **Búlgaras:** vuelven en el M8, por decisión del usuario.
   - **Riesgo conocido:** la dorsiflexión del tobillo izquierdo cuando ese pie va adelante.
   - Mismo peso en las dos piernas; manda la izquierda.
8. **Gemelo:** estaba en 0 series.
   - **Actualización del 14 nov (hecho):** la izquierda no completa la elevación a una pierna ni sin peso; en la S1 necesitó apoyo del otro pie.
   - **Desde entonces, izquierda:** sube con los dos pies y baja solo con la izquierda en 3-4 s. El músculo controla más carga al bajar que al subir.
   - **Derecha:** a una pierna normal.
   - **Progresión:** 3×15 bajadas → una pierna con un dedo de apoyo → sin apoyo → mancuerna.
   - **Por qué no bilateral con mancuerna:** la derecha compensa y oculta la asimetría.
   - **Hecho:** el déficit de fuerza para empujar con la punta del pie (flexión plantar) es una secuela típica de la fractura de tobillo.
   - Entra a una pierna, en un escalón y con el rango completo.
9. **Deltoide lateral 3+3.**
10. **Deltoide posterior:** el usuario **no quiere** trabajo directo. Queda en ~3 series indirectas por los remos. **No volver a proponerlo.**
11. **Cuádriceps en 6 series.** Subir más requiere tiempo que no hay. Se decide en el M9 según cómo responda a la búlgara.
12. **Días G1, G2 y G3 · Gemelo izquierdo (9 dic, desde la S5).** Viene del chat "Plan Tobillo".
    - **Hecho:** elevación en escalón: derecha 10, izquierda 0. Desde el piso, la izquierda llega a la mitad del recorrido. La bajada ya la controla; falla la subida. Sóleo sentado con el pie plano y 10 kg: 25/25, parejo (esa prueba no discrimina).
    - **Inferencia (diagnóstico del chat):** el dolor del frente del tobillo los días de mucha caminata es la cápsula anterior irritada por **falta de amortiguación del gemelo**, no por falta de rango. Al fatigarse la pantorrilla (km 4-5) la tibia avanza sin freno sobre el pie. Eso le impide sostener los pasos diarios y, con ellos, la pérdida de grasa.
    - **Hecho (9 dic, caminata en Cristo Rey):** tras 365 escalones, cuádriceps derecho mucho más cargado; al día siguiente, más agujetas en el gemelo derecho. **Inferencia:** la derecha compensa a la izquierda.
    - **Formato, decisión del usuario:** sesión aparte de ~10 min en los días sin entreno (3 por semana), porque las sesiones A-D ya se le hacen largas. El **excéntrico se queda en B y D** (la elevación de talón actual) y no se repite en los días G. Arranca completo en el pico y la descarga, sin versión ligera: dos semanas más de frecuencia sobre un músculo casi en cero.
    - **En la app:** son tres días (G1, G2, G3) con la misma sesión, porque la clave del registro es por semana y día: un solo día guardaba una sesión por semana y la segunda pisaba la primera. Se hacen en orden; si una semana salen dos, el G3 queda vacío. Cada uno lleva `extra: true` y `desdeSemana: 5`: de la S1 a la S4 no aparecen (y sus chips dicen "no aplica"), para que el balance del M8 no los lea como sesiones faltantes; es un cambio solo del pico y la descarga. En el M9 existen desde la S1. No cuenta para elegir el día que toca (el flotante sigue A → B → C → D) ni para la adherencia del generador. Sí marca el punto de completado en su pestaña.
    - **Regla práctica:** no hacerlo el día antes del día B (triple pesado en el pico).
    - **Hitos para el M9** (cada 2 semanas): primera elevación completa a una pierna en el piso con la izquierda → igualar a la derecha en el piso (~15-20) → primera completa en escalón → igualar en escalón (~10).
13. **Días G desde el MC (diseño del 21 dic, en el MC desde el 22 dic): loma + bloque en casa.**
    - **Hecho:** en el M8 solo se hicieron 2 de 6 días G (9 y 10 dic; después, la mudanza). Sóleo con 10 lb (27 reps): demasiado liviano.
    - **Hecho (nota del B de la S6, 21 dic):** con la izquierda sola, en el **escalón** y con recorrido completo, 3, 6 y 2 reps, con algo de apoyo de manos. El 9 dic llegaba a 2/4 del recorrido. **Hito 3 del Plan Tobillo** (primera elevación completa en escalón). **Inferencia:** avance sobre todo neural, más la caminata diaria en loma; los G casi no se hicieron.
    - **Semana del usuario:** A · G · B · G · C · G · D. Cada G va entre dos días de pesas: loma día de por medio (regla del Plan Tobillo) y 48 h entre estímulos de antebrazo, cuello y trapecio. No queda día libre: por eso los G van a RIR 1-2, nunca al fallo; si el tobillo no pasa la regla de 24-48 h, ese G se hace sin loma.
    - **Loma:** 1 km de bajada + 1 km de subida para empezar; +10-15% por semana si se cumple la regla de 24 h dos veces seguidas. Subir en zigzag y con pasos cortos; bajar con pasos cortos, sin trotar. En la nota: distancia y desnivel. Ortopedista si a las 72 h no mejora, hinchazón que no baja, dolor puntual sobre la placa externa o dolor en reposo.
    - **Bloque en casa, después de la loma (~25-30 min, en pares):** elevación a una pierna izq en escalón 3×3-15 (con 15 en las 3: mancuerna); sóleo sentado con el talón colgando 3×12-15 (33 lb); curl de muñeca 3×12-20 + extensión de muñeca 2×12-20; agarre 3 series (colgado en G1 y G3, sostén de barra doble prono con más peso que el RDL en G2; segundos en reps); encogimientos 3×10-20 con pausa arriba; cuello en 4 direcciones (flexión, extensión, laterales), disco con toalla, 15-25 reps, **1 serie por dirección en el MC** (estímulo nuevo) y 2 desde el M9.
    - **Por qué cada cosa:** agujetas de antebrazo y trapecio tras la mudanza (**hecho**; las agujetas marcan estímulo nuevo, no debilidad, pero los flexores de muñeca y el trapecio superior tenían 0 series dinámicas). En el RDL a ~75 kg se le abre la mano: falta de **agarre de sostén**, que no se arregla con curl de muñeca sino sosteniendo carga. El peso muerto convencional no cubre el trapecio superior mejor que el RDL (los dos son isométricos para él). Cuello: el entrenamiento normal no lo hace crecer (Conley y colaboradores, 1997); entrenar excéntrico y concéntrico por separado no tiene respaldo para tamaño.
    - **Salen:** isométrico arriba y parciales (superados por el hito). El excéntrico en escalón sigue en B y D.
    - **Volumen semanal:** gemelo izquierdo 9 series, flexores de muñeca 9, extensores 6, agarre 9, trapecio 9, cuello 3 por dirección en el MC y 6 en el M9.
    - **En la app:** G1-G3 están en el MC con `extra: true` (la rotación continua A → B → C → D los ignora; en un día G se entra a su pestaña). Las cargas del MC son supuestos a calibrar. El M9 los hereda del MC con el generador; `siguiente.ejercicios` del MC sube el cuello a 2 series.

### 6.4 Volumen semanal efectivo del M8

Directas = 1, indirectas = 0.5.

| Músculo | Efectivas | Lectura |
|---|---|---|
| Pecho | ~13.5 | Bien |
| Dorsal / espalda media | 9 | Aceptable (el RDL no cuenta: su isometría casi no estimula el dorsal) |
| Bíceps | ~10 | Bien |
| Tríceps | ~11.5 | Bien (en el M7 era ~6) |
| Deltoide anterior | ~4.5 | Suficiente: los press lo cubren |
| Deltoide lateral | 6 | Mejorado |
| Deltoide posterior | ~3 | Decisión del usuario |
| Cuádriceps | 6 | Bajo, aceptado |
| Glúteo | ~9 | Aceptable |
| Isquios | ~7.5 | Cubre cadera (RDL) y rodilla (nórdico) |
| Gemelo | 5 | Antes 0 |
| Core | 5 | Bien |

### 6.5 Registro: reglas para que los números sirvan

- Anota la carga **real** de la barra: 59.5, no 60, si eso es lo que tiene.
- Mancuernas en el M8: **en libras**, el número de la perilla.
- **RIR siempre**, también en el hip thrust y los accesorios.
- Búlgara y elevación de talón: **reps de la pierna izquierda**.
- Dragon flag: en la casilla de kg/lb va el **nivel** (6.6).
- Si una serie no se hizo, no la anotes. La app cuenta las series faltantes como reps perdidas.
  - **Hecho:** en la S4 del M7 la sentadilla tenía solo 2 series anotadas y la app cerró la subida.

### 6.6 Dragon flag: escala por ángulo del muslo

En la casilla de kg/lb se anota el **nivel**. Las rodillas van a ~90°.

| Nivel | Muslo respecto al tronco |
|---|---|
| 1 | Al pecho |
| 2 | 45° |
| **3** | **90°: arranque del M8** |
| 4 | 135° |
| 5 | En línea con el tronco, rodillas dobladas |
| 6 | Completo |

- **Sin negativas ni elevaciones:** el usuario ya domina el tuck. Todo el M7 fue tuck, aunque la app lo registrara como "negativas".
- **El cuerpo sube como una tabla rígida que gira sobre la espalda alta.** Despegar primero la cadera y las piernas es la compensación típica: quiere decir que ese nivel todavía está por encima del control.
- **Sin variante a una pierna** (inferencia, con proporciones estándar del cuerpo):

| Variante | Carga de las piernas sobre el hombro, relativa al completo |
|---|---|
| Nivel 1 | ~45% |
| Una pierna estirada | ~73% |
| Nivel 4 | ~81% |
| Nivel 5 | ~90% |
| Completo | 100% |

  En palanca, la de una pierna es más fácil que el nivel 4. Pero es asimétrica: hay que resistir la rotación, y el usuario la sintió más difícil y con mala técnica. Queda fuera de la ruta.
- **Para subir de nivel decide la técnica, no las reps.**
- **En el M8:** S1 en nivel 4 (6/12/10, la primera serie fue un intento a una pierna); S2 15/13/10 sin nivel anotado; S3 y S4 anotadas en **nivel 3**. Hay que confirmar con el usuario si bajó de nivel o fue un error de registro.

## 7. Movilidad

En la app es el módulo "movilidad"; internamente se llama "rehab".

- **Diario, con la dosis completa (~36 min).** Lo decidió el usuario: tiene una franja fija en la tarde, y eso le sostiene el hábito. Si no se sostiene, se bajan primero las series de caderas.
- **Orden de la sesión:**
  1. **Tobillo:** movilización del astrágalo → dorsiflexión con carga → sentadilla en pared.
  2. **Hombro:** correa con el brazo izquierdo arriba → correa con el derecho arriba → lift-off derecho. Primero estirar, después fuerza activa.
  3. **Caderas, en el suelo:** héroe reclinado → split con apoyos → elevación de pierna → **L-sit** → sapo → inclinación de pelvis → straddle contraer-relajar → piernas en V, como cierre pasivo.
- **Cambios del 4 nov:**
  - **Sale el cruzado:** la correa es lo específico para llevar la mano detrás de la espalda.
  - **Héroe reclinado (2×60 s) en lugar del couch stretch:** cubre el cuádriceps completo, las dos piernas a la vez. El usuario ya lo hace con la espalda y la lumbar en el suelo, y el tobillo lo tolera. El psoas lo cubre la pierna de atrás del split.
  - **Entra el L-sit en el suelo,** objetivo del usuario. Va por variantes: piernas cruzadas (actual) → tuck → una pierna estirada → rodillas semiflexionadas → completo; 3 × 10-20 s.
  - **Elevación de pierna y split** son la prioridad. El split es el cuello de botella: sostiene 10-25 s de 45.
- **Adherencia:** el diario sí se sostiene (82% del 19 al 29 oct). El hueco posterior fue un viaje.
- **Cambios del 12 nov:**
  - **Héroe reclinado a una pierna** (2 × 20 s por lado, sube hasta 60). Es sentado **entre** los pies, con los glúteos en el suelo; no sobre los talones.
    - **Por qué a una pierna:** con la otra estirada la pelvis no puede compensar, y estira más que el couch stretch.
    - **Hecho (foto del usuario):** con las dos piernas tocaba primero la espalda alta.
  - **Mediciones cualquier día:** botón "+ medir" en el encabezado, con fecha editable (no puede ser futura). El domingo queda solo como recordatorio.
    - **Dato del usuario:** tobillo izquierdo en **9 cm** en la S1 del M8 (en julio eran 5).
- **Día D del M8:** **nórdico inverso 2×6-10 opcional**, con banda al inicio. No cuenta para dar el día por completo ni genera avisos en el generador.
  - **Para qué sirve:** trabaja el recto femoral en posición estirada, la parte del cuádriceps que la sentadilla casi no hace crecer (Kubo y colaboradores, 2019).
  - **Qué no es:** el héroe reclinado es un estiramiento, no este ejercicio; ahí la rodilla queda quieta y el suelo sostiene el peso.
- **Objetivos:**
  - tobillo izquierdo de 7 a ~11-12 cm (el derecho mide 12, que es la meta del encabezado);
  - straddle y split frontal;
  - corregir la asimetría del hombro.
- **Progresión:** 5 sesiones completas suben un nivel. Una sesión parcial ni cuenta ni reinicia el conteo.
- **Mediciones:** en cm, con "+ medir" (arriba, cualquier día, con fecha editable) o en el aviso del domingo.
- **Cronómetro por serie (25 nov):** en los ejercicios por tiempo, el botón ⏱ de cada fila cuenta el objetivo.
  - **Al terminar:** marca la serie con ese tiempo.
  - **Si se corta antes:** guarda los segundos alcanzados, como parcial.
- **Mediciones registradas:** tobillo izquierdo 5 cm (26 jul) → **9 cm (11 nov)**; tobillo derecho **11 cm** (11 nov). Faltan 2 cm para igualarlos.
- **Adherencia reciente (hecho):** desde el 20 nov, solo 3 días con registro (24 y 25 nov, 4 dic), por viajes y salidas. El usuario dice que la retoma apenas tiene tiempo.

## 8. Cut (composición corporal)

**Cómo se mide:** % de grasa con los 7 pliegues de Jackson-Pollock. Usa los pliegues, la edad y el sexo; **no usa la estatura**.

**Reinicio del 24 nov** (con pliegues nuevos, medidos 2-3 veces):

| | 17 jul | 24 nov |
|---|---|---|
| Peso en ayunas | 77 kg | 76 kg |
| Pliegues (pecho, axila, tríceps, subescapular, abdomen, suprailíaco, muslo) | 7, 14, 9, 13, 20, 20, 17 | 5, 11, 11, 12, **17**, **15**, **17** |
| Suma | 100 mm | **88 mm** |
| Cintura | 85 cm | 83 cm |
| % de grasa (7 pliegues) | 13.9% | **12.2%** |
| Masa magra | 66.3 kg | 66.8 kg |

**Inferencia:** recompuso algo en 4 meses, aunque la báscula casi no se movió.

**Estatura 1.73 m:**
- FFMI **22.3**, normalizado **22.7**.
- La app usa el normalizado. Le suma +0.4 por medir menos de 1.80; el límite natural de ~25 viene de un estudio en FFMI normalizado (Kouri y colaboradores, 1995).

**El 12% no se ve como un 12% (inferencia):**
- La fórmula de pliegues suele marcar **2-4 puntos menos** que el DEXA.
- La grasa se le concentra en el centro: abdomen, suprailíaco y muslo son sus pliegues más altos, y la fórmula promedia los siete sitios.
- Visualmente (foto del 24 nov) parece ~14-16%.

**Objetivo: 7% en la fórmula** (decisión del usuario), para verse ~9-10%.

| Fórmula de 7 pliegues | Suma de pliegues (24 años) |
|---|---|
| 12.2% | 88 mm |
| 9% | ~67 mm |
| 8% | ~60 mm |
| 7% | ~54 mm |
| 6% | ~48 mm |

- **Criterio visual de fin:** abdominal en ~10 mm.
- **Sitios estándar siempre.** Moverlos a donde más grasa hay arruina la fórmula, que está calibrada para esos puntos.
- **Una zona personal** (por ejemplo, la cadera lateral) sirve solo como marcador de seguimiento, aparte de la fórmula.
- **Un DEXA, una vez,** fijaría la diferencia real entre ambos métodos.

**El plan:**
- **Pérdida semanal de grasa** fija por el % inicial: más de 15% → 0.5 kg; 12-15% → 0.35 kg; menos de 12% → 0.25 kg.
- **Masa magra:** sube al ritmo anual de la tabla Aragon/McDonald según el FFMI (18 → 8 kg, 20 → 7, 22 → 5, 23 → 4, 24 → 3, 25 → 2, 26.5 → 1).
  - **Sin factor por déficit ni por % de grasa:** decisión del usuario.
  - **Advertencia registrada:** la evidencia apunta a menos ganancia en déficit, y menos cuanto más delgado (Forbes; Murphy y Koehler, 2022).
- **Plan actual:** 12 semanas desde el 24 nov, ~72.8 kg al final, con +1.0 kg de masa magra estimada.

**Fuerza contra FFMI** (con 22.3, nivel intermedio):
- **Tren superior, en el nivel:** banca ~95, Pendlay ~80, curl ~40.
- **Pierna, por debajo:** sentadilla ~110-115 contra ~125 de un intermedio. Es por la lesión, no por un error de medición.

**Historial:** el 5 nov se anotó 70 kg por error; se corrigió a 77. Del 17 jul a fines de octubre el peso quedó plano en ~77 kg.

## 9. Cierre del M8 (9 nov – 19 dic)

### 9.1 Resultado: e1RM pico contra pico

| Ejercicio | M6 | M7 | M8 | M7→M8 |
|---|---|---|---|---|
| Sentadilla | 104.5 | 110.8 | **115.5** | **+4.2%** |
| RDL | 84.0 | 86.3 | **93.3** | **+8.1%** |
| Press banca | 82.5 | 90.0 | **95.0** | **+5.6%** |
| Curl barra | 39.1 | 41.0 | 41.5 | +1.1% |
| Press francés | 42.0 | 40.0 | 40.4 | +1.1% |
| **Remo Pendlay** | 79.3 | 80.0 | **77.4** | **−3.3%** |

- **Sentadilla 105×2 RIR 1, y sin cuña desde la S1.** ~94% de la marca prelesión (115×2).
- **La mejor banca del bloque no fue el pico, fue el AMRAP de la S3** (75×7 RIR 1 = 95). El pico (77.7×5 RIR 0) dio 90.6.
- **Gemelo izquierdo, hito alcanzado** (nota del B de la S6, 21 dic): 3, 6 y 2 reps completas en escalón, solo izquierda, sin apoyo del otro pie. El 9 dic llegaba a 2/4 del recorrido. **La elevación de talón de B y D ya no va "subiendo con los dos pies": va a una pierna normal en las dos piernas.**

### 9.2 El volumen real no fue el del papel

**66 series semanales planeadas, 44 reales (67%).**

| Músculo | Plan | Real | |
|---|---|---|---|
| Gemelo | 5.0 | 6.0 | 120% |
| Dorsal/espalda | 9.0 | 7.0 | 78% |
| Pecho | 13.5 | 9.8 | 73% |
| Bíceps | 10.0 | 7.3 | 73% |
| Core | 5.0 | 3.2 | 63% |
| Tríceps | 11.5 | 7.0 | 61% |
| Cuádriceps | 6.0 | 3.7 | 61% |
| Delt lateral | 6.0 | 3.5 | 58% |
| **Isquios** | 7.5 | 3.2 | **43%** |
| **Glúteo** | 9.0 | 3.7 | **41%** |

**El 89% del déficit son días que no ocurrieron**, no sobreprogramación por sesión: día D ausente 5 de 6 semanas = 14.2 series/semana, día C ausente 2 de 6 = 5.3. Por eso el arreglo es la rotación continua y **no** recortar el M9. Si al cerrar el M9 el volumen sigue sin entregarse, ahí se recorta.

**Dato duro: no hay un solo registro de curl nórdico en todo el M8.** El único "nórdico" registrado es el **inverso**, que es de cuádriceps. En el M7 aparece 6 series. En 12 semanas, el isquio entero fue el RDL.

### 9.3 Todo lo que queda al final de un día pesado se degrada

| Ejercicio | Posición | Resultado |
|---|---|---|
| Remo Pendlay | 4º del día A, tras 3 series de banca | Se cerró la subida, −3.3% |
| Press francés | 6º del día A | Plano 2 bloques, 44% de sus series a RIR 0 |
| Dragon flag | 6º del día B, tras sentadilla y RDL | 38 → 21 reps de la S2 a la S5 |

No es coincidencia de tres ejercicios, es una característica del diseño. **Cuando se coloque la dominada, no puede heredar la posición del Pendlay.**

**Sobre el Pendlay:** el −3.3% está confundido con la posición. En el M7 era el 1º del día de pull y sostenía 57.3×8/8/8 desde la S1; en el M8 arrancó en 59.5 (peso derivado de su rendimiento en fresco), no sostuvo 3×8 en tres semanas, la app recalibró a 56.1 en la S4 y terminó en 57.3. Comparación limpia M7 S4 vs M8 S4: mismas reps, mismo RIR, 1.2 kg menos.

**Sobre el francés:** el M8 subió el volumen de tríceps de ~6 a ~11.5 series para romper el estancamiento. Pero **las dos exposiciones del francés quedaron detrás de trabajo de pecho** (día A: banca + respaldo + inclinado; día C: pausada + aperturas + pullover), cuando en el M7 vivía en días de pull con el tríceps fresco. Se comparó 6 series limpias contra 11.5 contaminadas: **la hipótesis del volumen no está refutada, está sin probar.** Lo que sí está cerrado es el limitante: te frena el codo, no el tríceps, por la torsión del agarre prono fijo en una barra olímpica de 2.2 m. Es problema de herramienta, no de programación.

### 9.4 Correcciones de registro

- **Dragon flag:** el nivel 3 anotado en S3-S4 fue **error de anotación**. Todo el bloque fue nivel 4. Con eso, la tendencia real es 28 → 38 → 28 → 23 → 21 reps: pico en S2 y caída sostenida (ver 9.3).
- **Hip thrust:** registrado en 25 kg cuando el plan decía 45, y en el M7 llegó a 45×12. La explicación por fatiga no cuadra — en el M7 iba **3º tras sentadilla y RDL** y en el M8 **2º tras solo búlgara**: más peso en el día más fatigado. Las dos lecturas posibles son que se anotaran solo los discos (25 + 15 = 40 kg reales) o que ese día cargara liviano. **No se puede derivar de las otras marcas** (la relación hip thrust/sentadilla va de 0.8× a 1.5× según experiencia en el movimiento, y lleva ~11 series en dos bloques). Se calibra en el MC a 55 kg, y **de aquí en adelante se anota el peso total con barra incluida.**
- Series sin RIR: 4% del bloque. Series a RIR 0: 31%, coherente con "última serie al fallo" en accesorios. Los únicos fuera de rango son el francés (44%, es un ancla que debería ir a RIR 2) y la elevación de talón (63%, se explica sola).

### 9.5 Lo que el e1RM de banca no dice

**El peso más alto que tocó en banca en todo el M8 es 77.7 kg.** El 95 nunca se levantó: salió de 75×7.

| Serie | Epley | Brzycki | Lombardi |
|---|---|---|---|
| 77.7 ×5 RIR 0 | 90.7 | 87.4 | 91.3 |
| 75 ×7 RIR 1 | 95.0 | 93.1 | 92.3 |
| 65 ×12 RIR 1 | 93.2 | 97.5 | 84.0 |

Desde series de 5 reps las estimaciones se agrupan en 87-92; desde las de 12 se abren de 84 a 97. **Esa dispersión es la respuesta.** Su queja de que "a cargas altas no va bien" es aritmética: con una sola serie pesada por semana, seis exposiciones en todo el bloque, y un máximo de referencia probablemente inflado ~5-10%, lo que llama 85% es en realidad 88-90%.

Por eso el MC mide la banca de verdad (sección 9.6) y el M9 pasa a **2 series pesadas + 1 de respaldo**: el problema es el número de exposiciones, no la intensidad por serie.

## 9.6 El MC — miniciclo de calibración (22 dic – 4 ene)

**Qué es:** un bloque puente de 2 semanas, 4 días, rotación continua. **No tiene progresión.** Su trabajo es convertir seis supuestos en datos y medir la banca real, para que el M9 arranque el 5 de enero con números y no con adivinanzas. Cargas al nivel de la S4 del M8, RIR 2-3, salvo banca.

**Los seis supuestos a resolver:** dominadas en la viga, nórdico con banda (montaje y banda), hip thrust (55 kg), búlgara (28.5 lb), copa a una mano (20 lb), y fondos — estos últimos **no se pueden calibrar hasta instalar la barra**, prevista para el 3-4 de enero. **Dejar una sesión de calibración el 4** o los fondos entran al M9 como séptimo supuesto.

**Cambios de carga que entran ya:**

| Ejercicio | M8 | MC | Por qué |
|---|---|---|---|
| Elevación lateral | 20 lb | **25 lb** | 5 sesiones atascada frente al acantilado del 25% |
| Curl martillo | 28.5 lb | **33 lb** | S5 dio 13 de 15 reps; salto del 15.8% |
| Remo unilateral | 50 lb | **55 lb** | S5 dio 13 reps, sobre el tope del rango |
| Copa a una mano | 25 lb | **20 lb** | Estaba pesada: 9 reps a RIR 1 con rango 10-15 |
| Búlgara | 25 lb | **28.5 lb** | Un escalón, no más (ver 9.4) |
| Pullover | 33 lb | **33 lb** | **No subir:** viene en caída, es fatiga de posición |

**Protocolo de banca:** ver `CLAUDE.md`, sección de progresión. Resumen: serie top buscando RIR 1 (no un peso fijo) + 2ª pesada al mismo peso a RIR 1 + 1×8 al 85%. La sesión A1 decide si la A2 es **single real con 95 de objetivo** o triple a RIR 0-1.

**Días G: sí entran** (decisión del usuario del 22 dic, que reemplaza lo planeado aquí de dejarlos para el M9): G1-G3 con loma y el bloque de 6.3, punto 13, cuello a 1 serie por dirección; sirven también para calibrar sus cargas. **Lo que no entra:** nórdico inverso (2 series en todo el M8, opcional, ocupa espacio en el día que menos tiene).

## 10. Pendientes

1. **MC en curso (22 dic – 4 ene).** Registrar los seis supuestos y el peso real de cada serie. Sin esos números el M9 no se construye.
2. **Instalar la barra multifuncional en la caseta, 3-4 ene.** Es el único muro sólido (ladrillo macizo); los demás son rollizos o paneles. Anclaje químico en el cuerpo del ladrillo, nunca en la junta; verificar antes que sea macizo de verdad (agujero piloto) y el espesor del muro. Si se puede acceder por detrás, **atornillar pasante con platina** — elimina el modo de falla por palanca, que es el real (una barra que proyecta 50 cm multiplica la tensión de los pernos superiores ~1.7×). Está a 40-60 m del gimnasio: **el bloque de dominadas y fondos va al final de la sesión, un solo viaje, no se vuelve.** Al desempacar el rack, revisar si los brazos de seguridad dan 55-65 cm: si sí, los fondos salen en el cobertizo y la caseta queda solo para dominadas lastradas.
3. **Calibrar fondos el 4 de enero**, antes de que arranque el M9.
4. **Construir el M9 (arranca el 5 ene).** Ya decidido: sale el Pendlay y entra la dominada; el remo unilateral se queda como tracción horizontal (cero costo lumbar); el nórdico asistido entra y **no en el día D**; los fondos reemplazan al press francés; la banca pasa a **2 pesadas + 1 respaldo** con el arranque calculado a **RIR 2 en vez de RIR 3** (el techo del bloque lo fija el arranque: el M8 salió de 73.4 con +1.13/semana y no podía pasar de 77.7). Se mantiene el RDL. **No lo construya el generador** — el bloque cambia de ejercicios.
5. **Implementar la regla de salto de accesorios con mancuerna** (`sugerenciaMancuerna`): disparador por serie 1, rango como objetivo y no como reja, regla antiatasco de 3 sesiones. Detalle y datos en `CLAUDE.md`.
6. **Peso muerto: decisión aplazada al final del cut.** Con su equipo, bisagra de cadera cargada = RDL o peso muerto, no hay tercera opción (nórdico y curles son flexión de rodilla; hip thrust es glúteo en posición corta; buenos días es más costo lumbar, no menos). Lo que el peso muerto suma sobre el RDL es trapecio, agarre y masa general — las tres ya están como accesorios sueltos en los días G del M9. Lo que resta es estímulo de isquio en largo y presupuesto lumbar y nervioso, que en déficit es la peor relación beneficio/fatiga del programa.
7. **Cut:** 8 pesajes en 6 semanas; la "semana 4" del plan es **una sola medición**. Sin pliegues nuevos desde el reinicio del 24 nov. Pesarse a diario es lo más barato de la lista y es lo que decide si el cut llega al 7% en febrero.
8. **Movilidad:** 7 días de 41 en la ventana del M8 (17%), último registro el 4 dic. Retomar y medir tobillo, straddle y splits.
9. **Días G (desde el MC):** primera vez de cada ejercicio = calibración (sóleo, muñeca, encogimientos y sostén de barra son supuestos). Al cerrar el MC, revisar si el G anterior al B baja la sentadilla o el RDL. En el M9 el cuello pasa a 2 series por dirección.
10. **Búlgara y nórdico inverso siguen sin datos** (3 y 2 series en todo el M8). Cualquier decisión sobre ellos en el M9 es a ciegas hasta que el MC los mida.

## 11. Cómo funciona la app (para leer y revisar)

**Archivos:**
- La app es `index.html`, en el repo `arquitecsystems-coder/House-Gym`.
- Se publica en GitHub Pages desde la rama `main-/-/-(root)`.

**Datos de Samuel:** `data-samuel.json`, en el mismo repo. Para leerlos:

```
git fetch origin "main-/-/-(root)"   # si dice "unrelated histories": git fetch --deepen=1000
git show "origin/main-/-/-(root)":data-samuel.json
```

**Las claves:**
- `registros["M8-S3-b-Sentadilla (barra + cuña)-2"] = {peso, reps, rir, timestamp}`.
  - El formato es `{meso}-S{semana}-{día}-{nombre}-{serie}`.
  - El peso puede venir con coma ("87,3").
  - Las mancuernas del M8 van en lb; el dragon flag lleva el nivel en el peso; la elevación de talón lleva 0.
- `rehab.sesiones[fecha][ejercicio] = [{valor, completado}]`; las mediciones van en `rehab.mediciones` (tobillo izquierdo) y `rehab.metricas[fecha]`.
- `cut.setup` (el plan actual), `cut.registrosDiarios[fecha] = {ayunas, noche}` y `cut.historial` (los planes anteriores).
- `mesociclos.M{n}` es el mesociclo generado, con `generado.resumen`, `generado.avisos` y `generado.adherencia`.

**Lo que hace la app sola:**
- Sugiere el peso de cada serie con las reglas de la sección 4, y muestra el RIR objetivo y la combinación de discos o la perilla.
- Usa un descanso distinto por clase.
- Genera el siguiente mesociclo con los mismos días y ejercicios, y nuevos arranques, referencias y fechas.
  - **Arranque de los básicos:** el mejor 1RM estimado del bloque, llevado a las reps objetivo con RIR 3.
  - **Doble progresión:** el último peso; con el tope, una subida.
  - **Avisos:** estancamiento (dos bloques sin mejora), ejercicios sin datos y adherencia.
  - **No cambia ejercicios ni volumen:** eso es lo que se decide en el chat.

**Flujo de revisión:**
1. El usuario cierra el bloque.
2. Genera el M{n+1} y lo sube (↑).
3. En el chat se lee `mesociclos.M{n+1}.generado` y se revisa:
   - 1RM estimado y sesión completa (reps y kilos totales) contra el bloque anterior;
   - adherencia;
   - series sin anotar;
   - RIR 0 en el RDL;
   - volumen por músculo.
