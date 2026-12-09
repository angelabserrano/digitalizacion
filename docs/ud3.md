# UD3. La nube

[:material-arrow-left: Volver al índice de todas las unidades](index.md)

!!! abstract "Resultado de aprendizaje"
    **RA3.** Identifica sistemas basados en *cloud*/nube y su influencia en el desarrollo de los sistemas digitales.

## 1. Qué es la computación en la nube

La **computación en la nube (*cloud computing*)** es un modelo que permite acceder bajo demanda, a través de internet, a recursos informáticos compartidos (servidores, almacenamiento, bases de datos, redes, software) sin necesidad de que el usuario los posea ni los administre físicamente.

El **NIST** (Instituto Nacional de Estándares y Tecnología de EE. UU.) define cinco características esenciales que debe cumplir un servicio para considerarse "en la nube":

1. **Autoservicio bajo demanda**: el usuario puede contratar recursos (por ejemplo, un servidor) de forma automática, sin intervención humana del proveedor.
2. **Acceso amplio a la red**: los servicios son accesibles desde cualquier dispositivo con conexión a internet.
3. **Recursos compartidos (*pooling*)**: el proveedor sirve a múltiples clientes desde una misma infraestructura física, asignando recursos de forma dinámica según la demanda (multiarrendamiento o *multi-tenant*).
4. **Elasticidad rápida**: los recursos pueden aumentar o reducirse de forma ágil según las necesidades, dando la sensación de capacidad ilimitada.
5. **Servicio medido**: el uso de los recursos se monitoriza y se factura según el consumo real (pago por uso).

!!! tip "La nube no es "el ordenador de otro" sin más"
    Es cierto que, en último término, la nube consiste en centros de datos con servidores físicos gestionados por un proveedor. Pero lo que la caracteriza no es solo "que esté en otro sitio", sino el modelo de **autoservicio, elasticidad y pago por uso** que la distingue de simplemente alquilar un servidor físico dedicado.

!!! question "💡 Comprueba que lo has entendido"
    Una empresa alquila un servidor físico dedicado a un proveedor: tiene que pedirlo por teléfono, tarda dos días en estar listo y paga una cuota fija mensual lo use o no.

    **¿Cumple las cinco características de computación en la nube del NIST? Justifícalo.**

??? note "Ver respuesta"
    No. Fallan el **autoservicio bajo demanda** (hay que pedirlo por teléfono y esperar), la **elasticidad rápida** (no escala de forma ágil) y el **servicio medido / pago por uso** (cuota fija). Es alquilar hardware, no computación en la nube.

## 2. Funciones y posibilidades de la nube

Más allá de *dónde* están los recursos, conviene saber **para qué** se usa la nube.

### 2.1. Funciones principales

- **Almacenamiento e intercambio de información**: guardar archivos y datos y compartirlos entre personas, sedes o aplicaciones (Drive, OneDrive, repositorios de datos).
- **Procesamiento de datos**: ejecutar cálculos intensivos bajo demanda —análisis de *big data*, entrenamiento de modelos de IA, procesado de vídeo— sin comprar servidores.
- **Ejecución de aplicaciones**: alojar y servir aplicaciones web, APIs y servicios a los que se accede desde cualquier dispositivo.
- **Bases de datos gestionadas**: almacenar y consultar datos estructurados sin administrar el motor de base de datos.
- **Copia de seguridad y recuperación ante desastres**: mantener copias externas y poder restaurar el servicio si falla la infraestructura local (véase apartado 8).
- **Plataforma de desarrollo y despliegue**: entornos donde programar, probar y publicar software (integración y entrega continuas).
- **Servicios avanzados "as a service"**: IA, analítica, IoT o mensajería listos para integrar en las aplicaciones.

En los **sistemas conectados (IoT)**, la nube es habitualmente el lugar donde se reciben, almacenan y analizan los datos de los sensores, y desde donde se envían órdenes a los actuadores (véase UD2).

### 2.2. El trabajo en la nube

La nube ha cambiado la forma de trabajar en las organizaciones:

- **Colaboración en tiempo real**: varias personas editan a la vez un mismo documento, hoja de cálculo o presentación, con historial de versiones.
- **Acceso multidispositivo y multisede**: se trabaja con la misma información desde el ordenador de la oficina, el portátil de casa o el móvil.
- **Teletrabajo y equipos distribuidos**: la nube proporciona el escritorio, las aplicaciones y los datos allí donde haya conexión.
- **Escritorio como servicio (DaaS) y aplicaciones virtualizadas**: el puesto de trabajo se ejecuta en la nube y el dispositivo local actúa solo como terminal.
- **Entornos de desarrollo y pruebas** que se crean y se destruyen en minutos, sin montar servidores físicos.

!!! question "💡 Comprueba que lo has entendido"
    Una asesoría con tres oficinas quiere que su personal edite los mismos expedientes a la vez, acceda a ellos desde casa y no dependa de un servidor físico en una de las sedes.

    **Cita dos funciones o posibilidades de la nube que respondan a esta necesidad.**

??? note "Ver respuesta"
    Por ejemplo: **colaboración en tiempo real** sobre los mismos documentos con control de versiones; **acceso multidispositivo y multisede** a la información; **almacenamiento e intercambio de información** centralizado en la nube en lugar de en un servidor local; y, si procede, **escritorio como servicio (DaaS)** para trabajar desde casa.

## 3. Modelos de servicio: IaaS, PaaS y SaaS

Según qué capa de la infraestructura gestiona el proveedor y cuál gestiona el cliente, se distinguen tres modelos principales:

