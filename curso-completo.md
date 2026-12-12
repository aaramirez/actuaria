# Ciencia de datos actuariales

> La matemática, los datos y los sistemas detrás de un seguro: mortalidad y seguros de vida, tarificación no vida con GLM y credibilidad, reservas con triángulos, reaseguro y solvencia, y la tecnología que los pone en marcha: sistemas de pólizas y siniestros, motores de tarificación, plataformas de cálculo actuarial, telemática e IoT y modelos en producción.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/actuaria/

---

# Tabla de contenido

*Los 18 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/actuaria/temario.html.

## Parte 1 · El seguro, sus datos y sus sistemas

Por qué funciona un seguro, qué datos tiene una aseguradora y por qué sistemas viaja una póliza de la cotización al pago del siniestro.

### 01. Cómo funciona un seguro

Juntar riesgos para que el azar de cada uno se vuelva predecible en el grupo, y lo que hacen con eso el actuario y el científico de datos.

- Mutualizar: muchos pagan poco para que pocos reciban mucho
- La ley de los grandes números y el teorema central del límite en una cartera de pólizas
- Prima pura, recargos de gastos, utilidad y seguridad: la prima comercial
- Ramos de vida y de no vida, y la diferencia entre ahorro y protección
- Selección adversa y riesgo moral: lo que el asegurado sabe y la aseguradora no
- El ciclo del producto: diseño, tarifa, suscripción, siniestro, reserva y reaseguro
- El actuario, el científico de datos y el ingeniero: qué decide y qué construye cada uno
- La aseguradora ficticia del curso y sus dos carteras
- La matemática a fondo: Probabilidad, cap. 13 «Sumas de muchas variables: ley de los grandes números y teorema central del límite»; Teoría del riesgo, cap. 3 «Principios de cálculo de primas»

**Laboratorios**

- Mutualización: agrega asegurados a una cartera y mira cómo se estrecha la distribución del costo por persona
- De la prima pura a la comercial: mueve gastos, utilidad y margen de seguridad y mira la prima final y la probabilidad de pérdida del año

**La idea clave:** El seguro convierte un riesgo individual impredecible en un costo colectivo predecible.

### 02. Los sistemas de una aseguradora: pólizas, siniestros, facturación y canales

El mapa de sistemas del seguro visto desde el actuario: qué registro deja cada sistema cuando una póliza se emite, cambia, se cobra o tiene un siniestro, y cuáles de esos registros alimentan los modelos.

- El mapa en una página: cotizador, administración de pólizas (PAS), facturación y cobranza, siniestros, reaseguro y contabilidad (el recorrido completo está en Cómo funciona una aseguradora)
- Lo que deja la póliza: emisión, endosos, renovaciones y anulaciones como registros con fecha (el *core* a fondo está en Core de seguros)
- Lo que deja el siniestro: aviso, reserva inicial, ajustes de reserva, pagos y recobros (el proceso a fondo está en Siniestros)
- Lo que deja la cobranza: recibos, primas fraccionadas y la póliza que se anula por falta de pago, y por qué importan para la prima devengada
- Lo que deja el canal: corredor, agente, banco o venta en línea como variable del modelo (los canales a fondo están en Canales y distribución de seguros)
- Los estándares de datos del seguro: ACORD y sus mensajes
- Ejemplos del mercado: Guidewire, Duck Creek y Sapiens; sistemas heredados y migraciones

**Laboratorios**

- Sigue una póliza de automóvil por los sistemas: cotiza, emite, cobra la primera cuota, registra un choque y págalo, y mira qué sistema actúa y qué datos pasa en cada paso
- Qué ve cada sistema: elige un evento (emisión, endoso, cuota impaga, choque, recobro) y mira qué tablas cambian en cada sistema y cuáles llegan al almacén actuarial

**La idea clave:** Una aseguradora es una cadena de sistemas que comparten la póliza: si el producto está bien configurado una sola vez, la cotización, la emisión y el siniestro hablan el mismo idioma.

### 03. Los datos de una aseguradora: pólizas, exposición y siniestros

Las tablas que salen de esos sistemas, la exposición como medida del riesgo, el almacén actuarial y los errores que arruinan un modelo.

