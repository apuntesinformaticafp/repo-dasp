# Práctica 2. OpenCode, modelos y arquitectura

**Entrega individual:** crea `ud02/practica.md` con los cinco apartados
siguientes. Usa tus notas del taller para comparar dos modelos y justificar
cómo diseñarías una solución. Basta con texto breve, tablas y un esquema.
No necesitas código, prototipo, portada ni capturas.

Elige [un caso](#datos-ficticios-de-ejemplo). Puedes usar OpenCode en la
terminal, las [sesiones simuladas](sesiones.md) o combinar ambas vías.
Todas permiten obtener la máxima puntuación.

**Si trabajas solo con la simulación**, analiza los registros de riego en
los apartados 1–3, diseña la solución para tu caso en el 4 y usa la revisión
simulada en el 5. No necesitas instalar OpenCode ni abrir una cuenta.

Usa solo datos ficticios o sintéticos. Excluye datos personales o de salud,
extractos reales, fotos identificativas y credenciales. Distingue lo observado,
lo simulado y lo que deduces. Si falta un dato, indica «no disponible».

[Apuntes](https://www.apuntesinformaticafp.com/cursos/buscando_soluciones.html) · [Rúbrica](rubrica.md)

## 1. Ficha de sesión

Identifica sesión, versión de OpenCode, proveedor, tipo de acceso, modelo,
variante y agente. Sigue una petición desde la terminal hasta la respuesta:
¿qué hace el servicio local, qué recibe el modelo y qué sale de tu equipo?

## 2. Permisos y contexto

Si usas la terminal, permite solo la lectura del archivo del caso. Bloquea
edición, comandos, acceso exterior y delegación. Si no puedes verificarlo,
analiza S1–S3 y el ensayo de agentes de las sesiones simuladas.

- Haz una pregunta que requiera leer el archivo. Si OpenCode pide permiso,
  deniega la primera lectura y autoriza la siguiente. Si decide automáticamente,
  anótalo y completa el contraste con S2 y S3. Distingue solicitud, permiso,
  resultado y nueva petición al modelo.
- Repite la pregunta tras `/new` sin adjuntar el archivo. ¿Qué información
  procede de una lectura nueva y cuál del historial? Explica qué aportarían
  un adjunto con `@`, el texto pegado y la salida de un comando con `!`.
  Para esto último basta con explicarlo, sin ejecutar comandos.
- Compara `Plan` y `Build` con la misma petición, modelo y datos. Si hay
  variantes, prueba después a cambiar solo la variante. Señala los límites de la prueba.

## 3. Comparativa de dos modelos

Analiza T1–T4 o abre una sesión nueva por prueba. Usa la misma petición,
archivos, agente y variante. Si alguna condición cambia, explica cómo afecta
a la comparación. Repite cada prueba si puedes.

Indica la petición y los archivos una vez. Completa esta tabla con las notas
del taller. Remite a la ficha del apartado 1 cuando coincida la configuración.

| Qué comparar                                                   | Modelo A | Modelo B |
| -------------------------------------------------------------- | -------- | -------- |
| Configuración, fecha de la prueba propia y repeticiones        |          |          |
| Texto, imagen, herramientas y contexto: anunciado y comprobado |          |          |
| Resultado y comprobación manual con los datos del caso         |          |          |
| Segundos desde el envío hasta el primer texto y hasta el final |          |          |
| Tokens/s si se muestran; consumo por modelo y cuota o coste    |          |          |
| Privacidad: retención y uso para entrenamiento                 |          |          |

¿Qué modelo elegirías para la tarea? Compara los aciertos, el cumplimiento
de las instrucciones y los tiempos. Explica qué te haría cambiar de elección.

## 4. Diseño de la solución

Puedes situar tu caso en una empresa ficticia: un vivero para el riego,
una asesoría para los movimientos entre cuentas, un restaurante para las
fichas de platos o un centro deportivo para la disponibilidad de material.
Si hiciste el taller con el riego, conserva sus resultados en los apartados
1–3 y explica aquí cómo aplicarías lo aprendido al caso que elijas.

Dibuja un **esquema de componentes y flujos**. Señala dónde se procesa,
guarda y consulta un dato. Explica estas decisiones:

- **Ciclo de vida.** ¿De dónde procede el dato, quién es responsable de él y
  con qué finalidad y frecuencia se recoge? ¿Cómo se valida y transforma en
  información útil para decidir? ¿Cuánto se conserva y cuándo se elimina o anonimiza?
- **Local o nube.** ¿Qué ventaja ofrece la nube frente a la opción local?
  Justifica tu elección teniendo en cuenta el coste o la dependencia.
  Aunque elijas local, describe qué enviarías por API, cómo confirmarías la
  escritura, quién podría consultar el histórico y cómo verificarías una restauración.
- **Continuidad.** ¿Qué seguiría funcionando y qué recuperarías si falla la
  entrada de datos, la red, el servicio externo o el modelo?
- **Automatización.** ¿Qué automatizarías con una regla y qué aportaría la IA?
  Usa la comprobación del apartado 3 para explicar qué verificarías antes
  de confiar en el resultado, aunque hayas cambiado de caso.
- **Rentabilidad.** Imagina que el volumen de datos desborda la revisión
  manual. ¿Cómo los validarías y agruparías para hacer una predicción con IA?
  ¿En qué condiciones superaría el beneficio los costes del servicio y la revisión?
- **Objetivos.** Compara qué quieren averiguar la empresa de tu caso y otra
  empresa ficticia. Elige un indicador para la primera y explica qué decisión
  cambiarías según su evolución.
- **Desarrollo de aplicaciones.** A partir del taller, ¿qué tarea ayudaría
  a realizar un agente y qué tendría que comprobar el equipo?

## 5. Seguridad y revisión

1. Prepara una tabla con **al menos cuatro riesgos**: origen, consecuencia
   y medida. Cubre los permisos efectivos, los datos que salen del equipo y
   la continuidad del servicio. Considera también las credenciales, las
   instrucciones ocultas o las respuestas inventadas.
2. Si el registro identificase a alguien, ¿qué principio de protección
   aplicarías? Explica el cambio, cómo lo verificarías y qué condición de
   privacidad queda por comprobar.
3. Revisa tu borrador con `Plan` sin edición o usa la revisión simulada.
   Para la revisión propia, abre una sesión nueva y pega solo el fragmento
   ficticio necesario o permite leer únicamente una copia de ese fragmento.
   Mantén los demás bloqueos del apartado 2. Si no puedes verificar
   los permisos, utiliza las sugerencias de las sesiones simuladas.
   Clasifica **tres sugerencias** como aceptadas, modificadas o rechazadas.
   Justifica cada decisión y aplica una a tu diseño. Si elegiste otro caso,
   explica cómo adaptas la sugerencia. Señala un supuesto
   pendiente y qué evidencia permitiría comprobarlo.

## Entrega

Conserva el enunciado, la rúbrica y las sesiones sin cambios. Si creas
archivos de datos, guárdalos en `ud02/` o `ud02/datos/` y
enlázalos desde `practica.md`. Si usas una imagen sintética, guárdala en
`ud02/` (PNG, JPEG o AVIF, máximo 10 MB), añade una ficha de texto y explica
qué querías comprobar.

Incluye `practica.md` y tus archivos de apoyo en el commit de entrega.
Publica la rama y la etiqueta **`practica-dasp-02-v1`** en tu repositorio
privado. Para revisiones usa `practica-dasp-02-v2` o `practica-dasp-02-v3`
sin mover las anteriores.
[Procedimiento 0-B](https://www.apuntesinformaticafp.com/actividades/preparacion/repositorio-practicas.html).

## Datos ficticios de ejemplo

**Riego de castaños** (`lecturas.csv`). Riega solo si la humedad es menor que el umbral.

```csv
parcela,fecha,hora,humedad_pct,umbral_pct
A,2026-12-18,08:00,42,35
B,2026-12-18,08:00,28,35
C,2026-12-18,08:00,36,35
```

**Ingresos y gastos** (`movimientos.csv`). Calcula los ingresos, los gastos y
el resultado neto del periodo. Las dos transferencias son entre cuentas propias.

```csv
fecha,concepto,importe
2026-12-01,nomina,1800
2026-12-02,alquiler,-900
2026-12-03,transferencia a cuenta de ahorro,-200
2026-12-03,transferencia desde cuenta corriente,200
2026-12-05,supermercado,-120
```

**Comidas y colesterol.** «Garbanzos con verduras, pan y fruta». Sin cantidades,
¿qué puede afirmar el modelo y qué está suponiendo?

**Rutina de fuerza.** Perfil ficticio: resistencia general, dos días por semana,
mancuernas de 5 kg y banco. Cambia una restricción y repite la petición en
una sesión nueva sin adjuntar el perfil.