| Modelo | Qué proporciona el proveedor | Qué gestiona el cliente | Ejemplo |
|---|---|---|---|
| **IaaS** (*Infrastructure as a Service*) | Servidores virtuales, almacenamiento, redes | Sistema operativo, middleware, aplicaciones y datos | Una máquina virtual en Amazon EC2 o Azure Virtual Machines |
| **PaaS** (*Platform as a Service*) | Infraestructura + sistema operativo + entorno de ejecución (bases de datos, lenguajes de programación) | Solo la aplicación y los datos que despliega sobre esa plataforma | Google App Engine, Azure App Service |
| **SaaS** (*Software as a Service*) | Aplicación completa, lista para usar | Solo su configuración y sus datos | Gmail, Microsoft 365, Google Workspace |

Una forma habitual de visualizar la diferencia es pensar en el nivel de "capas" que gestiona cada uno: en un centro de datos propio (*on-premise*), la organización gestiona absolutamente todo (desde el edificio y la electricidad hasta la aplicación); a medida que se avanza de IaaS a PaaS y a SaaS, el proveedor va asumiendo más capas y el cliente se puede centrar cada vez más en su negocio y menos en la infraestructura técnica.

<figure markdown="span">
  ![Matriz de capas gestionadas por el cliente y por el proveedor en on-premise, IaaS, PaaS y SaaS](assets/img/ud3-iaas-paas-saas.svg){ width="720" }
  <figcaption>Al pasar de on-premise a IaaS, PaaS y SaaS, el proveedor asume cada vez más capas (naranja sólido) y el cliente gestiona menos (naranja claro).</figcaption>
</figure>

!!! reto "Reto: clasifica estos servicios"
    Clasifica cada uno de estos servicios como IaaS, PaaS o SaaS, y justifica tu respuesta: Dropbox, una máquina virtual alquilada en la que instalas tu propio sistema operativo, un servicio que te permite subir el código de tu aplicación web sin preocuparte del servidor donde se ejecuta, Netflix.

!!! question "💡 Comprueba que lo has entendido"
    Un equipo de desarrollo quiere publicar una aplicación web y no quiere ocuparse de instalar ni actualizar el sistema operativo ni el motor de base de datos, pero sí necesita desplegar su propio código.

    **¿Qué modelo de servicio le conviene: IaaS, PaaS o SaaS?**

??? note "Ver respuesta"
    **PaaS**: el proveedor aporta la infraestructura, el sistema operativo y el entorno de ejecución (bases de datos, lenguajes); el cliente solo gestiona su aplicación y sus datos. Con IaaS tendría que administrar el sistema operativo; con SaaS no podría desplegar código propio.

### 3.1. Perfiles profesionales en cada nivel

La expansión de la nube ha creado una fuerte demanda de profesionales especializados. Cada nivel de servicio se asocia a un perfil distinto, según la parte de la infraestructura con la que trabaja:

| Nivel | Perfil profesional | Tareas típicas | Ciclo más relacionado |
|---|---|---|---|
| **IaaS** | Administración de sistemas y redes en la nube | Desplegar y configurar máquinas virtuales, redes virtuales y almacenamiento; supervisar el rendimiento, la seguridad, las copias y el coste | ASIR |
| **PaaS** | Desarrollo de aplicaciones | Programar, desplegar y escalar aplicaciones web y móviles sobre la plataforma; usar bases de datos gestionadas; automatizar la integración y entrega continuas | DAW, DAM |
| **SaaS** | Usuario profesional, administración y soporte de la aplicación | Usar aplicaciones empresariales (correo, ofimática, CRM, ERP); dar de alta usuarios y permisos; configurar la herramienta y formar al personal | Cualquier perfil; en informática, soporte y administración |

A estos se suman perfiles **transversales** muy demandados: **arquitectura *cloud*** (diseñar qué servicios usar y cómo se conectan), **DevOps** (automatizar el despliegue y la operación), **seguridad en la nube** y **FinOps** (controlar y optimizar el gasto en la nube).

!!! tip "Certificaciones profesionales"
    Los grandes proveedores ofrecen itinerarios de certificación que aparecen con frecuencia como requisito en las ofertas de empleo. Empiezan por un nivel de entrada (por ejemplo, *AWS Certified Cloud Practitioner*, *Microsoft Azure Fundamentals AZ-900* o *Google Cloud Digital Leader*) y continúan con niveles de asociado y profesional, especializados en administración, desarrollo, arquitectura o seguridad. También existen certificaciones independientes de proveedor, como *CompTIA Cloud+*, y certificaciones de redes, como la *CCNA* de Cisco, muy valoradas para perfiles de infraestructura.

!!! question "💡 Comprueba que lo has entendido"
    Una empresa publica una oferta para alguien que configure las redes virtuales, las máquinas virtuales y las copias de seguridad de su infraestructura en Azure.

    **¿A qué nivel de servicio corresponde ese puesto y qué ciclo formativo encaja mejor con él?**

??? note "Ver respuesta"
    Al nivel **IaaS**: se trabaja con la infraestructura (máquinas, redes, almacenamiento) sobre la que luego se instalan sistemas y aplicaciones. Es un perfil de **administración de sistemas y redes en la nube**, el más cercano a **ASIR**.

## 4. Modelos de despliegue

Además del modelo de servicio, hay que distinguir **quién tiene acceso** a la infraestructura en la nube:

- **Nube pública**: infraestructura compartida por múltiples clientes, gestionada por un proveedor externo (AWS, Azure, Google Cloud). Es la opción más económica y flexible, pero implica menos control directo sobre la infraestructura física.
- **Nube privada**: infraestructura de uso exclusivo de una única organización, ya sea alojada en sus propias instalaciones o gestionada por un tercero en exclusiva. Ofrece más control y personalización, a cambio de mayor coste e implicación técnica.
- **Nube híbrida**: combina nube pública y privada, permitiendo mover cargas de trabajo entre ambas según necesidades de coste, rendimiento o normativa (por ejemplo, mantener los datos más sensibles en la nube privada y usar la nube pública para picos de demanda).
- **Nube comunitaria**: infraestructura compartida por varias organizaciones con necesidades o requisitos comunes (por ejemplo, varios organismos públicos de una misma administración).

