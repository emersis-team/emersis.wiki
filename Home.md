# Propuesta de Proyecto [Inception Deck] 

Punto de partida para un proyecto ágil.

**Por qué estamos aquí [why are we here]**
  A partir de la pandemia generada por el COVID19, el Centro de Investigación y Desarrollo de Sistemas Operacionales (CIDESO), perteneciente a la Dirección General de Investigación y Desarrollo (DIGID) del Ejército Argentino, elabora la siguiente propuesta de ¨Sistema¨ para contribuir con la solución de la crisis actual. El sistema apunta, por un lado, a vincular aquellos interesados que quieran colaborar con aquellos que tengan necesidades que satisfacer en el marco de una Emergencia, es decir conectar a alguien que tiene una capacidad con alguien que tiene una necesidad, sumando la posibilidad de incluir a determinadas instancias Gubernamentales en la gestión y coordinación del conjunto de las iniciativas que se generen.

**Usuarios del sistema [target customer]**
Entidades públicas     nacionales, provinciales o municipales vinculadas a la gestión de emergencias, como comité de crisis, junta de defensa civil,     etc.(Usuario-Coordinador que declara una Emergencia)
Instituciones/entidades involucradas (nacionales, provinciales,     municipales, Ongs)
Ciudadanos     comprometidos (donantes, voluntarios, etc...)
Personas en general
Necesidad/oportunidad del sistema [statement of need or opportunity]
Atender la necesidad de colaborar con las Instituciones y entidades involucradas en una Emergencia.
Canalizar el deseo de colaboración de personas, instituciones o entidades que pueden aportar capacidades, insumos o servicios para hacer frente a la Emergencia.

Nombre del producto [product name]
Opciones:
EMERSIS - Sistema para el Manejo de Emergencias 
SICOFE o SICOFREM - Sistema de Colaboración frente a Emergencias
Categoría del producto  [product category]
Sistema de coordinación y gestión
Sistema operacional
Beneficios clave [key benefit, compelling reason to buy]
Toda persona,institución o entidad puede participar
Alerta sobre demandas insatisfechas
Aviso de capacidades disponibles.         
Información centralizada     
Información georeferenciada     
Mejora la coordinación de equipos de trabajo dispersos     
Mínimos requisitos para poder operar el sistema
Competencia [primary competitive alternative]
Proyecto de Gestión de Crisis (CITEDEF-Argentina)
Sistema para la interaccion entre distintos organismos y entidades frente a una Crisis, que pareciera estar en desuso. El portal está en linea, pero las ultimas publicaciones y años en que se puede ver actividad es del 2012.

http://www.sistema-crisis.gob.ar/#reg

Campañas de donación y voluntariado
https://www.giving.sg/search?q=&causeId=26755



Banco de Alimentos ( Donación de  alimentos )

Una plataforma digital que agiliza la gestión de donaciones y su entrega a las organizaciones a partir de la colaboración de voluntarios que donan su tiempo y vehículo para realizar el traslado.
https://www.bancodealimentos.org.ar/lanzamiento-app/
https://play.google.com/store/apps/details?id=ar.org.bancodealimentos.app&hl=en

Diferenciación [statement of primary differentiation]
La posibilidad de usar el sistema desde dispositivos móviles, una tablet o celular, además de una PC.    
Capacidad para gestionar varias emergencias en simultáneo.
Participación del ciudadano común y de entidades hasta instituciones.
No identificado con estructuras públicas o privadas y de libre disponibilidad   


Descripción del Producto [Product Box]

1- Características y beneficios 
El sistema tiene que funcionar en web, tanto para PC como para tablet y Celular
El sistema tiene que vincular interesados que ingresan por decisión propia
El sistema tiene que tener distintos Roles:
Usuario-EntidadQueRequiereODaAyuda
Usuario-CiudadanoQueDaAyudaORecibeAyuda,
Usuario-Coordinador(Estado)
El sistema tiene que tener un Mapa Interactivo para localizar a los interesados
El sistema debe permitir difundir información de interés por parte del Usuario-Coordinador (Noticias)
El sistema debe permitir difundir información complementaria a la Emergencia actual (calcos KMZ) Ej. Zona inundada, zona de infectados por virus, etc
El sistema tiene que dar ayuda en esta etapa de cuarentena con la limitaciones existentes
El sistema tiene que servir para la emergencia actual (Covid19) y para otra emergencia futura (terremoto, inundación, etc)
El sistema tiene que servir para gestionar más de una emergencia en simultáneo (pandemia y terremoto a la vez), los usuarios se pueden vincular a la emergencia en la cual quieren colaborar.
El sistema tiene que poder funcionar con usuarios validados o no validados
El sistema tiene que poder funcionar con usuario UsuarioCoordinador o no
El sistema tiene que poder validar/certificar una EntidadQueRequiereODaAyuda por parte de un UsuarioCoordinador (como twitter que tiene usuarios verificados)
El sistema tiene que poder determinar la entidad más indicada para recibir una capacidad por parte de un UsuarioCoordinador
El sistema tiene que tener un sistema de logros/puntos por la entrega de la capacidad (donación material o servicio)
El sistema tiene que poder retuitear, o poner en facebook tanto una necesidad como una capacidad entregada
El sistema tiene que poder denunciar a otro usuario (por x motivo)
El sistema tiene que ayudar a los problemas actuales: necesidades de insumos, personal, infectados, servicio de ambulancias, centros con camas, disponibilidad de camas, colchones, alimentos, servicios, etc.