- La tabla de pólizas: vigencias, coberturas, sumas aseguradas y características del riesgo
- La exposición: años-póliza, años-persona y por qué una póliza de seis meses cuenta la mitad
- La tabla de siniestros: fechas de ocurrencia, de aviso y de pago, y montos pagados y reservados
- Año de ocurrencia, año de suscripción y año calendario
- Frecuencia, severidad, costo por póliza y siniestralidad
- El almacén de datos actuarial: fotografías mensuales, historia de cambios y la conciliación con contabilidad (a fondo en Ingeniería de datos)
- Calidad de datos: duplicados, siniestros sin póliza, inflación, cambios de proceso y pruebas automáticas
- Conjuntos de datos actuariales públicos para practicar

**Laboratorios**

- Exposición: dibuja las vigencias de diez pólizas sobre el calendario y mira la exposición de cada año
- De la póliza al indicador: filtra la cartera de automóvil por segmento y mira frecuencia, severidad y siniestralidad; luego siembra duplicados y siniestros sin póliza y mira cuánto se desvían

**Prácticas**

- Carga en R o Python un conjunto público de pólizas de automóvil con su exposición y número de siniestros (por ejemplo, el de responsabilidad civil de Francia del paquete *CASdatasets*). Qué observar: cuánto cambia la frecuencia si se divide por número de pólizas en lugar de por exposición

**La idea clave:** Todo indicador actuarial se divide por la exposición, no por el número de pólizas, y solo vale si los datos cuadran con contabilidad.

## Parte 2 · Seguros de vida

La probabilidad de morir a cada edad, el valor del dinero en el tiempo y su combinación en primas y reservas que duran décadas.

### 04. Mortalidad y tablas de vida

Cómo se mide la probabilidad de morir a cada edad y cómo se construye una tabla a partir de datos.

- La tabla de vida: lₓ, dₓ, qₓ y pₓ
- Supervivencia, fuerza de mortalidad y esperanza de vida
- Leyes de mortalidad: Gompertz y Makeham
- Construir una tabla con datos: tasas brutas, exposición central y graduación
- Tablas por sexo, de asegurados y de población, y la selección inicial
- La tabla como dato: formatos, versiones y el repositorio público de tablas de la Society of Actuaries
- La matemática a fondo: Matemática actuarial, cap. 4 «Fundamentos de la teoría de la mortalidad: la función de supervivencia»; Matemática actuarial, cap. 5 «Tablas de mortalidad: construcción, edades fraccionarias y tablas selectas»; Matemática actuarial, cap. 6 «Leyes de mortalidad y teoría de la población»
- La matemática a fondo: Matemática actuarial, cap. 15 «Graduación de tasas brutas de mortalidad»

**Laboratorios**

- Tabla de vida interactiva: mueve los parámetros de Gompertz-Makeham y mira las curvas de qₓ, de supervivencia y la esperanza de vida
- Graduación: suaviza las tasas brutas de mortalidad de la aseguradora y mira el equilibrio entre ajuste y suavidad

**Prácticas**

- Descarga de la *Human Mortality Database* (gratuita con registro) las tasas de mortalidad de un país y grafica qₓ en escala logarítmica para varias décadas. Qué observar: dónde la curva es casi una recta y cuánto ha bajado la mortalidad a cada edad

**La idea clave:** La mortalidad crece casi exponencialmente con la edad, y por eso unos pocos parámetros describen toda una tabla.

### 05. Valor presente actuarial y rentas vitalicias

Descontar con interés y con supervivencia a la vez: el valor de pagos que solo ocurren si la persona vive.

- Interés compuesto y factor de descuento v
- El valor presente actuarial: un pago que depende de sobrevivir, ₜEₓ
- Rentas vitalicias anticipadas y vencidas, temporales y diferidas: äₓ y aₓ
- Pagos fraccionados: rentas mensuales
- De las funciones de conmutación al cálculo vectorizado: la misma renta en una hoja, en R y en Python
- Sensibilidad a la tasa de interés y a la mortalidad
- La matemática a fondo: Matemática financiera, cap. 3 «Interés compuesto: tasas efectivas y nominales»; Matemática actuarial, cap. 7 «Primas únicas de los seguros de muerte y de vida»; Matemática actuarial, cap. 8 «Rentas vitalicias»

