# Práctica 3. Del diseño al prototipo

**Trabajo individual.** Demuestra cómo tu proyecto convierte un dato en una
decisión útil. El prototipo es tu artefacto para llevar a la práctica lo
aprendido en la UD02 y comprobar si tu idea de la UD01 se sostiene con un
flujo concreto. Retoma tu propuesta de la UD01 o, si lo prefieres, adapta un
caso de clase; adapta las decisiones del dossier de la UD02 al flujo elegido
y elige un solo proceso que puedas mostrar de principio a fin.

El prototipo es código propio en `ud03/proyecto/`. Puedes usar OpenCode con
modelo como apoyo supervisado o desarrollarlo con tu editor y ejecutar las
pruebas por tu cuenta; ambas vías reciben el mismo crédito. Todo cambio
asistido debe revisarse y entenderse; el uso de IA no puntúa por sí mismo.

[Apuntes y ejemplo de riego](https://www.apuntesinformaticafp.com/cursos/proponer_solucion.html) · [Rúbrica](rubrica.md)

## 1. Construye el prototipo en `ud03/proyecto/`

Usa Python 3, su biblioteca estándar y un menú de terminal. El prototipo
debe funcionar sin conexión, sin cuentas y sin OpenCode en ejecución.

1. Carga un archivo de datos ficticios. Valida los campos y explica cada rechazo.
2. Calcula un indicador con los datos válidos. Muestra la decisión, la regla
   y los valores que la justifican. Si faltan datos fiables, avisa.
3. Guarda las decisiones entre ejecuciones. Permite consultar en el menú
   el resumen, los últimos datos, el estado, las decisiones, las alertas y el histórico.

Por ejemplo, un vivero calcula la humedad media por parcela y recomienda
regar cuando baja del 35 %. Si la única lectura es negativa, debe avisar
de que faltan datos válidos. La válvula puede seguir siendo manual.

## 2. Deja una prueba reproducible

Incluye dos archivos de ejemplo (normal y anómalo) y tus pruebas en
`proyecto/`. En `proyecto/README.md` indica desde qué carpeta y con qué
comandos se arranca el programa y se ejecutan las pruebas. Describe los
campos, unidades, regla y límites de la simulación.

Para cada caso anota **entrada, resultado esperado y resultado obtenido**:

- Caso normal.
- Valor justo en el límite de la regla.
- Dato inválido y motivo de rechazo.
- Archivo ausente.
- Segunda ejecución con los mismos datos: explica cómo evitas duplicados
  accidentales y comprueba que conservas el histórico.

## 3. Justifica tus decisiones en `ud03/practica.md`

- **Objetivo y áreas.** ¿Qué quieres mejorar? Si partes de una idea personal,
  sitúala en una empresa ficticia. Por ejemplo, en una asesoría, ¿quién usaría
  tu organizador de documentos para decidir qué justificantes pedir?
  Para cada área implicada, relaciona una tarea con su tecnología e indica
  qué sigue siendo manual.
- **Flujo.** Dibuja el recorrido de un dato desde la entrada hasta la
  pantalla y el histórico. Distingue lo que funciona de lo simulado.
- **Seguridad.** Para cada área, describe un riesgo, su consecuencia y la
  medida elegida. Indica cómo la comprobaste o qué falta por comprobar.
- **Cambios.** Documenta al menos un cambio respecto al diseño inicial:
  qué ocurría, qué modificaste, por qué ayuda al objetivo y qué prueba
  lo demuestra. Al explicar los límites, recupera la pregunta 6 de la UD01
  para el caso elegido: ¿qué has podido comprobar con el prototipo y qué
  necesitarías observar en condiciones reales para saber si mejora el proceso?
  Basta con proponer cómo lo medirías. Puedes enlazar al `README.md` para
  evitar repetir resultados.
  Si usaste IA, explica una sugerencia que aceptaste, modificaste o rechazaste
  y cómo la verificaste. Si trabajaste sin IA, explica tu revisión manual.

## 4. Explica el proyecto en `ud03/video.mp4`

**Duración máxima: dos minutos.** Graba la ventana del programa con voz
o rótulos legibles. No hace falta cámara. Explica el problema, muestra
una decisión normal y una anomalía, consulta el histórico y defiende un
cambio con su prueba. Cierra con un límite del prototipo.

Usa solo datos sintéticos. Antes de guardar el vídeo, comprueba que se
reproduce y que no aparecen nombres, rutas personales, notificaciones ni
credenciales. Comprime la grabación si es necesario para subirla con Git.

**Si hay una incidencia con el vídeo.** Antes de etiquetar, comprueba desde
una copia limpia que `ud03/video.mp4` está incluido, se reproduce, dura como
máximo dos minutos y permite identificar el cambio y su prueba. Si falta o
falla, añade el archivo o vuelve a exportarlo. Si se pasa de tiempo o la
prueba no se distingue, recorta o repite ese fragmento.

Si ya has presentado la práctica, conserva la etiqueta original. Dentro
del plazo y si te quedan versiones, publica la entrega completa corregida
con la siguiente etiqueta. Si ha vencido el plazo o has usado las tres
versiones, comunica la incidencia al docente por el canal privado del curso
e indica la etiqueta afectada. Espera sus indicaciones antes de volver a
presentar. No publiques el vídeo en abierto.

El **congreso presencial es voluntario**. Participar no modifica la nota
ni sustituye al vídeo. Es independiente de la prueba escrita de evaluación.
La entrega privada no autoriza su difusión.

## Entrega

Prueba los comandos desde una copia limpia. Incluye `proyecto/`, `practica.md`
y `video.mp4` en el mismo commit de tu repositorio privado. Publica la rama
y la etiqueta **`practica-dasp-03-v1`** según el
[procedimiento 0-B](https://www.apuntesinformaticafp.com/actividades/preparacion/repositorio-practicas.html).
Para revisiones usa `practica-dasp-03-v2` o `practica-dasp-03-v3` sin mover las anteriores.