### 4.1. Comparativa de los modelos de despliegue

| | **Nube pública** | **Nube privada** | **Nube híbrida** |
|---|---|---|---|
| Infraestructura | Compartida entre muchos clientes (multiinquilino), propiedad del proveedor | Exclusiva de una organización, en sus instalaciones o en las de un tercero | Pública y privada conectadas entre sí |
| Coste | Sin inversión inicial; pago por uso. Puede dispararse con un uso intensivo y constante | Inversión o cuota elevada; rentable con una carga alta y estable | Intermedio: lo estable en la privada, los picos en la pública |
| Escalabilidad | Muy alta y casi inmediata | Limitada a la capacidad instalada | Alta: los picos se desbordan hacia la pública (*cloud bursting*) |
| Control y personalización | Bajo: se configuran servicios, no el hardware | Máximo | Alto para las cargas críticas |
| Seguridad y cumplimiento | Infraestructura muy protegida, pero el cliente debe configurar bien sus servicios y vigilar dónde se guardan los datos | Facilita cumplir normativas estrictas al controlarlo todo | Los datos sensibles se quedan en la parte privada |
| Gestión | La hace el proveedor; el cliente se centra en sus servicios | Requiere personal técnico propio o contratado | La más compleja: integrar, conectar y proteger dos entornos |
| Adecuada para | *Startups* y pymes, webs y aplicaciones con demanda variable, entornos de desarrollo y pruebas | Sectores regulados (banca, sanidad, administración), datos muy sensibles, grandes organizaciones con carga estable | Organizaciones con datos sensibles y demanda variable; migraciones progresivas a la nube |

!!! tip "La nube pública no es insegura por definición"
    Los grandes proveedores invierten en seguridad mucho más de lo que puede invertir la mayoría de las empresas, y muchas administraciones y bancos usan nube pública. La mayor parte de los incidentes no se deben a fallos del proveedor, sino a **errores de configuración del cliente** (véase el modelo de responsabilidad compartida, apartado 9). Lo que sí exige la nube pública es elegir bien el proveedor, la región donde se guardan los datos y las condiciones del contrato.

### 4.2. El acuerdo de nivel de servicio (SLA)

Al contratar un servicio en la nube, el **acuerdo de nivel de servicio (SLA, *Service Level Agreement*)** fija por escrito qué se compromete a cumplir el proveedor:

- **Disponibilidad**: porcentaje de tiempo en que el servicio estará operativo. Las diferencias que parecen pequeñas son grandes: un 99,9 % mensual admite unos **43 minutos** de caída al mes; un 99,99 %, solo unos **4 minutos**.
- **Soporte**: canales de atención y tiempos máximos de respuesta según la gravedad de la incidencia.
- **Compensaciones**: qué recibe el cliente (normalmente, créditos o descuentos en la factura) si el proveedor incumple lo pactado.
- Otros compromisos: rendimiento, ubicación de los datos, copias de seguridad, plazo para recuperar los datos al terminar el contrato.

### 4.3. Uno o varios proveedores: multinube

Una decisión importante es si contratar con **un único proveedor** o con **varios**. Se habla de **multinube (*multicloud*)** cuando una organización usa a la vez servicios de varios proveedores de nube pública (por ejemplo, el correo y la ofimática en uno, los servidores en otro y los servicios de IA en un tercero).

- **Ventajas**: reduce la dependencia de un solo proveedor (*vendor lock-in*, apartado 6), permite elegir el mejor servicio o precio para cada necesidad y da resiliencia si un proveedor sufre una caída.
- **Inconvenientes**: más complejidad en la gestión, la seguridad, la facturación y la integración, y necesidad de personal que conozca varias plataformas.

No hay que confundirla con la nube híbrida: la **híbrida** combina nube **pública y privada**; la **multinube** combina **varias nubes públicas**. Ambas pueden darse a la vez.

!!! question "💡 Comprueba que lo has entendido"
    Un hospital quiere guardar las historias clínicas en infraestructura de uso exclusivo y bajo su control, pero usar servidores de un gran proveedor para absorber los picos de la web de cita previa.

    **¿Qué modelo de despliegue describe esta situación?**

??? note "Ver respuesta"
    **Nube híbrida**: combina una **nube privada** (datos sensibles bajo control exclusivo) con una **nube pública** (picos de demanda de la web), moviendo cargas entre ambas según coste, rendimiento o normativa.

!!! question "💡 Comprueba que lo has entendido"
    Una tienda en línea recibe un correo de su proveedor: «Este mes el servicio estuvo caído 2 horas; su SLA garantiza un 99,9 % de disponibilidad mensual».

    **¿Se ha cumplido el SLA? ¿Qué puede reclamar la tienda?**

??? note "Ver respuesta"
    **No**: un 99,9 % mensual admite unos 43 minutos de caída, y ha habido 120. La tienda puede reclamar la **compensación** que fije el SLA, normalmente créditos o un descuento en la factura.

## 5. Principales proveedores y soberanía digital

Los tres grandes proveedores globales de nube pública son **Amazon Web Services (AWS)**, **Microsoft Azure** y **Google Cloud Platform (GCP)**, que concentran la mayor parte del mercado mundial. Junto a ellos existen proveedores especializados o regionales, incluidos proveedores europeos (como OVHcloud o Ionos) que se promocionan destacando el cumplimiento estricto de la normativa europea de protección de datos.