**Laboratorios**

- Calculadora de rentas: mueve edad, tasa de interés y diferimiento y mira el valor de una renta vitalicia de 1 por año
- Flujo actuarial: mira cada pago futuro de una renta multiplicado por su probabilidad de supervivencia y su descuento, y súmalos

**Prácticas**

- Calcula äₓ para todas las edades de una tabla pública con una sola expresión vectorizada en `numpy` y compárala con el resultado del paquete *lifecontingencies* de R. Qué observar: que coinciden y cuánto más rápido es el cálculo vectorizado que el bucle

**La idea clave:** Un pago futuro vale su monto por la probabilidad de que ocurra por el descuento del tiempo.

### 06. Seguros de vida: primas y reservas matemáticas

Seguros temporales, vitalicios y dotales, la prima que equilibra lo que se cobra y lo que se promete, y la reserva que crece en el tiempo.

- Seguros temporal, vitalicio y dotal: Aₓ y sus variantes
- El principio de equivalencia: la prima neta nivelada
- Primas con gastos: la prima de inventario y la comercial
- La reserva matemática: prospectiva y retrospectiva
- Por qué la reserva crece: la prima nivelada frente al costo creciente del riesgo
- La ecuación de Thiele: la reserva en tiempo continuo
- Valores de rescate y la ganancia de la aseguradora año a año
- La matemática a fondo: Matemática actuarial, cap. 9 «Prima natural, prima nivelada y la pérdida del asegurador»; Matemática actuarial, cap. 10 «Reservas matemáticas»; Matemática actuarial, cap. 11 «Primas comerciales, valores garantizados y reservas modificadas»

**Laboratorios**

- Prima nivelada: elige el tipo de seguro, la edad y el plazo, y mira la prima neta y la comparación con el costo anual del riesgo
- Reserva en el tiempo: recorre los años de una póliza dotal y mira cómo se acumula y se libera la reserva

**Prácticas**

- En R con el paquete *lifecontingencies*, o en Python, calcula la prima neta nivelada y la reserva de un seguro dotal a 20 años con una tabla pública. Qué observar: en qué año la reserva supera la mitad de la suma asegurada

**La idea clave:** Prima nivelada hoy, riesgo creciente mañana: la reserva es la diferencia acumulada.

### 07. Rentas, pensiones y riesgo de longevidad

Cuando el riesgo no es morir pronto sino vivir más de lo previsto: pensiones, rentas y cómo se proyecta y se cubre la longevidad.

- Planes de beneficio definido y de contribución definida
- El pasivo de un plan de pensiones y los métodos de financiamiento
- Seguros sobre varias vidas: conjuntas y de último sobreviviente
- Riesgo de longevidad: mortalidad que mejora más de lo esperado
- Proyectar la mortalidad futura con Lee-Carter: la descomposición en valores singulares y el pronóstico del índice
- Coberturas de longevidad y su transferencia a reaseguradores y mercados
- La matemática a fondo: Matemática actuarial, cap. 12 «Grupos al primer y al último fallecimiento»; Álgebra lineal avanzada, cap. 12 «La descomposición en valores singulares»; Series de tiempo, cap. 7 «Procesos integrados: ARIMA»
- La matemática a fondo: Matemática actuarial, cap. 16 «Proyección de mortalidad y riesgo de longevidad»; Matemática actuarial, cap. 19 «Financiamiento de pensiones: métodos de costeo, pasivo actuarial y déficit»

**Laboratorios**

- Longevidad: mueve la mejora anual de la mortalidad y mira cuánto crece la reserva de la cartera de rentas
- Lee-Carter: ajusta el modelo a una matriz de mortalidad simulada, mira los tres componentes y arrastra el horizonte de pronóstico para ver abrirse el abanico

**Prácticas**

- Ajusta Lee-Carter en R con el paquete *StMoMo* (o en Python con `numpy` y la SVD) a los datos de un país de la *Human Mortality Database*. Qué observar: cuánto sube la esperanza de vida a los 65 años en el pronóstico a veinte años

**La idea clave:** En las rentas, el riesgo es la buena noticia: que la gente viva más.

## Parte 3 · No vida: tarificación

