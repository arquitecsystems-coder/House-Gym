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

Actualizado al 21 dic 2026: M8 cerrado; el M9 lleva los días G nuevos (6.3, punto 13).

---

## 1. Contexto del atleta

- **Usuario:** Samuel. Entrena en casa y vive en Colombia (UTC-5).
- **Lesión:** fractura trimaleolar del tobillo izquierdo, operada el 1 feb 2026. Sigue con la placa y los tornillos del maléolo lateral.
  - **Hecho:** la dorsiflexión izquierda está limitada.
  - **Hecho:** en la sentadilla usa una **cuña bajo el talón izquierdo**. Sin ella, el cuerpo compensa abriendo la postura (sumo funcional).
- **Hombro:** el derecho limita en rotación interna, al llevar el brazo por detrás de la espalda desde abajo.
- **Adherencia real:** 4 días por semana. En el M7 los viernes y sábados no se hicieron, y no fue por el pie.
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
13. **Días G del M9 (21 dic): loma + bloque en casa.**
    - **Hecho:** en el M8 solo se hicieron 2 de 6 días G (9 y 10 dic; después, la mudanza). Sóleo con 10 lb (27 reps): demasiado liviano.
    - **Hecho (nota del B de la S6, 21 dic):** con la izquierda sola, en el **escalón** y con recorrido completo, 3, 6 y 2 reps, con algo de apoyo de manos. El 9 dic llegaba a 2/4 del recorrido. **Hito 3 del Plan Tobillo** (primera elevación completa en escalón). **Inferencia:** avance sobre todo neural, más la caminata diaria en loma; los G casi no se hicieron.
    - **Semana del usuario:** A · G · B · G · C · G · D. Cada G va entre dos días de pesas: loma día de por medio (regla del Plan Tobillo) y 48 h entre estímulos de antebrazo, cuello y trapecio. No queda día libre: por eso los G van a RIR 1-2, nunca al fallo; si el tobillo no pasa la regla de 24-48 h, ese G se hace sin loma.
    - **Loma:** 1 km de bajada + 1 km de subida para empezar; +10-15% por semana si se cumple la regla de 24 h dos veces seguidas. Subir en zigzag y con pasos cortos; bajar con pasos cortos, sin trotar. En la nota: distancia y desnivel. Ortopedista si a las 72 h no mejora, hinchazón que no baja, dolor puntual sobre la placa externa o dolor en reposo.
    - **Bloque en casa, después de la loma (~25-30 min, en pares):** elevación a una pierna izq en escalón 3×3-15 (con 15 en las 3: mancuerna); sóleo sentado con el talón colgando 3×12-15 (33 lb); curl de muñeca 3×12-20 + extensión de muñeca 2×12-20; agarre 3 series (colgado en G1 y G3, sostén de barra doble prono con más peso que el RDL en G2; segundos en reps); encogimientos 3×10-20 con pausa arriba; cuello en 4 direcciones (flexión, extensión, laterales), disco con toalla, 15-25 reps, **1 serie en S1-S2** y 2 desde la S3.
    - **Por qué cada cosa:** agujetas de antebrazo y trapecio tras la mudanza (**hecho**; las agujetas marcan estímulo nuevo, no debilidad, pero los flexores de muñeca y el trapecio superior tenían 0 series dinámicas). En el RDL a ~75 kg se le abre la mano: falta de **agarre de sostén**, que no se arregla con curl de muñeca sino sosteniendo carga. El peso muerto convencional no cubre el trapecio superior mejor que el RDL (los dos son isométricos para él). Cuello: el entrenamiento normal no lo hace crecer (Conley y colaboradores, 1997); entrenar excéntrico y concéntrico por separado no tiene respaldo para tamaño.
    - **Salen:** isométrico arriba y parciales (superados por el hito). El excéntrico en escalón sigue en B y D.
    - **Volumen semanal:** gemelo izquierdo 9 series, flexores de muñeca 9, extensores 6, agarre 9, trapecio 9, cuello 3 (S1-S2) a 6 por dirección.
    - **En la app:** el M8 lleva `siguiente` (plan y títulos de G1-G3); el generador los pone en el M9 en vez de copiar los G del M8.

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

## 9. Cómo va el M8 (al 9 dic: semana 5, pico)

| Semana | A | B | C | D |
|---|---|---|---|---|
| S1 (9-14 nov) | ✓ | ✓ | ✓ | ✓ |
| S2 (16-21 nov) | ✓ | ✓ | — | — |
| S3 (23-28 nov) | ✓ | ✓ | ✓ | — |
| S4 (30 nov-5 dic) | ✓ | ✓ | ✓ | — |