Esto conecta con el concepto de **soberanía digital**: la capacidad de un país, una administración o una empresa de mantener el control sobre sus datos e infraestructuras digitales, sin depender en exceso de proveedores extranjeros sujetos a legislaciones distintas (por ejemplo, normativa de un tercer país que pudiera obligar a ese proveedor a facilitar acceso a los datos alojados, incluso si el cliente está en la Unión Europea). Es un factor cada vez más relevante en las decisiones de contratación de servicios en la nube por parte de administraciones públicas y empresas que manejan datos sensibles.

!!! question "💡 Comprueba que lo has entendido"
    Una administración pública europea descarta a un proveedor porque su matriz está sujeta a leyes de un tercer país que podrían obligarle a entregar datos alojados aunque el cliente esté en la UE.

    **¿Qué concepto está pesando en esa decisión?**

??? note "Ver respuesta"
    La **soberanía digital**: mantener el control sobre los datos y las infraestructuras propias sin quedar sujeto a legislaciones extranjeras. La **localización de los datos** y el cumplimiento del RGPD son factores relacionados.

## 6. Ventajas e inconvenientes de migrar a la nube

**Ventajas:**

- Reducción de la inversión inicial en infraestructura propia (se pasa de un gasto de capital, *CAPEX*, a un gasto operativo recurrente, *OPEX*).
- Escalabilidad casi inmediata ante picos de demanda.
- Acceso desde cualquier lugar y dispositivo.
- El proveedor se encarga del mantenimiento físico, las actualizaciones de seguridad de la infraestructura y, en muchos casos, de la disponibilidad garantizada mediante acuerdos de nivel de servicio (SLA).
- Facilita la colaboración y el trabajo distribuido.

**Inconvenientes:**

- **Dependencia del proveedor (*vendor lock-in*)**: cambiar de proveedor puede resultar técnica y económicamente costoso.
- Dependencia de la conectividad a internet: sin conexión, el acceso al servicio puede verse comprometido.
- Preocupaciones de seguridad y privacidad, especialmente con datos sensibles (se desarrolla en el apartado 9).
- Coste a largo plazo: el pago por uso puede acabar siendo más caro que una infraestructura propia bien dimensionada, si el uso es intensivo y constante en el tiempo.
- Cuestiones de soberanía digital, ya comentadas.

!!! question "💡 Comprueba que lo has entendido"
    Una empresa con una carga de trabajo intensiva y constante durante todo el año se plantea si migrarlo todo a la nube pública le saldrá más barato que su centro de datos actual, que está bien dimensionado.

    **¿Es necesariamente más barata la nube en este caso? ¿Qué otro riesgo debería valorar?**

??? note "Ver respuesta"
    No necesariamente: con uso **intensivo y constante**, el pago por uso puede acabar costando más que una infraestructura propia bien dimensionada. Además debería valorar el **vendor lock-in**: cambiar de proveedor más adelante puede ser técnica y económicamente costoso.

## 7. Del *cloud* al *edge*: edge computing, fog y mist

Enviar **todos** los datos a la nube no siempre es la mejor opción: si hay millones de sensores generando datos cada segundo, o si una máquina necesita reaccionar en milisegundos, esperar la ida y vuelta hasta un centro de datos lejano introduce **latencia**, consume **ancho de banda** y crea **dependencia de la conexión**. La respuesta es **acercar el procesamiento al lugar donde se generan los datos**.

### 7.1. Edge computing (computación en el borde)

El **edge computing** consiste en procesar los datos **en el propio dispositivo o muy cerca de él** (una pasarela, un pequeño servidor local, el propio sensor "inteligente"), en lugar de enviarlos todos a la nube. A la nube solo se envían los **resultados** o los datos que de verdad conviene conservar o analizar de forma global.

No sustituye a la nube, la **complementa**: el *edge* se encarga de la respuesta inmediata y del filtrado local; la nube, del almacenamiento histórico, el análisis a gran escala, el entrenamiento de modelos de IA y la gestión centralizada.

| | **Cloud computing** | **Edge computing** |
|---|---|---|
| Dónde se procesa | Centro de datos remoto | En el dispositivo o cerca de él |
| Latencia | Mayor (ida y vuelta por internet) | Muy baja (local) |
| Ancho de banda | Alto (se envía todo) | Bajo (se envía lo esencial) |
| Dependencia de la conexión | Alta | Baja: sigue funcionando sin conexión |
| Cómputo y almacenamiento | Prácticamente ilimitados | Limitados por el hardware local |
| Gestión y actualización | Centralizada y sencilla | Más compleja (muchos nodos distribuidos) |
| Coste | Pago por uso; sube con mucho tráfico | Inversión en hardware local |

**Ventajas del edge**: respuesta en tiempo real, menos tráfico de red, funcionamiento aunque falle la conexión y posibilidad de que los datos sensibles no salgan de las instalaciones (privacidad).

**Desventajas del edge**: menor capacidad de proceso y almacenamiento, mantenimiento y actualización más difíciles (muchos equipos repartidos) y necesidad de proteger físicamente los nodos.

**Situaciones reales donde se aplica el *edge*:**

| Sector | Ejemplo | Por qué en el borde |
|---|---|---|
| Automoción | Asistentes a la conducción: aviso de salida de carril, frenada automática de emergencia; vehículo autónomo | Hay que decidir en milisegundos y no se puede depender de la cobertura |
| Industria | Una cámara de visión artificial descarta piezas defectuosas en la línea; un autómata corrige la posición de un brazo robótico | Tiempo real; enviar vídeo continuo a la nube saturaría la red |
| Sanidad | Dispositivos médicos que monitorizan en casa a pacientes crónicos, analizan sus constantes y avisan solo ante anomalías | Respuesta inmediata y menos datos de salud saliendo del dispositivo |
| Comercio | Cámaras y sensores en tienda que miden la afluencia, detectan estanterías vacías o permiten cobrar sin cajero | Gran volumen de vídeo procesado en la tienda; a la nube solo suben recuentos y alertas |
| Energía | Contadores inteligentes y equipos de las subestaciones que equilibran la red y aíslan averías | Reacción local inmediata y gestión más eficiente y sostenible de la red |
| Seguridad | Una cámara reconoce una matrícula en local y solo sube el texto | Ahorro de ancho de banda y más privacidad |