Cuántos siniestros, de qué tamaño y cuánto debe pagar cada asegurado según su perfil y su propia historia.

### 08. Frecuencia, severidad y el modelo de riesgo colectivo

Modelar cuántos siniestros ocurren y cuánto cuesta cada uno, y combinarlos en la pérdida total de la cartera.

- Frecuencia: Poisson, binomial negativa y la sobredispersión
- Severidad: gamma, lognormal, Pareto y las colas pesadas
- Ajustar distribuciones: máxima verosimilitud y bondad de ajuste
- Deducibles, límites y siniestros grandes
- El modelo colectivo: la suma aleatoria de siniestros aleatorios
- Calcular la distribución agregada: recursión de Panjer, transformada rápida de Fourier y simulación
- La matemática a fondo: Teoría del riesgo, cap. 5 «Distribuciones de la cuantía de la reclamación»; Teoría del riesgo, cap. 6 «Distribuciones del número de siniestros»; Teoría del riesgo, cap. 7 «Teoría colectiva del riesgo»

**Laboratorios**

- Ajuste de severidad: superpone gamma, lognormal y Pareto sobre los siniestros de automóvil y mira cuál sigue la cola
- Deducible y límite: mueve los dos y mira cuánto baja la prima pura y qué parte de la cola queda sin cubrir
- Pérdida agregada: combina una frecuencia y una severidad y mira la distribución de la pérdida anual de la cartera

**Prácticas**

- Ajusta en R con *fitdistrplus* (o en Python con `scipy.stats`) una gamma y una lognormal a un conjunto público de severidades de siniestros. Qué observar: cuál ajusta mejor el centro y cuál la cola

**La idea clave:** Prima pura = frecuencia esperada × severidad esperada, y el riesgo está en la variabilidad de las dos.

### 09. Tarificación con modelos lineales generalizados y árboles

La tarifa por perfil de riesgo: modelos de Poisson y gamma con exposición, relatividades, y cuándo un modelo de árboles mejora la tarifa.

- De la tarifa única a la tarifa por segmento: variables tarifarias
- El GLM aplicado a seguros
- Frecuencia con Poisson y enlace logarítmico, y la exposición como *offset*
- Severidad con gamma y costo por póliza con Tweedie
- Relatividades: del coeficiente al factor multiplicativo de la tarifa
- Elegir y agrupar variables, interacciones y validación
- GLM frente a árboles potenciados (*gradient boosting*): precisión, interpretabilidad y regulación (los modelos generales están en Datos e IA)
- La matemática a fondo: Teoría del riesgo, cap. 8 «Primas a priori: tarificación con modelos lineales generalizados»; Modelos lineales, cap. 11 «Regresión logística y modelos lineales generalizados»; Aprendizaje automático, cap. 7 «Árboles y ensambles: bosques y boosting»
- A fondo: Aprendizaje automático, cap. 11 «Interpretabilidad: explicar un modelo y una predicción»

**Laboratorios**

- Tarifa por factores: activa variables (edad, zona, potencia) y mira cómo cambian las relatividades y la prima de cinco conductores
- Con y sin *offset*: ajusta la frecuencia ignorando la exposición y mira el sesgo en las pólizas cortas

**Prácticas**

- Con un conjunto público de pólizas de automóvil, ajusta en R (`glm` con familia Poisson) o en Python (*statsmodels*) un modelo de frecuencia con la exposición como *offset*, y compáralo con un modelo de *LightGBM* con objetivo Poisson. Qué observar: qué variables tienen las relatividades más altas y cuánto mejora el modelo de árboles

**La idea clave:** Una tarifa multiplicativa es un GLM con enlace logarítmico: cada variable aporta un factor.

### 10. Teoría de la credibilidad y sistemas *bonus-malus*

Cuánto confiar en la experiencia propia de un asegurado o de un grupo frente a la de toda la cartera.