**Hecho:** el día D se hizo solo en la S1, y el C faltó en la S2. Eso deja corto el volumen de cuádriceps, glúteo, isquios, gemelo y laterales de D. El generador lo contará en la adherencia.

**Básicos** (1RM estimado con Epley, sumando el RIR):

| Ejercicio | S1 | S2 | S3 | S4 | Lectura |
|---|---|---|---|---|---|
| Banca pesada | 73.4×5 RIR 2 (~90.5) | 75×3 RIR 1 (~85) | **75×7 RIR 1 (~95, PR)** | 76.6×5 RIR 1 (~92) | El AMRAP de la S3 es su mejor marca (M7: ~90) |
| Respaldo | 67.3×5/6 | 63.4×8/8 RIR 2 | 65×9/8 RIR 1 | 65×8/8 RIR 3/2 | Al 85% sale bien |
| Pendlay | 59.5×5/7/5 | 59.5×8/7/6 | 59.5×7/7/7 | 56.1×8/8/8 RIR 2/2/1 | Plano; en la S1 faltaron las aproximaciones (40×5 y 50×3) |
| Sentadilla (**sin cuña desde la S1**) | 93.4/91.8×3 RIR 2/2/1 | 95×3 RIR 2/1/1 | 97.3×3 RIR 2/1/1 | 98.9×3 ×**2 series** RIR 1 | ~110-115; en la S4 faltó una serie |
| RDL | 67.3×5 RIR 3 | 68.4×5 RIR 3/3/2 | 69.5×5 RIR 2 | **75×5 RIR 2** (~92.5) | +7% contra el M7 (~86) |
| Banca pausada | 62.3 ×6/7/5 | — | 62.3 ×8/7/6 | 62.3 ×8/8/6 | Cerca del tope (8) |
| Curl ancla | 31.1 ×8/7 | 30 ×8/8 | 30 ×8/8/8 | 31.1 ×8/8/7 | En rango |
| Francés ancla | 31.1 ×7/7 | 30 ×8/8 | 30 ×8/7 | 31.1 ×8/6 | En rango |

**La banca del jueves 19 (~85) contra la del lunes 23 (~95):**
- **Hecho:** la del jueves fue la sesión más temprana del bloque (11:10) y la del lunes, la más tardía (16:00).
- **Hecho (evidencia):** la fuerza es ~3-8% más baja en la mañana (Grgic y colaboradores, 2019).
- **Supuesto:** el resto lo explicarían el sueño, la comida y el estrés de esa semana, que no se registraron.
- **Recomendación:** anotar en la nota de la sesión las horas de sueño, cuánto antes comió y cómo se siente del 1 al 10.

**Elevación de talón:** la izquierda no completa la elevación a una pierna ni sin peso. Por eso va excéntrica: sube con los dos pies y baja solo con la izquierda en 3-4 s. Lleva 7/6/4 → 9/6/5 → 9/7/6 → 10/8/6.

## 10. Pendientes

1. **Esta semana:** pico del M8 (S5, 7-12 dic): AMRAP de banca y Pendlay, triple pesado de sentadilla, RDL a RIR 1. **Registrar todas las series y todos los pesos.**
2. **14-19 dic:** descarga.
3. **Generar el M9** (Config > Generador). Caería del 21 dic al 30 ene, con Navidad y Año Nuevo en las S1-S2: decidir si se corre el arranque o se hace una semana de transición.
4. **Revisar al cerrar el M8:**
   - adherencia del día D;
   - volumen de cuádriceps (¿4 series de búlgara, o nórdico inverso fijo?);
   - la búlgara: 25 lb ×12 a RIR 4/3/2 en la S1, demasiado liviana;
   - el nivel del dragon flag.
5. **Cut:** pliegues y fotos una vez al mes, siempre en las mismas condiciones. Un DEXA opcional para calibrar.
6. **Movilidad:** retomar la sesión diaria y medir el tobillo, el straddle y los splits.
7. **Días G1-G3 (gemelo izquierdo):** hacerlo en los días sin entreno de la S5 y la S6. En la S6, test en los dos lados: reps completas a una pierna en el piso y en el escalón. En el M9, programarlo con los hitos (6.3, punto 12). El generador avisa "sin registros" en el isométrico porque el peso es 0: revisarlo a mano.
8. **M9, días G:** primera semana para calibrar cargas (sóleo, muñeca, encogimientos, sostén de barra son supuestos). Revisar en la S2: cuello a 2 series, y si el G anterior al B baja la sentadilla o el RDL. La elevación de talón de B y D sigue con el texto viejo ("sube con los dos pies"): la izquierda ya completa en escalón.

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