El **5G** (véase UD2) refuerza este modelo: su baja latencia permite que los operadores ofrezcan capacidad de cómputo en su propia red, muy cerca de las antenas (*multi-access edge computing*, MEC), sin que el dato tenga que viajar hasta un centro de datos lejano.

### 7.2. Fog computing y mist computing

Entre el *edge* y la nube pueden existir **capas intermedias** que reparten el procesamiento según su urgencia y su alcance:

- **Fog computing (computación en la niebla)**: capa intermedia formada por nodos con cierta capacidad (pasarelas IoT, routers, pequeños servidores) situados en la **red local o de área**, entre los dispositivos y la nube. Agregan y preprocesan los datos de muchos dispositivos antes de decidir qué se resuelve localmente y qué sube a la nube. Zona de aplicación: una fábrica, un edificio, una subestación eléctrica, una *smart city* por barrios.
- **Mist computing (computación en la bruma)**: lleva el procesamiento **al extremo mismo de la red**, a los microcontroladores y sensores más simples. Realiza tareas mínimas (filtrar una lectura, disparar una alarma local) con muy poco consumo. Zona de aplicación: el propio nodo sensor, redes de sensores alimentadas por batería.

!!! tip "Origen del término *fog*"
    *Fog* significa «niebla» en inglés: una nube pegada al suelo, es decir, cerca de donde se generan los datos. El término lo popularizó **Cisco** en 2012, que lo definió como una extensión de la nube hacia el borde de la red: cualquier dispositivo con capacidad de cómputo, almacenamiento y conexión a la red puede actuar como nodo *fog*.

**Casos de aplicación del *fog computing*:**

- ***Smart city* y tráfico**: un nodo en cada distrito reúne los datos de semáforos, cámaras y sensores de los cruces, ajusta los ciclos de los semáforos al momento y avisa a emergencias si detecta un accidente. A la nube solo suben estadísticas para la planificación.
- **E-salud en un hospital**: un servidor de planta reúne las constantes que envían los monitores y *wearables* de todos los pacientes, detecta valores fuera de rango y avisa al personal sanitario sin esperar a la nube.
- **Videovigilancia**: en un centro comercial, un servidor local analiza las imágenes de decenas de cámaras y solo envía alertas o los fragmentos relevantes, no horas de vídeo.

**Casos de aplicación del *mist computing*:**

- **Termostato doméstico**: su microcontrolador aplica reglas programadas (encender la calefacción a las 20:00 los días laborables si la temperatura baja de 19 °C) sin consultar a ningún servidor.
- **Detectores de fugas de agua, gas o humo**: disparan la alarma local en cuanto detectan el problema y solo después notifican a la aplicación.
- **Sensores agrícolas con batería**: miden la humedad del suelo y solo transmiten cuando el valor cambia de forma significativa, para que la batería dure años.

Visto en conjunto se forma un **continuo**: *mist* (sensor) → *edge* (dispositivo o pasarela) → *fog* (red local) → *cloud* (centro de datos). Cada capa asume la parte del trabajo para la que es más eficiente: cuanto más cerca del dato, menor latencia y menor consumo de red; cuanto más cerca de la nube, más capacidad y más visión global.

Las capas no son excluyentes y suelen convivir en un mismo sistema. En una *smart city*, por ejemplo, el sensor de una plaza de aparcamiento que solo avisa al cambiar de libre a ocupada es *mist*; la cámara de un cruce que cuenta vehículos es *edge*; el nodo que coordina los semáforos de un distrito es *fog*, y la plataforma municipal que analiza la movilidad de toda la ciudad durante años está en la *cloud*.

!!! question "💡 Comprueba que lo has entendido"
    Clasifica cada caso como *edge*, *fog*, *mist* o *cloud*:

    1. Un sensor de vibración que, con su microcontrolador, solo envía un aviso si supera un umbral.
    2. Un servidor en la propia fábrica que reúne los datos de todas las máquinas de una nave y decide qué sube al centro de datos.
    3. El entrenamiento de un modelo de IA con el histórico de dos años de toda la empresa.
    4. Un autómata de la línea que corrige la posición de un brazo en milisegundos.

??? note "Ver respuesta"
    1. **Mist** — procesamiento mínimo en el propio sensor.
    2. **Fog** — nodo intermedio en la red local que agrega y filtra.
    3. **Cloud** — gran capacidad de cómputo y visión global, sin urgencia de milisegundos.
    4. **Edge** — procesamiento junto a la máquina para responder en tiempo real.

## 8. Almacenamiento y copias de seguridad en la nube

El almacenamiento en la nube es uno de los servicios más extendidos, tanto a nivel personal (Google Drive, Dropbox, OneDrive) como profesional. Conviene distinguir:

- **Sincronización**: los archivos se mantienen actualizados y accesibles desde varios dispositivos en tiempo real.
- **Copia de seguridad (*backup*)**: copia adicional de los datos, pensada para poder recuperarlos si se pierden, se corrompen o son cifrados por un ataque de tipo *ransomware*. No es lo mismo sincronizar que respaldar: si un archivo sincronizado se borra o se cifra por error, ese cambio también se propaga a la nube, por lo que hace falta una estrategia de copias de seguridad con **versiones históricas**, no solo sincronización.

!!! tip "La regla 3-2-1"
    Una buena práctica de copias de seguridad consiste en mantener al menos **3 copias** de los datos, en **2 soportes distintos**, con **1 copia fuera de las instalaciones** (por ejemplo, en la nube). Aplicada a la nube: no basta con tener los datos solo en la nube ni solo en local; conviene combinar ambos.