- El problema: un grupo pequeño con un año malo, ¿es mal riesgo o mala suerte?
- Credibilidad completa y parcial
- El modelo de Bühlmann: el factor Z = n / (n + k)
- Bühlmann-Straub con exposiciones distintas
- La lectura bayesiana: Poisson-gamma y la prima a posteriori
- Sistemas *bonus-malus*: niveles, transiciones, la distribución estacionaria y el registro de historial que los hace posibles
- La matemática a fondo: Teoría del riesgo, cap. 9 «Teoría de la credibilidad y sistemas *bonus-malus*»; Estadística bayesiana, cap. 11 «Modelos jerárquicos y Bayes empírico»; Procesos estocásticos, cap. 8 «Distribución estacionaria y comportamiento límite»

**Laboratorios**

- Factor de credibilidad: mueve años de experiencia y variabilidad entre grupos y mira cuánto pesa la experiencia propia en la prima
- *Bonus-malus*: diseña las reglas de subida y bajada de nivel y mira cómo se reparte la cartera después de diez años

**La idea clave:** La prima justa es un promedio ponderado entre lo que dice tu historia y lo que dice la cartera.

## Parte 4 · Reservas, reaseguro y solvencia

Lo que la aseguradora ya debe, cuán seguro es ese número, qué parte del riesgo cede y cuánto capital necesita para el año malo.

### 11. Triángulos de desarrollo y el método *chain ladder*

Proyectar cuánto costarán al final los siniestros que ya ocurrieron, incluidos los que aún no se han avisado, a partir de los datos del sistema de siniestros.

- Por qué hacen falta reservas de siniestros: avisos tardíos y pagos que tardan años
- Reserva de siniestros pendientes, IBNR y la reserva de primas no devengadas
- El triángulo: del movimiento de siniestros a la matriz de años de ocurrencia por años de desarrollo
- Factores de desarrollo, promedio ponderado y factor de cola
- *Chain ladder* paso a paso: completar el triángulo
- Bornhuetter-Ferguson y el uso de una siniestralidad esperada
- Cuándo falla *chain ladder*: cambios de proceso, inflación y años recientes
- La matemática a fondo: Teoría del riesgo, cap. 10 «Reservas estocásticas: triángulos, *chain ladder*, Mack y *bootstrap*»

**Laboratorios**

- Del movimiento al triángulo: agrupa los pagos de cada siniestro por año de ocurrencia y de desarrollo y mira armarse el triángulo celda a celda
- *Chain ladder* en vivo: elige los factores de desarrollo del triángulo de automóvil y mira cómo se completa y cuánta reserva resulta; luego mueve la siniestralidad esperada y compáralo con Bornhuetter-Ferguson

**Prácticas**

- En R con el paquete *ChainLadder* o en Python con *chainladder*, corre el método sobre uno de los triángulos de ejemplo que traen. Qué observar: qué año de ocurrencia concentra la mayor parte de la reserva y por qué

**La idea clave:** El pasado de los años viejos dice cómo se desarrollarán los años nuevos.

### 12. La incertidumbre de las reservas: Mack, *bootstrap* y modelos individuales

La reserva es una estimación: cuánto puede equivocarse, cómo se mide ese error y qué aportan los datos de cada siniestro.

- Error de estimación y error de proceso
- El modelo de Mack: error estándar del *chain ladder* sin suponer una distribución
- *Chain ladder* como GLM: el modelo de Poisson sobredisperso
- *Bootstrap* de residuos: la distribución completa de la reserva
- Percentiles, margen de riesgo y la reserva de mejor estimación
- Reservas con datos individuales y aprendizaje automático: qué gana el modelo siniestro a siniestro
- La matemática a fondo: Teoría del riesgo, cap. 10 «Reservas estocásticas: triángulos, *chain ladder*, Mack y *bootstrap*»; Inferencia estadística, cap. 12 «Remuestreo: permutaciones y *bootstrap*»; Aprendizaje automático, cap. 7 «Árboles y ensambles: bosques y boosting»
- A fondo: Aprendizaje automático, cap. 16 «Reservas siniestro a siniestro con aprendizaje automático»

**Laboratorios**

- *Bootstrap* del triángulo: remuestrea residuos y mira cómo se forma la distribución de la reserva y su percentil 99,5 %
- Mack: cambia un solo factor atípico del triángulo y mira cuánto crece el error estándar

**Prácticas**

- Con *chainladder* en Python, corre el modelo de Mack y el *bootstrap* sobre el mismo triángulo de ejemplo. Qué observar: si los dos dan un error estándar parecido y cuál tiene la cola más larga

