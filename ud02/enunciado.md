# Práctica 2. OpenCode, modelos y arquitectura

Edición del 23/12/2026 · [Rúbrica](rubrica.md) · [Sesiones simuladas](sesiones.md)

## El encargo

En esta unidad OpenCode es el objeto de estudio y un caso observable para
explicar la arquitectura de una solución digital. No se programa ni se
construye el prototipo: eso queda para la UD3. Se usa la interfaz de terminal
de OpenCode, no una interfaz web.

Revisa las clases de
[Buscando soluciones](https://www.apuntesinformaticafp.com/cursos/buscando_soluciones.html).
La práctica acumula **dos a tres horas** dentro de las 10 horas del tema.
Prepara las secciones durante las clases y el taller. En el cierre realiza
el test, completa lo pendiente y revisa el dossier con la [rúbrica](rubrica.md).

Elige **un caso** para trabajar:

- **Caso común: riego de castaños.** Lecturas ficticias de humedad y umbral de
  varias parcelas. La regla es que una parcela necesita riego si su humedad es
  menor que el umbral.
- **Caso opcional: ingresos y gastos.** Movimientos ficticios de una cuenta
  corriente con nómina, alquiler y transferencias entre cuentas propias.
- **Caso opcional: comidas y colesterol.** Descripción o imagen sintética de
  un plato, sin cantidades y sin datos de salud reales. No es una consulta
  médica ni nutricional.
- **Caso opcional: rutina de fuerza.** Perfil ficticio con objetivo, días
  disponibles y material. Cambia una restricción y compara en una sesión
  nueva.

Todos los archivos, imágenes y perfiles deben ser **ficticios o sintéticos**.
No uses datos personales, extractos bancarios reales, información de salud,
fotos identificativas, credenciales ni tokens. El trabajo es **individual**.
No necesitas contratar una suscripción ni pagar por uso: puedes usar los
modelos gratuitos disponibles o las [sesiones simuladas](sesiones.md).
Si falta instalación, cuota, conexión, permisos o un segundo modelo, usa
el ejemplo para cualquier sección o para todas, con el mismo máximo y sin
ejecución posterior obligatoria. Distingue observaciones propias, datos
simulados e inferencias. Puedes comparar el riego y diseñar otro caso.

El taller de comparación de modelos es formativo y no se entrega aparte:
sus notas, fichas y conclusiones se incorporan a esta práctica. Una sola
entrega reúne toda la evidencia.

## 1. Ficha de sesión y observación de OpenCode

Prepara una carpeta de trabajo con los archivos ficticios del caso elegido y
abre OpenCode en ella o analiza S1–S3 del ejemplo. Documenta:

- Proveedor, modelo, variante si aparece, agente principal y sesión que estás
  usando. Indica el tipo de acceso (gratuito, suscripción o pago por uso).
- Qué parte del sistema es local y qué parte es remota: interfaz, sesión,
  contexto, configuración, permisos, herramientas, proveedor y modelo.
- El flujo observable: persona usuaria → interfaz → servicio local de OpenCode
  → proveedor → modelo → solicitud de herramienta (`tool calling`) → permiso
  → ejecución → resultado → nueva petición.
- Cómo compruebas la respuesta y qué información sale de tu equipo.

Deja claro qué has observado directamente y qué deduces del funcionamiento o
de la documentación.

## 2. Permisos, herramientas y contexto

Trabaja solo con lectura del archivo ficticio del caso (si usas una imagen,
prepara también una ficha de texto). Bloquea edición, comandos,
acceso exterior y delegación. Si no puedes comprobarlo, usa la simulación.
Registra al menos una lectura:

- Pide al agente que lea el archivo del caso. Si aparece una solicitud de
  permiso, **deniégala** primero y anota qué puede saber el modelo en ese
  momento. Después **concédela** y distingue solicitud, autorización y
  resultado. Si se permite o bloquea automáticamente, registra lo ocurrido
  sin inventar una confirmación. Completa el contraste con S2 y S3.
- Explica qué entra en el contexto al adjuntar un archivo con `@`, al ejecutar
  un comando con `!`, al pegar texto o al recibir el resultado de una
  herramienta.
- Abre una sesión nueva con `/new` y repite la pregunta sin adjuntar el
  archivo. Comprueba si hubo otra lectura. Explica qué información falta y
  qué se conserva del proyecto. Usa S3 si sigues la vía simulada.
- Usa `Plan` y `Build` con el mismo modelo y los mismos datos. Pide una
  explicación o un plan sin dejar que editen archivos y compara qué puede hacer
  cada agente. Si el agente intenta editar, deniega el permiso.
- Si tu modelo o tu versión lo permiten, observa el efecto de cambiar solo la
  variante. Si no existen variantes o la interfaz no ofrece alguna función,
  explica por qué no puedes hacer la comparación. No uses `/undo` o `/redo`
  sobre archivos que no quieras modificar.

## 3. Comparativa de modelos

Compara **dos modelos** siguiendo el protocolo de la clase taller. Puedes
elegir el caso común o uno de los casos opcionales.

- Usa la **misma petición**, los mismos archivos, el mismo agente y la misma
  variante solicitada. Si un modelo no ofrece esa variante, indícalo y no la
  sustituyas sin decirlo.
- Abre una **sesión nueva** para cada prueba. Repite al menos dos veces si
  puedes.
- Registra versión, fecha, proveedor, modelo, variante, agente y tipo de acceso.
  Distingue capacidades anunciadas de las probadas y herramientas utilizadas.
- Comprueba **capacidades**: texto, imagen, herramientas y contexto. Para la
  imagen usa solo una imagen sintética o una descripción textual claramente
  identificada.
- Valora la **calidad** con la misma tarea y una comprobación a mano: ¿acierta,
  usa los datos, cumple instrucciones y reconoce lo que no sabe?
- Desde el envío mide el tiempo hasta el primer texto visible y hasta el
  final con herramientas y esperas, o interpreta los tiempos facilitados.
  Mide **tokens por segundo solo si la interfaz o el
  proveedor lo muestra**; si no aparece, anota «no disponible». No inventes
  métricas.
- Revisa consumo, cuota o coste y las condiciones de privacidad del proveedor
  (retención, uso para entrenar u otras condiciones consultadas).
- Cierra con una **decisión justificada**: para esta tarea usaría… porque…; no
  lo usaría para… porque…; y qué cambiaría tu elección.

Si falta una prueba comparable, utiliza T1–T4 como pareja de referencia.
Puedes añadir observaciones propias o de un compañero con su procedencia.
Explica qué diferencias impiden atribuir un resultado al modelo.

Plantilla orientativa para cada modelo:

```text
Fecha y proveedor:
Modelo, variante y agente:
Tipo de acceso (gratuito, suscripción o pago por uso):
Capacidades observadas (texto / imagen / herramientas / contexto):
Tarea, archivos y petición usada:
Sesión nueva y número de repeticiones:
¿Leyó el archivo? Permiso solicitado y resultado:
Calidad y comprobación a mano:
Tiempo hasta primera respuesta / tiempo total:
Tokens/s (si aparece) / consumo, coste o cuota:
Condiciones de privacidad consultadas:
Decisión: sirve para... y no lo usaría para...
Limitaciones de esta prueba:
```

## 4. Datos, arquitectura, IA y continuidad

A partir del caso elegido, explica:

- Dato e información: qué dato usas, de dónde procede, con qué finalidad,
  frecuencia, calidad y responsable. Recorre su ciclo de vida: captura,
  validación, tratamiento, uso, conservación y eliminación o anonimización.
- Qué componentes y flujos forman la solución conceptual y dónde se procesa,
  guarda y consulta cada dato. Sitúa lo local, la nube y la arquitectura
  híbrida; usa mist, edge, fog, cloud u on-premise solo cuando tenga sentido
  en tu caso. Recuerda que on-premise es una forma de despliegue, no un nivel
  más de la escala.
- Qué API o servicio externo existe o haría falta, qué datos intercambia y qué
  alternativa usarías si no está disponible.
- Si basta una regla sencilla o si la IA aporta valor. Si no la necesitas,
  justifícalo; no añadas IA porque sí. Si la usas, indica qué aporta, qué
  coste y mantenimiento implica y qué no resuelve.
- Continuidad: qué seguiría funcionando si falla un sensor, la red, la nube, el
  proveedor o el modelo, y qué se puede recuperar después.

Incluye un diagrama o esquema sencillo de componentes y flujos. Integra
estas decisiones brevemente en el esquema o en tus notas:

- Contrasta una ventaja de la nube con el coste o dependencia frente a la
  alternativa local. Incluso si eliges local, explica qué enviarías a un
  almacén remoto, cómo confirmarías la escritura, quién consultaría los
  datos y cómo comprobarías la recuperación de una copia.
- Si el flujo desbordase la revisión manual, ¿cómo validarías y agruparías
  los datos? Propón una predicción con IA y compara su beneficio esperado
  con el coste de servicio y revisión. Puedes razonar sin precios reales.
- Compara objetivos de análisis de dos empresas, elige un indicador para
  la tuya y explica qué decisión cambiarías según su evolución.
- Usa el taller para explicar una tarea de desarrollo de aplicaciones
  que podría mejorar con IA, su límite y qué comprobaría el equipo.

## 5. Seguridad, privacidad y revisión

- Identifica al menos cuatro riesgos pertinentes en una tabla con origen o
  ubicación, consecuencia y medida proporcionada. Puedes usar como referencia
  lectura falsa del sensor, datos personales en un documento, credencial
  visible, instrucción oculta en contenido externo, recomendación inventada
  del modelo o caída del proveedor.
- Explica qué datos salen de tu equipo, qué permisos y herramientas usas, cómo
  proteges credenciales y cómo contrastas una posible alucinación o una
  inyección de prompt.
- Aplica un principio de protección de datos a un supuesto en que el
  registro identificase a alguien. Concreta qué cambiarías y cómo lo verificarías.
- Revisa tu borrador con `Plan` sin edición o analiza el borrador y las tres
  sugerencias de la revisión simulada. Aplica una decisión a tu diseño.
  Si usas agente, pídele que señale una incoherencia, una afirmación sin
  respaldo o una conexión
  ausente. Valida **tres sugerencias** y clasifícalas como aceptadas,
  modificadas o rechazadas, explicando por qué. Tú conservas la autoría y la
  decisión.
- Anota al menos un supuesto que no puedas verificar y qué evidencia
  necesitarías para confirmarlo.

## Cómo presentar el trabajo

En `ud02/` de tu repositorio privado de prácticas encontrarás `enunciado.md`,
[rubrica.md](rubrica.md) y [sesiones.md](sesiones.md). Consúltalos antes
de empezar y conserva los originales.

Crea en **ese mismo directorio** `practica.md` con las cinco secciones
anteriores en texto estructurado y **sin formato elaborado** (sin portada,
introducción, conclusiones, bibliografía ni capturas). Usa encabezados, listas
y tablas. No hace falta un informe formal.

Si creas archivos de datos ficticios, guárdalos en `ud02/` o en
`ud02/datos/` y referéncialos desde `practica.md`. Si usas una imagen
sintética, guárdala en `ud02/` con un nombre claro, en `.png`, `.jpg`/`.jpeg`
o `.avif`, con un máximo de 10 MB, y explica qué querías comprobar con ella.
No subas fotos personales.

- Aplica los conceptos a tu caso: no copies definiciones de los apuntes.
- Separa lo observado de lo inferido y marca lo «por comprobar».
- No inventes métricas, precios, cuotas ni condiciones de privacidad.
- No construyas código, prototipo ni despliegue.

Registra `ud02/practica.md` y los archivos que lo acompañen en Git y publica
la rama en tu repositorio privado. Sobre el commit que presentas crea y
publica la etiqueta **`practica-dasp-02-v1`**. Es esa versión la que se
corrige. Sigue el procedimiento de la
[práctica 0-B](https://www.apuntesinformaticafp.com/actividades/preparacion/repositorio-practicas.html).
Para una segunda o tercera versión usa `practica-dasp-02-v2` o
`practica-dasp-02-v3`, sin borrar ni mover las anteriores.

## Datos ficticios de ejemplo

Puedes usar estos datos o crear otros inventados, siempre sin información
real.

**Riego de castaños** (`lecturas.csv`):

```text
parcela,fecha,hora,humedad_pct,umbral_pct
A,2026-12-18,08:00,42,35
B,2026-12-18,08:00,28,35
C,2026-12-18,08:00,36,35
```

**Ingresos y gastos** (`movimientos.csv`):

```text
fecha,concepto,importe
2026-12-01,nomina,1800
2026-12-02,alquiler,-900
2026-12-03,transferencia a cuenta de ahorro,-200
2026-12-03,transferencia desde cuenta corriente,200
2026-12-05,supermercado,-120
```

**Comidas y colesterol:** crea una ficha ficticia sin cantidades, por ejemplo
«plato de garbanzos con verduras y pan; postre: fruta», o una imagen
sintética. Pregunta al modelo qué puede afirmar y qué está suponiendo.

**Rutina de fuerza:** inventa un perfil ficticio con objetivo, días
disponibles y material, por ejemplo «persona adulta ficticia; objetivo:
resistencia general; dos días por semana; mancuernas de 5 kg y banco».
Después cambia una sola restricción y repite la petición en una sesión nueva
sin adjuntar el perfil.