!!! question "💡 Comprueba que lo has entendido"
    Un usuario tiene todas sus fotos en una carpeta sincronizada con la nube. Un *ransomware* cifra la carpeta local y, al instante, esos archivos cifrados se suben también a la nube.

    **¿Por qué la sincronización no le ha servido de copia de seguridad? ¿Qué le habría protegido?**

??? note "Ver respuesta"
    La sincronización **propaga cualquier cambio**, incluido el cifrado malicioso: la copia de la nube queda igual de inservible. Le habría protegido una **copia de seguridad con versiones históricas** (poder restaurar una versión anterior al ataque) y aplicar la **regla 3-2-1**.

## 9. Seguridad, privacidad y cumplimiento normativo en la nube

Un concepto clave para entender la seguridad en la nube es el **modelo de responsabilidad compartida**: el proveedor de la nube es responsable de la seguridad *de* la nube (la infraestructura física, la red, la virtualización), mientras que el cliente es responsable de la seguridad *en* la nube (la configuración de sus servicios, la gestión de accesos, el cifrado de sus propios datos, las copias de seguridad de su información). Un fallo de seguridad muy habitual no es un fallo del proveedor, sino una mala configuración por parte del cliente (por ejemplo, dejar un almacenamiento en la nube accesible públicamente por error).

Aspectos normativos relevantes en el contexto europeo y español:

- **RGPD** (Reglamento General de Protección de Datos) y **LOPDGDD** (Ley Orgánica de Protección de Datos Personales y garantía de los derechos digitales): regulan el tratamiento de datos personales, también cuando se almacenan en la nube (se desarrolla con detalle en la UD5).
- **Localización de los datos**: en qué país físico se encuentran los servidores donde se almacenan los datos, relevante por motivos legales y de soberanía digital.
- **Esquema Nacional de Seguridad (ENS)**: normativa española que establece los principios y requisitos de seguridad que deben cumplir las administraciones públicas, también aplicable cuando contratan servicios en la nube.

!!! question "💡 Comprueba que lo has entendido"
    Una empresa deja por error un almacenamiento en la nube accesible públicamente y se filtran datos de clientes. El proveedor alega que su infraestructura no ha fallado en ningún momento.

    **Según el modelo de responsabilidad compartida, ¿de quién es la responsabilidad?**

??? note "Ver respuesta"
    Del **cliente**. El proveedor responde de la seguridad *de* la nube (infraestructura física, red, virtualización); la **configuración de los servicios y la gestión de accesos** son seguridad *en* la nube, responsabilidad del cliente. Una mala configuración es el fallo más habitual.

## 10. Los centros de datos

La nube no es algo etéreo: todos sus servicios se ejecutan en **centros de datos (*data centers*)**, edificios llenos de equipos informáticos que funcionan las 24 horas del día.

### 10.1. Qué es un centro de datos y dónde se ubica

Un **centro de datos** es una instalación diseñada para alojar y mantener en funcionamiento continuo una gran cantidad de equipos informáticos. Sus elementos principales son:

- **Equipos informáticos**: servidores, sistemas de almacenamiento y equipos de red, montados en armarios normalizados (*racks*) alineados en pasillos.
- **Alimentación eléctrica redundante**: varias acometidas, sistemas de alimentación ininterrumpida (SAI) y generadores, para que un corte de luz no detenga el servicio.
- **Refrigeración**: los equipos generan mucho calor y deben mantenerse a temperatura y humedad controladas.
- **Conectividad**: varias conexiones de fibra de distintos operadores, para que el fallo de una no deje el centro aislado.
- **Seguridad física**: control de accesos, vigilancia, detección y extinción de incendios.

Los grandes proveedores organizan sus centros de datos en **regiones** (zonas geográficas, como «Madrid» o «Fráncfort») y, dentro de cada región, en **zonas de disponibilidad**: centros de datos independientes, separados unos kilómetros y con alimentación y red propias, de modo que un incendio o una avería en uno no afecte a los demás. El cliente elige en qué región se guardan sus datos; los tres grandes proveedores ya tienen regiones en España.

Para decidir dónde construir un centro de datos se valoran la **energía** (precio y disponibilidad de renovables), el **clima** (cuanto más frío, menos gasto en refrigeración), la **conectividad**, el **riesgo de desastres naturales**, la **cercanía a los usuarios** (menos latencia) y la **legislación** del país (véase la soberanía digital, apartado 5). Por seguridad física, los proveedores suelen indicar la región, pero no la dirección exacta de cada edificio.

!!! question "💡 Comprueba que lo has entendido"
    Una empresa de Valencia va a contratar servidores en la nube para una aplicación con datos personales de clientes españoles. El proveedor le ofrece las regiones de Madrid, Irlanda y Virginia (EE. UU.).

    **¿Qué región le recomendarías y por qué? ¿Para qué le sirven las zonas de disponibilidad?**

??? note "Ver respuesta"
    **Madrid**: es la más cercana a sus usuarios (menor latencia) y mantiene los datos en España, lo que simplifica el cumplimiento del RGPD y responde a la soberanía digital. Irlanda también está en la UE, pero más lejos; Virginia queda fuera de la UE. Repartir los servidores entre varias **zonas de disponibilidad** de la región permite que la aplicación siga funcionando si falla uno de los centros de datos.

### 10.2. Refrigeración y ubicaciones singulares

Los servidores no se apagan nunca y el calor es su enemigo: acorta su vida útil y provoca averías. Por eso una parte importante de la energía de un centro de datos se dedica a refrigerarlo. Entre las técnicas habituales están organizar los *racks* en **pasillos fríos y calientes** para no mezclar el aire, el **enfriamiento gratuito (*free cooling*)** con aire o agua del exterior cuando el clima lo permite y la **refrigeración líquida**, que lleva el líquido refrigerante hasta los propios componentes.