**La idea clave:** Una reserva se informa con su incertidumbre: el número solo esconde el riesgo.

### 13. Reaseguro y modelos de catástrofes

Cómo una aseguradora cede parte de su riesgo, cuánto le cuesta, qué le queda y cómo se simula una catástrofe que todavía no ocurrió.

- Para qué sirve: estabilizar resultados, aumentar capacidad y proteger el capital
- Contratos proporcionales: cuota parte y excedente
- Contratos no proporcionales: exceso de pérdida por riesgo y por evento, y *stop loss*
- Precio del exceso de pérdida: método de experiencia y de exposición
- Modelos de catástrofes: peligro, vulnerabilidad, exposición y finanzas; ejemplos del mercado como Verisk y Moody's RMS, y el marco abierto Oasis LMF
- Retención óptima: costo del reaseguro frente a capital liberado
- Cuentas técnicas y *bordereaux*: el intercambio de datos con el reasegurador
- La matemática a fondo: Teoría del riesgo, cap. 11 «El reaseguro: formas y primas»; Teoría del riesgo, cap. 12 «La solvencia del asegurador y la retención óptima»; Teoría del riesgo, cap. 17 «Modelos de catástrofes: curvas de excedencia, PML y bonos catastróficos»

**Laboratorios**

- Programa de reaseguro: elige cuota parte, retención y capas de exceso de pérdida, y mira la distribución de la pérdida retenida
- Catástrofe: lanza un terremoto simulado sobre la cartera geolocalizada y mira qué paga cada capa y qué queda a cargo de la aseguradora

**Prácticas**

- Descarga el modelo de ejemplo PiWind del marco de código abierto Oasis LMF desde su repositorio público y, con Python y pandas, recorre sus archivos de exposición y de eventos y calcula las pérdidas por evento y por período de retorno. Qué observar: qué archivos describen la exposición y qué tablas de pérdida por evento y por período de retorno produce

**La idea clave:** El reaseguro recorta la cola de la distribución de pérdidas a cambio de parte de la ganancia esperada.

### 14. Teoría de la ruina, capital de solvencia y reporte regulatorio

La probabilidad de que la aseguradora se quede sin capital, cómo la regulación fija cuánto debe tener y cómo se reporta.

- El modelo de Cramér-Lundberg: capital inicial, primas que entran y siniestros que salen
- Probabilidad de ruina, recargo de seguridad y el coeficiente de ajuste
- Solvencia II: los tres pilares, el capital de solvencia obligatorio (SCR) al 99,5 % y el mínimo (MCR)
- Módulos de riesgo: suscripción vida y no vida, mercado, crédito y operacional, y su agregación por correlaciones
- ORSA: la autoevaluación de riesgos y solvencia
- NIIF 17 en una mirada: cómo se informan los contratos de seguro y por qué obligó a rehacer los sistemas de datos
- El reporte regulatorio automatizado: plantillas cuantitativas y su entrega en XBRL
- La matemática a fondo: Teoría del riesgo, cap. 13 «El problema de la ruina y el modelo de Cramér-Lundberg»; Teoría del riesgo, cap. 18 «Métodos de medición de riesgo: valor en riesgo y pérdida máxima»; Teoría del riesgo, cap. 20 «Agregación del capital de solvencia: módulos, correlaciones y diversificación»
- La matemática a fondo: Matemática actuarial, cap. 20 «La medición de contratos según NIIF 17 (IFRS 17): flujos de cumplimiento y margen de servicio contractual»

**Laboratorios**

- Ruina: mueve el capital inicial y el recargo de seguridad y mira mil trayectorias del capital y cuántas terminan en ruina
- SCR: ajusta los riesgos de la aseguradora y la correlación entre módulos y mira el capital requerido y el índice de solvencia

**La idea clave:** El capital de solvencia es el que alcanza para el peor año de cada doscientos.

## Parte 5 · La tecnología del seguro

Del modelo al sistema: la tarifa que cotiza en línea, la plataforma que proyecta las reservas, los sensores que miden el riesgo y los modelos que deciden en producción.

### 15. Del modelo a la tarifa publicada: el lado actuarial del motor de tarificación