Ejemplo: Un usuario ofrece máscaras de protección impresas en 3d que quiere donar
Ejemplo: Un usuario ofrece insumo de plástico para que alguien fabrique mascaras de proteccion en 3d
Ejemplo: Una entidad lanza un alerta de necesidad de 50 máscaras de protección
Ejemplo: Una entidad lanza un alerta de necesidad de 3 respiradores artificiales
Ejemplo: Un usuario ofrece su servicio como programador para programar arduino para crear respiradores artificiales
Ejemplo: Un usuario coordinador certifica que un usuario Entidad es quien dice ser
Ejemplo: Un usuario coordinador asigna prioridad a la necesidad de cierta Entidad

2- Slogan 
¨Yo tengo, yo te doy¨
¨Yo te ayudo, tu me ayudas¨
“En la emergencia todos colaboramos”


3- Una resumen del diseño

Portal web
Cliente liviano javascript
Mapa - Leaflet:
https://github.com/Leaflet/Leaflet
Plug-in para KMZ:
https://github.com/Raruto/leaflet-kmz
Servicio de Autenticación
https://www.apereo.org/projects/cas
Servidor PHP con apache, mySQL

Alcance del Producto [Yes and Not List]
En alcance:
Alta de usuarios persona / institución / entidad 
Ingreso de alerta  de demandas insatisfechas
Ingreso de aviso de capacidad ofrecida
Información georeferenciada de los interesados
Vinculación entre interesados

Fuera de alcance:
Identificación de usuarios con apellido y dni
Seguimiento (Trackeo) de las colaboraciones

Expectativas del Proyecto [What’s Going To Give?]
Cuales son las restricciones clave más importantes para el proyecto. Orden de lo más importante a lo menos importante.


Alcance


2




Costo






4
Tiempo
1






Calidad




3



Dimensión [What’s It Going To Take?]
1- Cuánto tiempo llevará para hacerlo - Esfuerzo

Prototipo Exploratorio 1 mes (720 hs. hombre)
Sistema final 1 año (8640 hs. hombre)

2- Cuánto costo tendrá

Solo el costo del hosteo para que el sistema esté en línea.
No se considera el costo de los profesionales.

3- Qué equipo de personas se necesita para llevarlo a cabo
1 Líder de equipo
6 desarrolladores part time
1 Diseñador gráfico
1 Especialista en Bases de Datos
Arquitectura [Blueprint]


Casos de uso Principales (borrador):
El comité de crisis crea un evento que va manejar (eso lo convierte en Usuario-Coordinador).
Comité le pasa el link de registro a los jefes de distintos servicios y organizaciones para que se participen en el evento. Esto habilitaría al logueo inicial de estos usuarios en forma validada/certificada.
Un usuario completa sus datos de registro y espera la autorización (que lo convierte en  Usuario-Colaborador  del sistema)
Cada Usuario-Colaborador completa una planilla con los recursos que tiene y los recursos que necesita. Por ejemplo: lo que tiene - un hospital con un total de 2 quirófanos y 100 camas (de las cuales 20 ya están ocupadas), 3 ambulancias; lo que necesita -> le faltan 3 camilleros, 4 respiradores y 200 barbijos. 
Los usuarios quedan georeferenciado en el mapa
Cualquier usuario puede consultar la disponibilidad de ciertos recursos y visualizar su ubicación en el mapa.
Usuario-Coordinador puede realizar notificaciones y publicaciones para que las vean todos los usuarios o un usuario en particular.
Usuario-Coordinador puede realizar calcos para la Emergencia actual, y lo podran ver los usuarios suscriptos a la misma




