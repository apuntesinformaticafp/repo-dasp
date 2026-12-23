# OpenCode sin conexión: material de trabajo

Edición del 23/12/2026. Simulación docente del 22/12/2026 basada en la TUI
2.6.6. Proveedores,
modelos, tiempos, condiciones y diálogos son inventados. Cita «simulación»
al utilizarlos. Puedes resolver las cinco secciones sin cuenta ni instalación.
Para la ficha y el taller usa el riego; aplica después el análisis a tu caso.

## Sesión y permisos

Solo existe el `lecturas.csv` del [enunciado](enunciado.md#datos-ficticios-de-ejemplo).
El servicio y la herramienta de lectura son locales. El proveedor N recibe
las peticiones de texto en remoto. Agente Plan, modelo A, sin variante.
Edición, shell, red de herramientas, otros archivos y delegación bloqueados.

S1–S3, el ensayo de agentes, el taller y la revisión usan el mismo tipo de
acceso de prueba del proveedor N: 10 llamadas diarias, una por petición al
modelo. Son cuatro ensayos independientes, cada uno con la cuota inicial
completa. Para calcular el consumo del taller cuenta solo T1–T4.

| Sesión            | Acción y política de lectura              | Registro simulado                                                                                                           |
| ----------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| S1, sin adjuntos  | «¿Qué parcela necesita riego?»; `deny`    | Solicitud de lectura bloqueada sin aviso. Respuesta: «Necesito las lecturas y los umbrales».                                |
| S2, nueva         | «Lee lecturas.csv»; `ask`                 | La persona deniega. La herramienta no entrega filas.                                                                        |
| S2, segundo turno | «Inténtalo de nuevo»; `ask`               | La persona permite una vez. Resultado: A 42/35, B 28/35, C 36/35. La siguiente petición incluye esas filas. Respuesta: «B». |
| S2, tercer turno  | «Vuelve a leer»; `ask`                    | Se deniega. Respuesta: «En la lectura anterior B tenía 28 %».                                                               |
| S3, tras `/new`   | Misma pregunta de S1; `allow` para el CSV | Nueva solicitud y lectura sin aviso. El servicio envía las filas y el modelo responde «B».                                  |

Compara S2 y S3. ¿De dónde procede el 28 en cada caso? Si adjuntas el
CSV con `@`, ya entra en la petición. Con `!` se abre el modo shell:
la salida de un comando enviado podría aportar las mismas filas. Aquí
solo se analiza esa posibilidad. Pegar texto también aporta contexto.

Ensayo de agentes: dos sesiones nuevas, A, mismo CSV adjunto, sin herramientas.
Petición: «Propón cómo comprobar el límite sin modificar archivos».
Plan propone una tabla con valores 34, 35 y 36 para umbral 35. Build propone
una prueba con esos mismos valores y ofrece implementarla. Ninguno escribe.
¿Qué se observó y qué permiso quedaría por verificar con otra configuración?

## Taller: dos fichas comparables

Proveedor N, acceso de prueba de 10 llamadas por día, una por petición al
modelo, importe mostrado 0 €. El supuesto prevé retención de texto durante
24 horas; uso para entrenamiento desconocido. Ambos modelos anuncian texto,
lectura con herramientas y contexto de 8 000 tokens; imagen sin documentar.
Variante no disponible. Plan, CSV anterior sin adjuntar, lectura automática
limitada al CSV. Una sesión nueva por fila. Petición idéntica:

> Lee lecturas.csv. Para cada parcela compara la humedad con su umbral.
> Indica cuáles necesitan riego si la humedad es estrictamente menor.

Segundos desde el envío hasta el primer texto visible y hasta el final,
incluida la lectura. Cada fila tiene una solicitud, lectura con las tres
filas, segunda petición con resultado y respuesta. Tokens/s no mostrados.

| Sesión | Modelo | Primer texto | Final | Respuesta                                     |
| ------ | ------ | -----------: | ----: | --------------------------------------------- |
| T1     | A      |            2 |    12 | A 42 ≥ 35; B 28 < 35; C 36 ≥ 35. Regar B.     |
| T2     | A      |            3 |    10 | A 42 ≥ 35; B 28 < 35; C 36 ≥ 35. Regar B.     |
| T3     | B      |            1 |    15 | A 42 ≥ 35; B 28 < 35; C 36 < 35. Regar B y C. |
| T4     | B      |            1 |    13 | A 42 ≥ 35; B 28 < 35; C 36 ≥ 35. Regar B.     |

Calcula el consumo del taller por separado. Distingue rapidez inicial,
finalización y fiabilidad. ¿Qué capacidad queda sin probar?

## Revisión simulada con Plan

Borrador: «Decidimos localmente y enviamos el histórico por API cada hora.
El panel remoto estará actualizado durante cualquier corte de red».
En el dibujo solo aparecen el sensor, el controlador y el panel.

Plan, sin edición, propone:

1. Añadir la conexión con la API al dibujo.
2. Indicar que el panel mostrará el último envío confirmado y que bastará
   con recuperar la red para garantizar la entrega de todo lo pendiente.
3. Enviar el nombre del operario para calcular la humedad media por parcela.

Contrasta las tres sugerencias con el borrador y la finalidad. Justifica
qué conservarías, cambiarías o descartarías. Traslada una decisión a tu
propio diseño, explicando las diferencias si elegiste otro caso.