Cómo los coeficientes de un modelo se convierten en las tablas que aplica el motor de tarifas, y cómo el actuario comprueba que el motor cobra lo que el modelo dice.

- El motor de tarifas en un párrafo: tablas, reglas, versiones y vigencias (a fondo en Tarificación y suscripción, cap. 4 «El motor de tarifas» y cap. 5 «Versiones, vigencias y cambios de tarifa»)
- Del GLM a la tabla: agrupar, redondear y suavizar relatividades sin traicionar al modelo
- Publicar el modelo entero: cuándo conviene servir el modelo en vez de la tabla (el despliegue a fondo está en IA en producción)
- ¿El motor cobra lo que dice el modelo?: casos de control y conciliación póliza a póliza
- El estudio de impacto visto por el actuario: prima del modelo, prima vigente y la nota técnica ante el supervisor
- Ejemplos del mercado: Akur8, Earnix y WTW Radar; motores construidos en casa

**Laboratorios**

- Del GLM a la tabla: agrupa y redondea las relatividades del modelo y mira cuánto se aleja la prima publicada de la que predice el modelo, cliente por cliente
- Conciliación: compara la prima del modelo con la del motor en diez mil pólizas y encuentra los casos que no cuadran y la tabla que los causa

**Prácticas**

- Escribe en Python con FastAPI un cotizador que aplique las relatividades del GLM que ajustaste y responda en JSON; mide con un script cuántas cotizaciones por segundo atiende. Qué observar: dónde se va el tiempo y qué pasa si la tabla cambia mientras corre

**La idea clave:** Una tarifa no existe hasta que un sistema la aplica igual a todos, con su versión y su vigencia, y deja rastro de cada precio.

### 16. Plataformas de cálculo actuarial: proyectar millones de flujos

Cómo se calculan las reservas y el capital de una cartera de vida proyectando cada póliza mes a mes, en qué plataformas y con qué controles.

- El modelo de proyección: flujos de primas, beneficios y gastos mes a mes, póliza a póliza
- Puntos modelo (*model points*): comprimir la cartera sin perder el resultado
- Escenarios económicos estocásticos y el problema de las simulaciones anidadas
- Cálculo en paralelo, en malla y en la nube: cuánto tarda un cierre (la computación paralela está en Computación paralela)
- Ejemplos del mercado: FIS Prophet, Moody's AXIS y WTW RiskAgility; lifelib de código abierto en Python
- Controles del modelo: versiones, cambios de supuestos, la explicación del movimiento entre cierres y la conciliación con contabilidad
- La matemática a fondo: Matemática actuarial, cap. 10 «Reservas matemáticas»; Simulación, cap. 6 «Simulación de procesos estocásticos»; Análisis multivariante, cap. 9 «Análisis de conglomerados»
- La matemática a fondo: Matemática actuarial, cap. 21 «Generadores de escenarios económicos y *model points* para la proyección actuarial»

**Laboratorios**

- Proyección póliza a póliza: elige una póliza dotal, mira sus flujos esperados mes a mes y la reserva que resulta; cambia la tasa de caducidad y mira el efecto
- Puntos modelo: agrupa una cartera de diez mil pólizas en 10, 100 o 1000 puntos modelo y mira el error en la reserva y el tiempo de cálculo

**Prácticas**

- Instala lifelib (gratuito) en Python y corre uno de sus modelos de ejemplo de seguros de vida. Qué observar: cuántas pólizas proyecta, cuánto tarda y qué fórmula cambiarías para alterar la caducidad

**La idea clave:** Una reserva de vida es la suma de millones de flujos proyectados: el arte está en calcularlos rápido, comprimirlos sin perder el resultado y explicar cada cambio entre un cierre y otro.

### 17. Telemática, IoT y seguros paramétricos

Cuando el riesgo se mide en vivo: el conductor medido por kilómetro y por frenada, la casa con sensores y el seguro que paga solo cuando un dato público cruza un umbral.

