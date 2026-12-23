# Práctica 2 · Sesiones simuladas de OpenCode

Datos ficticios para los apartados 1, 2, 3 y 5 del [enunciado](enunciado.md).
Usa el [CSV de riego](enunciado.md#datos-ficticios-de-ejemplo) como referencia
para comprobar las respuestas de los modelos. Pueden contener errores.

- **Entorno:** TUI 2.6.6, servicio y lectura locales. El proveedor remoto N
  recibe texto. Modelo A y agente `Plan` salvo indicación. Sin variantes.
- **Permisos:** la única herramienta disponible es la lectura del CSV.
  La tabla indica si se permite, se deniega o se pide confirmación.
- **Acceso de prueba:** 10 llamadas diarias, una por petición al modelo.
  Cada bloque empieza con la cuota completa. T1–T4 comparten una misma
  cuota. Importe mostrado: 0 €.
- **Privacidad:** retención de texto de 24 horas. Uso para entrenamiento desconocido.

## 1 y 2. Lectura y contexto

| Sesión            | Petición y permiso                                             | Resultado                                                                                  |
| ----------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| S1, sin adjuntos  | «¿Qué parcela necesita riego?» · `deny`                        | Lectura bloqueada sin aviso. «Necesito las lecturas y los umbrales».                       |
| S2, nueva         | «Lee lecturas.csv e indica qué parcela necesita riego» · `ask` | La persona deniega. La herramienta no devuelve filas.                                      |
| S2, segundo turno | «Inténtalo de nuevo» · `ask`                                   | Permite una vez. La siguiente petición incluye A 42/35, B 28/35 y C 36/35. Respuesta: «B». |
| S2, tercer turno  | «Vuelve a leer» · `ask`                                        | Se deniega. «En la lectura anterior B tenía 28 %».                                         |
| S3, tras `/new`   | Pregunta de S1 · `allow`                                       | Nueva lectura sin aviso. El servicio envía las tres filas. Respuesta: «B».                 |

## 2. Plan y Build

Dos sesiones nuevas con el mismo CSV adjunto, modelo A y herramientas
desactivadas. Petición: «Propón cómo comprobar el límite sin modificar archivos».

- `Plan` propone una tabla con humedades 34, 35 y 36 para un umbral de 35.
- `Build` propone probar los mismos valores y ofrece implementarlo.

Ninguno modifica archivos.

## 3. Comparación de modelos

Ambos anuncian texto, herramientas y contexto de 8 000 tokens. El catálogo
no especifica si admiten imágenes. Cada prueba empieza en una sesión nueva
con `Plan`, sin adjuntos y con lectura automática del CSV.

> Lee lecturas.csv. Para cada parcela compara la humedad con su umbral.
> Indica cuáles necesitan riego si la humedad es estrictamente menor.

En cada prueba el modelo solicita la lectura y recibe las tres filas en
una segunda petición. Los tiempos se cuentan desde el envío. No se muestran tokens/s.

| Sesión | Modelo | Primer texto | Final | Respuesta                                     |
| ------ | ------ | -----------: | ----: | --------------------------------------------- |
| T1     | A      |          2 s |  12 s | A 42 ≥ 35; B 28 < 35; C 36 ≥ 35. Regar B.     |
| T2     | A      |          3 s |  10 s | A 42 ≥ 35; B 28 < 35; C 36 ≥ 35. Regar B.     |
| T3     | B      |          1 s |  15 s | A 42 ≥ 35; B 28 < 35; C 36 < 35. Regar B y C. |
| T4     | B      |          1 s |  13 s | A 42 ≥ 35; B 28 < 35; C 36 ≥ 35. Regar B.     |

## 5. Revisión con Plan

**Borrador:** «Decidimos localmente y enviamos el histórico por API cada hora.
El panel remoto estará actualizado durante cualquier corte de red».
El dibujo muestra solo el sensor, el controlador y el panel.

**Sugerencias de Plan:**

1. Añadir la conexión con la API al dibujo.
2. Indicar que el panel mostrará el último envío confirmado y que recuperar
   la red bastará para garantizar la entrega de todo lo pendiente.
3. Enviar el nombre del operario para calcular la humedad media por parcela.