Esta necesidad ha llevado a buscar ubicaciones singulares:

- **Climas fríos**: Meta construyó en 2013 un centro de datos en Luleå (Suecia), muy cerca del Círculo Polar Ártico, que se refrigera en gran parte con el aire exterior y se alimenta de energía hidroeléctrica.
- **Bajo el mar: el Project Natick de Microsoft**. Tras un primer prototipo frente a la costa de California (2015), en 2018 Microsoft sumergió frente a las islas Orcadas (Escocia) un contenedor hermético de 12 metros con **864 servidores**. Al sacarlo en 2020, la tasa de averías había sido aproximadamente **una octava parte** de la de un centro de datos equivalente en tierra, gracias a la atmósfera de nitrógeno, sin humedad y sin personas manipulando los equipos.

| Ventajas de un centro de datos submarino | Inconvenientes |
|---|---|
| Refrigeración gratuita con el agua del mar | Las averías no se pueden reparar: hay que sacar el contenedor a la superficie |
| Cerca de las costas, donde vive gran parte de la población (menos latencia) | Llevar la electricidad y la conexión de red exige cables submarinos costosos |
| Despliegue rápido de una unidad prefabricada | Posible impacto ambiental (calentamiento local del agua) y permisos complejos |
| Posibilidad de alimentarse con energías renovables marinas (eólica marina, corrientes) | Las renovables marinas son intermitentes y necesitan una fuente de respaldo |

Microsoft no llegó a comercializar los centros submarinos: en 2024 confirmó que el proyecto no continuaría, aunque aprovechó lo aprendido sobre fiabilidad y refrigeración en sus centros de datos en tierra.

### 10.3. Sostenibilidad y eficiencia

Como se avanzó en la UD1, los centros de datos que sostienen la nube consumen cantidades muy significativas de electricidad y, en muchos casos, de agua para refrigeración. Los grandes proveedores de nube compiten actualmente por mejorar su eficiencia energética, mediante indicadores como el **PUE (*Power Usage Effectiveness*)**, que mide la relación entre la energía total consumida por un centro de datos y la que realmente utilizan sus equipos informáticos (cuanto más próximo a 1, más eficiente es el centro de datos), así como mediante el uso de energías renovables y la ubicación de centros de datos en climas fríos que reducen la necesidad de refrigeración activa.

!!! question "💡 Comprueba que lo has entendido"
    El centro de datos A tiene un PUE de 1,1 y el centro de datos B, un PUE de 1,8.

    **¿Cuál es más eficiente energéticamente y qué significa ese número?**

??? note "Ver respuesta"
    El **A** (PUE 1,1). El PUE es la relación entre la energía total que consume el centro de datos y la que usan realmente sus equipos informáticos: cuanto más cerca de 1, menos energía se "pierde" en refrigeración y otros usos. Un PUE de 1,8 significa que por cada vatio útil se consumen 0,8 adicionales.

---

## Actividades

<span class="actividad-titulo">**Actividad 3.1 — IaaS, PaaS o SaaS**</span>

Elabora una tabla con al menos seis servicios en la nube que utilices o conozcas (por ejemplo, Google Drive, un hosting web, Microsoft 365, una máquina virtual...) y clasifica cada uno según el modelo de servicio (IaaS, PaaS o SaaS) al que pertenece, justificando brevemente tu clasificación.

<span class="actividad-titulo">**Actividad 3.2 — Diseña tu estrategia de copias de seguridad**</span>

Aplicando la regla 3-2-1, diseña una estrategia de copias de seguridad para los archivos de un pequeño negocio (por ejemplo, una peluquería con un ordenador para la gestión de citas y facturación). Indica qué soportes usarías y con qué frecuencia harías las copias.

<span class="actividad-titulo">**Actividad 3.3 — Modelo de responsabilidad compartida**</span>

Busca información sobre un incidente de seguridad real relacionado con almacenamiento en la nube mal configurado (por ejemplo, un bucket de almacenamiento accesible públicamente por error). Explica si la responsabilidad fue del proveedor o del cliente, según el modelo de responsabilidad compartida.

<span class="actividad-titulo">**Actividad 3.4 — ¿Mist, edge, fog o cloud?**</span>

Para cada escenario, decide en qué capa se procesarían los datos y justifícalo en una línea:

1. Un coche autónomo que decide frenar ante un obstáculo.
2. El análisis del histórico de ventas de dos años de toda la empresa.
3. Un sensor de temperatura con batería que solo envía un aviso si supera un umbral.
4. Un servidor en una nave industrial que reúne los datos de todas sus máquinas y decide qué sube al centro de datos.
5. La copia de seguridad diaria de los archivos de la oficina.

## Mapa conceptual

<figure markdown="span">
  ![Mapa conceptual de la Unidad 3: la computación en la nube y sus tres ramas —concepto y niveles, funciones y uso en la empresa, y arquitecturas y retos](assets/img/ud3-mapa-conceptual.png){ width="960" }
  <figcaption>Síntesis de la unidad: la computación en la nube se aborda desde su <strong>concepto y niveles</strong> (definición, características del NIST, modelos de servicio IaaS/PaaS/SaaS y modelos de despliegue), sus <strong>funciones y uso en la empresa</strong> (procesar y almacenar datos, ejecutar aplicaciones, trabajo colaborativo, ventajas e inconvenientes y copias de seguridad) y sus <strong>arquitecturas y retos</strong> (del *cloud* al *edge*, *fog* y *mist*; seguridad y responsabilidad compartida; soberanía digital y sostenibilidad).</figcaption>
</figure>

## Autoevaluación