- Seguros por uso: pagar por kilómetro y pagar según cómo manejas
- De dónde salen los datos: el dispositivo OBD-II, la caja negra y el teléfono con su acelerómetro y su GPS
- De la señal al puntaje: viajes, frenadas bruscas, velocidad, horario y uso del teléfono
- La tubería de datos: millones de puntos por día, procesamiento por flujo y almacenamiento (a fondo en Ingeniería de datos)
- Hogar y salud conectados: sensores de agua, humo y relojes inteligentes, y sus límites
- Seguros paramétricos: el índice de lluvia o de sismo que dispara el pago automático, y el riesgo de base
- Privacidad y consentimiento de los datos del asegurado (a fondo en Protección de datos)
- La matemática a fondo: Teoría del riesgo, cap. 17 «Modelos de catástrofes: curvas de excedencia, PML y bonos catastróficos»
- A fondo: Aprendizaje automático, cap. 15 «Datos de sensores y telemática»

**Laboratorios**

- Del acelerómetro a la frenada: mueve el umbral de detección sobre una señal de viaje simulada y mira cuántas frenadas bruscas cuenta y cómo cambia el puntaje del conductor
- Seguro paramétrico: fija el umbral de lluvia y el pago, lanza años simulados y mira cuándo paga sin pérdida real y cuándo hay pérdida sin pago

**Prácticas**

- Graba un viaje con la app gratuita *phyphox* en tu teléfono (acelerómetro y GPS), expórtalo y detecta en Python las frenadas bruscas con un umbral. Qué observar: cuántos falsos positivos produce un bache o dejar el teléfono en el asiento

**La idea clave:** Con sensores, el seguro pasa de tarificar por parecido a tarificar por conducta medida; la calidad de la señal y el consentimiento deciden cuánto vale ese dato.

### 18. Modelos en producción: fraude, renovación, suscripción automática y ética

Dónde el aprendizaje automático decide en el día a día del seguro, cómo se despliega y se vigila, y dónde la regulación y la equidad ponen límites.

- Detección de fraude en siniestros: reglas, modelos, redes de relaciones y la decisión en el sistema de siniestros
- Modelos para la suscripción y lectura de documentos con IA: el modelo por dentro (las reglas y la mesa de suscripción están en Tarificación y suscripción)
- Renovación y abandono: el modelo de abandono y la optimización de precios, y sus límites (precio y demanda del lado del negocio, en Tarificación y suscripción)
- Del cuaderno a producción: registro del modelo, despliegue y la vigilancia de la deriva (a fondo en MLOps)
- Discriminación y variables prohibidas: sexo, origen y variables que las delatan
- Explicabilidad para el regulador y para el cliente; el gobierno de modelos
- Las *insurtech*: qué cambiaron y qué no; ejemplos del mercado como Lemonade y Root
- La aseguradora del curso de punta a punta: de la tabla de mortalidad y la póliza al modelo en producción y el índice de solvencia
- La matemática a fondo: Matemática del riesgo financiero, cap. 10 «*Scoring* de crédito: regresión logística, discriminación, calibración y estabilidad»; Modelos lineales, cap. 11 «Regresión logística y modelos lineales generalizados»; Matemática del riesgo financiero, cap. 21 «Elasticidad de la demanda y optimización de precios con restricciones en banca y seguros»
- A fondo: Aprendizaje automático, cap. 7 «Árboles y ensambles: bosques y boosting»; Aprendizaje automático, cap. 11 «Interpretabilidad: explicar un modelo y una predicción»; IA en producción (MLOps), cap. 7 «Monitoreo: deriva de datos y de concepto»
- A fondo: Aprendizaje automático, cap. 13 «Grafos y redes para detectar fraude»

**Laboratorios**

- Fraude: mueve el umbral del modelo y mira siniestros investigados, fraude detectado y clientes honestos molestados
- Deriva: deja correr el modelo de fraude doce meses mientras cambia la mezcla de siniestros y mira cuándo dispara la alerta de deriva
- Equidad en la tarifa: quita una variable prohibida y mira cuánto de su efecto sigue entrando por variables correlacionadas

**Prácticas**

- Registra en MLflow (gratuito, en local) dos versiones del modelo de frecuencia que ajustaste, con sus métricas, y sírvelo como API. Qué observar: qué queda registrado de cada versión y cómo volverías a la anterior

**La idea clave:** Un modelo más preciso no siempre es una tarifa admisible ni una decisión justa: en producción se vigila, se explica y se gobierna como cualquier otro sistema del seguro.