??? question "1. Cita las cinco características esenciales de la computación en la nube según el NIST."
    Autoservicio bajo demanda, acceso amplio a la red, recursos compartidos (*pooling*), elasticidad rápida y servicio medido (pago por uso).

??? question "2. ¿Qué diferencia hay entre IaaS y SaaS?"
    En IaaS el proveedor ofrece solo la infraestructura básica (servidores, almacenamiento, redes) y el cliente gestiona el sistema operativo, las aplicaciones y los datos. En SaaS el proveedor ofrece la aplicación completa lista para usar, y el cliente solo gestiona su configuración y sus datos.

??? question "3. ¿Qué es el *vendor lock-in*?"
    La dependencia de un proveedor concreto que dificulta, técnica o económicamente, migrar a otro proveedor distinto.

??? question "4. Explica la diferencia entre sincronización y copia de seguridad en la nube."
    La sincronización mantiene los archivos actualizados en tiempo real entre dispositivos, pero un borrado o cifrado accidental también se propaga. La copia de seguridad crea una copia adicional, normalmente con versiones históricas, pensada específicamente para poder recuperar los datos ante una pérdida o ataque.

??? question "5. ¿En qué consiste el modelo de responsabilidad compartida en la nube?"
    El proveedor es responsable de la seguridad *de* la nube (infraestructura física, red, virtualización); el cliente es responsable de la seguridad *en* la nube (configuración de sus servicios, gestión de accesos, cifrado y copias de seguridad de sus propios datos).

??? question "6. ¿Qué diferencia hay entre nube pública, privada e híbrida?"
    La nube pública es infraestructura compartida por múltiples clientes y gestionada por un proveedor externo. La nube privada es de uso exclusivo de una organización, con más control y más coste. La nube híbrida combina ambas, moviendo cargas entre una y otra según coste, rendimiento o normativa.

??? question "7. ¿Qué mide el PUE de un centro de datos y qué valor es mejor?"
    El PUE (*Power Usage Effectiveness*) mide la relación entre la energía total que consume el centro de datos y la que usan realmente sus equipos informáticos. Cuanto más próximo a 1, más eficiente es el centro de datos.

??? question "8. ¿En qué consiste la regla 3-2-1 de copias de seguridad?"
    Mantener al menos 3 copias de los datos, en 2 soportes distintos, con 1 copia fuera de las instalaciones (por ejemplo, en la nube).

??? question "9. ¿Qué es la soberanía digital?"
    La capacidad de un país, una administración o una empresa de mantener el control sobre sus datos e infraestructuras digitales, sin depender en exceso de proveedores extranjeros sujetos a legislaciones distintas.

??? question "10. Cita tres funciones principales de la nube."
    Por ejemplo: almacenamiento e intercambio de información, procesamiento de datos bajo demanda, ejecución de aplicaciones y APIs, bases de datos gestionadas, copia de seguridad y recuperación ante desastres, y plataforma de desarrollo y despliegue.

??? question "11. Indica dos posibilidades que ofrece la nube para el trabajo en la empresa."
    Por ejemplo: colaboración en tiempo real sobre los mismos documentos con historial de versiones, acceso multidispositivo y multisede a la información, teletrabajo y equipos distribuidos, o escritorio como servicio (DaaS).

??? question "12. ¿Qué es el *edge computing* y qué ventaja principal aporta frente al *cloud computing*?"
    Consiste en procesar los datos en el propio dispositivo o muy cerca de él, en lugar de enviarlos todos a la nube. Su ventaja principal es la **baja latencia** (respuesta en tiempo real), además de reducir el tráfico de red y poder seguir funcionando sin conexión. A cambio, tiene menos capacidad de cómputo y almacenamiento y es más difícil de mantener.

??? question "13. ¿Qué diferencia hay entre *fog* y *mist computing*?"
    El *fog computing* es una capa intermedia en la red local o de área (pasarelas, routers, pequeños servidores) que agrega y preprocesa los datos de muchos dispositivos antes de decidir qué sube a la nube. El *mist computing* lleva el procesamiento al extremo mismo de la red, a los microcontroladores y sensores más simples, para tareas mínimas y de muy bajo consumo.

??? question "14. ¿Qué perfil profesional se asocia a cada nivel de servicio (IaaS, PaaS y SaaS)?"
    **IaaS**: administración de sistemas y redes en la nube (más cercano a ASIR). **PaaS**: desarrollo de aplicaciones (DAW y DAM). **SaaS**: usuarios profesionales y personal que administra la aplicación y da soporte.

??? question "15. ¿Qué es un SLA y qué suele incluir?"
    El acuerdo de nivel de servicio (*Service Level Agreement*): el compromiso escrito del proveedor sobre la **disponibilidad** del servicio (por ejemplo, 99,9 %), el **soporte** y sus tiempos de respuesta, y las **compensaciones** si no se cumple.

??? question "16. ¿Qué diferencia hay entre nube híbrida y multinube?"
    La nube **híbrida** combina nube pública y privada. La **multinube** usa a la vez servicios de **varios proveedores de nube pública**, sobre todo para reducir la dependencia de uno solo. Pueden darse a la vez.

??? question "17. ¿Qué son las regiones y las zonas de disponibilidad de un proveedor de nube?"
    Una **región** es la zona geográfica donde el proveedor tiene sus centros de datos y donde el cliente elige guardar sus datos. Las **zonas de disponibilidad** son centros de datos independientes dentro de una región, con alimentación y red propias, para que la avería de uno no detenga el servicio.

??? question "18. Cita una ventaja y un inconveniente de los centros de datos submarinos como el Project Natick."
    **Ventaja**: refrigeración gratuita con el agua del mar (y menos averías, o cercanía a la población costera). **Inconveniente**: no se pueden reparar sin sacarlos a la superficie (o el coste de los cables de energía y red, o el posible impacto ambiental).
