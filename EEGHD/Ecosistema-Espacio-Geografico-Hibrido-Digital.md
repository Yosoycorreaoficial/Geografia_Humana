# Ecosistema del Espacio Geográfico Híbrido Digital (EGHD)

**Línea de investigación:** Cibergeografía, geocomputación y geografía crítica radical

*Fundamentos epistemológicos, arquitectura sociotécnica en cuatro capas, gobernanza de datos y resistencia al extractivismo algorítmico*

> **Autoría:** Juan Antonio Pulido Correa. Investigador independiente en Geografía Humana, Cibergeografía y Geocomputación. Proyecto GEO_IA, Ciudad de México, México.
>
> **Fecha:** diciembre de 2026
>
> **Estatus del documento:** propuesta conceptual de investigación. El EGHD es un concepto de elaboración propia que se apoya en teorías consolidadas; no es, por sí mismo, una corriente establecida de la disciplina.
>
> **Declaración de transparencia sobre el uso de IA:** se utilizaron herramientas de inteligencia artificial como apoyo para la recopilación dirigida de datos, la sistematización bibliográfica, la estructuración y el contraste crítico. Los sistemas de IA no figuran como autores. La dirección conceptual, el posicionamiento desde la geografía crítica radical, la definición de las categorías socioespaciales y la validación final corresponden al autor humano.

---

## Resumen

Este documento sistematiza el concepto y la arquitectura operativa del Espacio Geográfico Híbrido Digital (EGHD). Frente a los modelos hegemónicos de «ciudades inteligentes», caracterizados por la centralización corporativa, la vigilancia y el extractivismo de datos, se propone un ecosistema socioespacial articulado en cuatro capas técnicas y un marco de gobernanza comunitaria.

El texto integra aportes de la geografía crítica radical, la geografía humanista, los estudios críticos de software y la economía política de los datos. Su objetivo es establecer salvaguardas contra la gentrificación algorítmica, la brecha material y la pérdida de soberanía territorial. También reconoce los límites de la propuesta: sus tensiones jurídicas, sus riesgos de captura y la ausencia, por ahora, de evidencia empírica propia.

## Contenido

1. [Genealogía teórica: cuatro corrientes](#1-genealogía-teórica-cuatro-corrientes)
2. [Definición operativa y dimensiones indisociables](#2-definición-operativa-y-dimensiones-indisociables)
3. [Principios de diseño crítico y sociotécnico](#3-principios-de-diseño-crítico-y-sociotécnico)
4. [Arquitectura del ecosistema: cuatro capas acopladas](#4-arquitectura-del-ecosistema-cuatro-capas-acopladas)
5. [Actores del ecosistema y contrapesos de poder](#5-actores-del-ecosistema-y-contrapesos-de-poder)
6. [Flujos operativos, gobernanza y salvaguardas territoriales](#6-flujos-operativos-gobernanza-y-salvaguardas-territoriales)
7. [Casos de uso estratégicos](#7-casos-de-uso-estratégicos)
8. [Casos de referencia y lecciones](#8-casos-de-referencia-y-lecciones)
9. [Límites, riesgos y preguntas abiertas](#9-límites-riesgos-y-preguntas-abiertas)
10. [Fuentes y referencias bibliográficas](#10-fuentes-y-referencias-bibliográficas-apa-7a-ed)

---

## 1. Genealogía teórica: cuatro corrientes

El EGHD no es una simple yuxtaposición de infraestructura física e interfaces digitales. Es una formación socioespacial en la que el código, los flujos de datos y los algoritmos coproducen la materialidad urbana y la experiencia cotidiana. Su fundamento se organiza en **cuatro corrientes**, cada una con varios exponentes. La visión panorámica de la geografía humana en la que se inscriben puede consultarse en Hiernaux y Lindón (2006).

### 1.1 Geografía crítica del espacio, la técnica y el territorio

| Exponente | Categoría central | Aporte al EGHD |
| --- | --- | --- |
| **Henri Lefebvre** | *Producción social del espacio* (1974) | Propone la tríada del espacio percibido (prácticas espaciales), concebido (representaciones técnicas y urbanísticas) y vivido (espacios de representación simbólica). En el EGHD, las plataformas digitales operan sobre el espacio concebido para reconfigurar el espacio vivido. |
| **Milton Santos** | *Sistema de objetos y sistema de acciones; unicidad técnica* (1996) | Define el espacio geográfico como un conjunto indisociable de objetos (fijos técnicos) y acciones (flujos informacionales y normativos). Advierte que la técnica global impone racionalidades hegemónicas sobre los territorios locales. |
| **Rogério Haesbaert** | *Multiterritorialidad* (2004) | Analiza cómo los sujetos habitan redes multiterritoriales atravesadas por relaciones desiguales de poder, y distingue la movilidad privilegiada de las élites de la precarización territorial de otros grupos. |

Tres referencias complementarias amplían este marco: el **espacio de flujos** de Castells (1996), la **compresión espacio-temporal** de Harvey (1989) y el **tercer espacio**, real e imaginado a la vez, de Soja (1996), que dialoga con la tríada de Lefebvre.

### 1.2 Estudios críticos del software y espacios híbridos

| Exponente | Categoría central | Aporte al EGHD |
| --- | --- | --- |
| **Rob Kitchin y Martin Dodge** | *Código/Espacio* (2011) | Muestran que el software dejó de ser una herramienta auxiliar y se volvió condición del territorio: cuando el código o la red fallan, el espacio pierde su funcionalidad social. |
| **Adriana de Souza e Silva** | *Espacios híbridos* (2006) | Conceptualiza los espacios híbridos como entornos móviles generados por la conectividad constante, que disuelven la frontera binaria entre lo físico y lo virtual mediante prácticas situadas. |

Kitchin (2014) aporta además una crítica al urbanismo de datos en tiempo real que advierte contra su tecnocratismo y su sesgo hacia lo cuantificable.

### 1.3 Geografía humanista y experiencia urbana

| Exponente | Categoría central | Aporte al EGHD |
| --- | --- | --- |
| **Yi-Fu Tuan** | *Topofilia* (1974); *espacio y lugar* (1977) | Define la topofilia como el vínculo afectivo entre las personas y los lugares, y entiende el lugar como experiencia. Recuerda que habitar requiere arraigo corporal, memoria afectiva y fricción sensorial. |
| **Alicia Lindón** | *Constructivismo geográfico e imaginarios urbanos* (2007) | Desde una mirada constructivista, muestra cómo los lugares se configuran mediante imaginarios y prácticas de quienes los habitan, frente a la abstracción geométrica del dato. |
| **Kevin Lynch** | *Imaginabilidad urbana* (1960) | Aporta las categorías de legibilidad espacial (sendas, bordes, distritos, nodos e hitos). |
| **Guy Debord** | *Psicogeografía y crítica del espectáculo* (1955, 1967) | Critica la mercantilización espectacular del espacio urbano y propone la deriva como forma de apropiación subversiva. |

### 1.4 Economía política de los datos

| Exponente | Categoría central | Aporte al EGHD |
| --- | --- | --- |
| **Shoshana Zuboff** | *Capitalismo de vigilancia* (2019) | Denuncia la extracción de la experiencia humana como materia prima para la predicción conductual y la acumulación corporativa. |
| **Nick Couldry y Ulises A. Mejias** | *Colonialismo de datos* (2019) | Sostienen que la apropiación de la vida humana a través de los datos reproduce lógicas coloniales de extracción y las integra al capitalismo contemporáneo. |

**Cómo se articulan.** La primera corriente explica que el espacio se produce socialmente. La segunda, que hoy el código participa en esa producción. La tercera, que el habitar no se reduce a datos. La cuarta, quién se apropia de ellos y con qué fines.

---

## 2. Definición operativa y dimensiones indisociables

El Espacio Geográfico Híbrido Digital (EGHD) se define como una formación socioespacial dinámica en la que la materialidad del territorio, las infraestructuras algorítmicas y la agencia colectiva se coproducen mutuamente. Integra tres dimensiones articuladas:

- **Dimensión físico-material:** soporte biofísico e infraestructura urbana construida, incluidas calles, plazas, edificaciones, ecosistemas remanentes, redes de movilidad y condiciones microclimáticas.
- **Dimensión digital-algorítmica:** capas de información georreferenciada, redes de sensores, protocolos de interoperabilidad, plataformas cívicas, modelos de inteligencia artificial geoespacial (GeoAI) y gemelos digitales. Las condiciones de uso de estos dos últimos se desarrollan en la sección 4.3.
- **Dimensión socio-simbólica y vivida:** memorias colectivas, conflictos socioambientales, prácticas culturales, percepción multisensorial y redes de cuidado comunitario que otorgan sentido histórico al lugar.

Su propósito estratégico trasciende la eficiencia administrativa y la sensorización tecnocrática. Busca habilitar un entorno de apropiación democrática donde las comunidades puedan leer, auditar y transformar su hábitat sin subordinarse a lógicas de extracción de datos o de especulación inmobiliaria.

---

## 3. Principios de diseño crítico y sociotécnico

- **Contextualidad y fricción situada.** Toda intervención digital debe responder a las condiciones históricas, ecológicas y sociales del lugar concreto, y rechazar soluciones estandarizadas que borren la identidad barrial.
- **Interoperabilidad y estándares abiertos.** Uso de especificaciones abiertas para evitar el secuestro tecnológico (*vendor lock-in*): GeoJSON (RFC 7946, del IETF; Butler et al., 2016), servicios de mapas y objetos de la OGC e ISO (WMS 1.3.0, WFS 2.0 y OGC API – Features), APIs REST y MQTT (OASIS, 2019) para dispositivos IoT.
- **Inclusión material y arquitectura *offline-first*.** Diseño multilingüe, de bajo consumo de ancho de banda y operativo con conectividad intermitente o dispositivos de gama básica, para que la brecha digital no se traduzca en exclusión territorial.
- **Trazabilidad y auditabilidad algorítmica.** Transparencia sobre las fuentes, la fecha de actualización, la calidad métrica y los criterios de filtrado o recomendación de cada capa.
- **Soberanía digital y bienes comunes de datos.** Gobernanza comunitaria de los acervos territoriales mediante un esquema de **licenciamiento diferenciado por niveles** (sección 6.2). Se distingue entre lo que puede ser abierto sin condiciones y lo que debe protegerse con mecanismos contractuales y de custodia. Una licencia abierta no permite, por definición, restringir quién usa los datos o para qué (Open Source Initiative, s. f.; OpenStreetMap Foundation, s. f.); por eso las restricciones de uso inmobiliario, comercial o policial se plantean como acuerdos de acceso, no como licencias abiertas.
- **Representación multisensorial.** Incorporación de variables ambientales y afectivas, como paisaje sonoro, estrés térmico, calidad del aire y percepción de seguridad, más allá de la cartografía euclidiana convencional.

---

## 4. Arquitectura del ecosistema: cuatro capas acopladas

### 4.1 Capa física y de computación en el borde (*edge*)

- **Nodos territoriales:** barrios, estaciones de transferencia modal, espacios públicos, hitos patrimoniales y corredores ecológicos.
- **Sensórica ambiental y comunitaria:** estaciones de bajo costo para medir microclima, decibelios, material particulado y conteo peatonal anonimizado en el borde. Se prohíben la captura biométrica, el reconocimiento facial y el rastreo de direcciones MAC.
- **Dispositivos de activación *in situ*:** señalética física resistente con códigos QR, etiquetas NFC y balizas de bajo consumo que enlazan el entorno inmediato con repositorios locales, sin exigir la descarga de aplicaciones pesadas.

### 4.2 Capa de datos geoespaciales

- **Base cartográfica abierta:** integración de OpenStreetMap, cartografía participativa, datos catastrales públicos (por ejemplo, marcos geoestadísticos abiertos) y capas hidrográficas o de cobertura vegetal. Las bases que se fusionen con datos de OpenStreetMap quedan sujetas a la licencia ODbL (véase 6.2).
- **Motor de flujos en tiempo real:** ingesta de datos dinámicos sobre transporte público, alertas hidrometeorológicas e incidencias urbanas reportadas por la ciudadanía.
- **Repositorio de narrativas situadas:** archivo multimedia georreferenciado (historia oral, fotografía documental, cartografía social, paisajes sonoros) con metadatos explícitos de autoría comunitaria. Este repositorio pertenece al nivel de protección más alto (6.2) y se mantiene separado de las bases derivadas de OpenStreetMap.

### 4.3 Capa de inteligencia y mediación

- **Analítica espacial crítica:** cálculo de isócronas de accesibilidad a servicios básicos, detección de islas de calor urbano y diagnóstico de desigualdades en infraestructura verde.
- **Curaduría y moderación comunitaria:** procesos asamblearios o delegados por organizaciones vecinales para validar, contextualizar y jerarquizar contenidos, en sustitución del ranking puramente algorítmico o comercial.
- **Reglas de mediación contextual:** algoritmos auditables que adaptan la visualización según ubicación, temporalidad y necesidad operativa, sin crear cámaras de eco ni túneles de consumo.
- **GeoAI y gemelos digitales (condiciones de uso).** La GeoAI ofrece capacidades de análisis espacial, pero también riesgos de sesgo, opacidad y concentración de poder (Janowicz et al., 2020; Crawford, 2021). Por ello:
  - los modelos se entrenan solo con datos autorizados por la comunidad y según su nivel de protección;
  - se documentan los modelos y los conjuntos de datos (origen, límites, sesgos conocidos) y se someten a auditoría periódica;
  - se prohíben los usos de valoración inmobiliaria predictiva, perfilamiento de personas y vigilancia o policía predictiva;
  - se prefieren modelos ligeros, ejecutables en el borde, y se mide su consumo energético;
  - los gemelos digitales se construyen solo con propósito acotado (por ejemplo, simular riesgo de inundación) y bajo gobernanza comunitaria.

### 4.4 Capa de experiencia e interfaz

- **Cartografía web progresiva (PWA):** visualizador ligero de capas temáticas, accesible desde cualquier navegador móvil estándar.
- **Módulos de realidad aumentada (AR) situada:** superposición en campo de capas históricas, proyecciones de riesgo climático o infraestructuras ocultas (cauces entubados, memoria urbana demolida).
- **Dispositivos físicos de mediación colectiva:** quioscos comunitarios, proyecciones urbanas e instalaciones inmersivas en escuelas, bibliotecas y centros culturales para el debate público presencial.

---

## 5. Actores del ecosistema y contrapesos de poder

A diferencia de los modelos tecnocráticos, que suponen una colaboración neutral entre actores, el EGHD reconoce las asimetrías estructurales de poder y establece responsabilidades vinculantes:

| Actor | Rol operativo | Contrapeso y responsabilidad crítica |
| --- | --- | --- |
| **Comunidad y organizaciones de base** | Coproducen narrativas, definen prioridades territoriales y validan la pertinencia de las capas. | Conservan el derecho de veto sobre datos sensibles y la titularidad colectiva del archivo. |
| **Gobiernos locales** | Aportan infraestructura pública, interoperabilidad con datos abiertos y respaldo normativo. | Sujetos a auditoría ciudadana; tienen prohibido usar el sistema para vigilancia o fiscalización punitiva. |
| **Academia y laboratorios críticos** | Desarrollan metodologías de cartografía participativa, analítica espacial y evaluación de impacto. | Obligación de transferencia tecnológica y formación técnica local, para evitar el extractivismo académico. |
| **Sector cultural y creativo** | Diseñan mediaciones sonoras, visuales y narrativas que traducen datos complejos en experiencia habitable. | Evitan la estetización superficial o la folclorización del territorio para consumo turístico. |
| **Desarrolladores cívicos** | Construyen software libre, mantienen estándares abiertos y garantizan la seguridad informática. | Publican el código bajo licencias libres (GPL o MIT) para asegurar la soberanía tecnológica. |

**Mecanismos de cumplimiento (por definir en cada despliegue).** Para que estas responsabilidades sean exigibles se proponen: convenios de colaboración con cláusulas de salida, un comité de auditoría con mayoría comunitaria, una bitácora pública de accesos a los datos de nivel 2 y 3, y la suspensión del acceso ante incumplimientos. Su diseño jurídico concreto depende de cada jurisdicción y requiere asesoría legal.

---

## 6. Flujos operativos, gobernanza y salvaguardas territoriales

### 6.1 Ciclo operativo en cinco fases

1. **Captura situada:** recolección híbrida mediante sensores ambientales calibrados, talleres de cartografía social y fuentes públicas abiertas.
2. **Normalización y anonimización:** limpieza topológica, estandarización de metadatos y aplicación de técnicas de protección de la privacidad (agregación espacial, *k*-anonimato o privacidad diferencial) antes del almacenamiento. En áreas pequeñas y poco pobladas hay que evaluar el equilibrio entre utilidad del dato y riesgo de reidentificación.
3. **Interpretación dialógica:** cruce entre el análisis espacial cuantitativo y la lectura cualitativa realizada por los habitantes del territorio.
4. **Activación territorial:** despliegue de capas digitales en campo, vinculadas a procesos presenciales (recorridos comentados, asambleas vecinales, jornadas ambientales).
5. **Auditoría y retroalimentación:** evaluación periódica del impacto social, revisión de sesgos algorítmicos y mantenimiento físico de los nodos.

### 6.2 Economía política del dato y blindaje antidesplazamiento

**Licenciamiento diferenciado por niveles.** Los datos de un mismo ecosistema no requieren el mismo régimen. Se propone separarlos en tres niveles:

| Nivel | Contenido | Régimen | Observaciones |
| --- | --- | --- | --- |
| **1. Abierto** | Base cartográfica (OpenStreetMap y datos públicos) y código fuente. | Licencias abiertas: ODbL para datos y GPL o MIT para código. Sin restricciones de uso. | La ODbL permite cualquier uso, incluido el comercial, y exige que las bases derivadas que se publiquen conserven la misma licencia (OpenStreetMap Foundation, s. f.; Open Data Commons, s. f.). |
| **2. Condicionado** | Capas analíticas comunitarias agregadas (isócronas, islas de calor por zona). | Fideicomiso de datos y acuerdos de acceso con compromisos explícitos de uso. | Las restricciones son contractuales y no una licencia abierta. Requieren identificar a quienes acceden y prever sanciones. |
| **3. Sensible** | Narrativas, memoria oral, ubicaciones sensibles y datos de personas. | Custodia comunitaria, no publicación por defecto y derecho de veto, con protocolos inspirados en los principios CARE (Carroll et al., 2020). | No se fusiona con bases derivadas de OpenStreetMap. |

**Separación técnica.** Según la guía comunitaria de OpenStreetMap, los datos propios que no se fusionan con los de OSM forman una base *colectiva* y no una base *derivada*, por lo que no heredan la obligación de compartir bajo la misma licencia. Las capas de nivel 2 y 3 deben mantenerse en bases propias y combinarse con OSM solo en la visualización. Cada caso debe revisarse con asesoría legal.

**Fideicomisos de datos comunitarios.** Los acervos de nivel 2 y 3 se resguardan bajo figuras jurídicas de gobernanza común (fideicomiso, asociación civil, cooperativa u otra, según la legislación local) para impedir su venta o cesión a plataformas de intermediación inmobiliaria, aseguradoras o corporaciones tecnológicas. El proyecto DECODE exploró este tipo de arquitectura en pilotos en Barcelona y Ámsterdam (sección 8).

**Cláusulas antidesplazamiento.** Se entiende por *gentrificación algorítmica* el proceso por el cual plataformas y modelos de valoración, al volver más visibles y calculables los barrios, elevan su rentabilidad percibida y aceleran el desplazamiento de sus habitantes. Se apoya en la lógica de la gentrificación como frontera de acumulación urbana (Smith, 1996) y en el papel de las tecnologías digitales en la financiarización de la vivienda (Fields, 2022). Por ello, toda implementación en barrios populares o zonas de tensión inmobiliaria debe articularse con instrumentos de protección de inquilinos y regulación del uso de suelo. Ninguna cláusula del propio sistema sustituye a esas políticas públicas.

**Contratación pública con soberanía de datos.** Cuando el sistema se financie con recursos públicos, conviene incluir cláusulas de soberanía de datos en los contratos, una recomendación que formuló el proyecto DECODE (2019).

### 6.3 Sostenibilidad material y ciclo de vida

Asignación presupuestal explícita para reparación modular, suministro energético autónomo (paneles solares en nodos aislados) y gestión de residuos electrónicos, para evitar la obsolescencia programada en el espacio público.

---

## 7. Casos de uso estratégicos

- **Cartografía de memoria viva y resistencia.** Recorridos urbanos con archivos sonoros y visuales sobre la historia obrera, barrial o ecológica, que protegen el anonimato de los testigos y evitan la turistificación.
- **Mapa de justicia ambiental y confort térmico.** Visualización en tiempo real de islas de calor, cobertura arbórea, ruido y calidad del aire, para sustentar demandas ciudadanas de inversión en infraestructura verde en las periferias urbanas.
- **Observatorio ciudadano de movilidad y cuidados.** Registro colaborativo de accesibilidad peatonal, tiempos reales de espera en transporte público, puntos de siniestralidad vial y redes locales de apoyo comunitario.
- **Aula territorial expandida.** Proyectos pedagógicos en los que estudiantes y docentes investigan problemáticas socioambientales de su propio entorno, combinando trabajo de campo y análisis geoespacial libre.

---

## 8. Casos de referencia y lecciones

El EGHD aún no tiene un despliegue propio. Estos cuatro casos, que no son EGHD en sentido estricto, ofrecen evidencia sobre componentes de la propuesta.

### 8.1 Mapatón CDMX (Ciudad de México, 2016)

El Laboratorio para la Ciudad, dependencia del gobierno capitalino, convocó entre el 29 de enero y el 14 de febrero de 2016 a mapear con una aplicación móvil las rutas del transporte concesionado, del que no existía un registro sistemático. El mecanismo fue un juego con puntos y premios (Participedia, s. f.). Según un informe del BID, se mapearon 4,110 recorridos, de los cuales 2,746 fueron validados, y se publicaron como datos abiertos.

**Lección:** la cartografía colectiva puede generar información pública que el Estado no tenía. A la vez, la validación de datos exigió un trabajo considerable, y los incentivos monetarios plantean la pregunta de si la participación se sostiene sin ellos.

### 8.2 MapMap y Mapatón Ciudadano (Xalapa, 2016-2017)

La comunidad Codeando Xalapa desarrolló MapMap, una aplicación de código abierto para georreferenciar rutas de transporte público. Entre 2016 y 2017 se recopilaron 162 rutas, y aproximadamente la mitad incluía sus paradas. La iniciativa contó con la colaboración de WRI, OpenStreetMap y el ayuntamiento (Montenegro Ñeco et al., s. f.).

**Lección:** una herramienta de software libre, desarrollada por una comunidad cívica local y con datos liberados en formato abierto, es viable y replicable. Coincide con los principios de código abierto y de desarrolladores cívicos del EGHD.

### 8.3 Map Kibera (Nairobi, 2009)

En 2009, trece jóvenes residentes del asentamiento informal de Kibera mapearon su comunidad en OpenStreetMap, en un proceso impulsado por Erica Hagen y Mikel Maron. El proyecto derivó en Voice of Kibera y en una red de periodismo ciudadano en video (Hagen, 2011, 2017).

**Lección:** la visibilidad cartográfica puede dar a una comunidad poder de interlocución con las autoridades. Pero publicar los datos en una plataforma abierta implica que el proyecto no controla los usos posteriores. Desde el inicio hubo advertencias sobre el posible daño de mapear una zona vulnerable y la necesidad de vigilar cómo usan esa información el gobierno y otros actores. Es precisamente la tensión que el esquema de niveles de la sección 6.2 intenta administrar.

### 8.4 DECODE (Barcelona y Ámsterdam, 2017-2019)

DECODE (*Decentralised Citizens Owned Data Ecosystem*) fue un proyecto europeo de Horizonte 2020 que desarrolló una arquitectura abierta y que respeta la privacidad para que las personas controlen sus datos, con pilotos en ciencia ciudadana y democracia digital en Barcelona y Ámsterdam. Su informe final reúne lecciones y recomendaciones de política para crear bienes comunes de datos urbanos, entre ellas incluir cláusulas de soberanía de datos en la contratación pública (DECODE, 2019).

**Lección:** existen prototipos jurídicos y técnicos de datos comunes en entornos urbanos. Queda abierta la pregunta de su sostenibilidad una vez terminado el financiamiento de un proyecto de investigación.

---

## 9. Límites, riesgos y preguntas abiertas

- **Falta de validación empírica.** El EGHD es una propuesta teórica. No hay pilotos propios ni indicadores de evaluación definidos. Antes de escalar convendría un piloto acotado, con indicadores de impacto social, acceso y uso.
- **Visibilidad y gentrificación.** Mejorar la legibilidad digital de un barrio puede atraer capital inmobiliario. Las cláusulas antidesplazamiento mitigan, pero no eliminan, este riesgo.
- **Captura y desigualdad en la participación.** La moderación comunitaria puede quedar en manos de quienes tienen más tiempo, capital social o capacidades técnicas. Hacen falta reglas de rotación, de inclusión y de resolución de conflictos.
- **Exigibilidad jurídica.** Las restricciones contractuales de uso (niveles 2 y 3) dependen de la legislación local y de la capacidad real de hacerlas cumplir. Se requiere asesoría legal específica.
- **Privacidad en áreas pequeñas.** Aun con anonimización, los datos de sensores y conteos en zonas poco pobladas pueden permitir reidentificación.
- **Costos y financiamiento.** No se ha definido el modelo de financiamiento sostenible para mantenimiento, energía y soporte técnico. Las vías a explorar incluyen presupuestos públicos con cláusulas de soberanía de datos, fondos académicos y modelos cooperativos.
- **Costo ambiental.** Sensores, dispositivos y modelos de IA tienen una huella material y energética que el diseño debe medir y minimizar.
- **Dependencia de plataformas.** Aun con estándares abiertos, parte del acceso pasará por infraestructura de terceros, como redes móviles y sistemas operativos.

---

## 10. Fuentes y referencias bibliográficas (APA 7.ª ed.)

Butler, H., Daly, M., Doyle, A., Gillies, S., Hagen, S., & Schaub, T. (2016). *The GeoJSON format* (RFC 7946). Internet Engineering Task Force. https://www.rfc-editor.org/info/rfc7946

Banco Interamericano de Desarrollo. (s. f.). [Entrada de blog sobre laboratorios urbanos y el Mapatón del Laboratorio para la Ciudad de México]. *Ciudades Sostenibles*. https://blogs.iadb.org/ciudades-sostenibles/es/?p=19363

Carroll, S. R., Garba, I., Figueroa-Rodríguez, O. L., Holbrook, J., Lovett, R., Materechera, S., Parsons, M., Raseroka, K., Rodriguez-Lonebear, D., Rowe, R., Sara, R., Walker, J. D., Anderson, J., & Hudson, M. (2020). The CARE principles for Indigenous data governance. *Data Science Journal, 19*(1), Artículo 43. https://doi.org/10.5334/dsj-2020-043

Castells, M. (1996). *The rise of the network society*. Blackwell.

Couldry, N., & Mejias, U. A. (2019). *The costs of connection: How data is colonizing human life and appropriating it for capitalism*. Stanford University Press.

Crawford, K. (2021). *Atlas of AI: Power, politics, and the planetary costs of artificial intelligence*. Yale University Press.

Debord, G. (1955). Introduction à une critique de la géographie urbaine. *Les Lèvres Nues*, (6), 11–15.

Debord, G. (1967). *La société du spectacle*. Buchet-Chastel.

DECODE. (2019). *Common knowledge: Citizen-led data governance for better cities* (Entregable D1.12, proyecto Horizonte 2020 n.º 732546). Nesta. https://www.nesta.org.uk/report/common-knowledge-citizen-led-data-governance-better-cities/

De Souza e Silva, A. (2006). From cyber to hybrid: Mobile technologies as interfaces of hybrid spaces. *Space and Culture, 9*(3), 261–278. https://doi.org/10.1177/1206331206289022

Fields, D. (2022). Automated landlord: Digital technologies and post-crisis financial accumulation. *Environment and Planning A: Economy and Space, 54*(1), 160–181.

Haesbaert, R. (2004). *O mito da desterritorialização: Do «fim dos territórios» à multiterritorialidade*. Bertrand Brasil.

Hagen, E. (2011). Mapping change: Community information empowerment in Kibera. *Innovations: Technology, Governance, Globalization, 6*(1), 69–94.

Hagen, E. (2017). *Open mapping from the ground up: Learning from Map Kibera* (Making All Voices Count Research Report). Institute of Development Studies. https://opendocs.ids.ac.uk/opendocs/handle/123456789/13244

Harvey, D. (1989). *The condition of postmodernity*. Blackwell.

Hiernaux, D., & Lindón, A. (2006). *Tratado de geografía humana*. Anthropos Editorial / Universidad Autónoma Metropolitana.

International Organization for Standardization. (2010). *Geographic information — Web Feature Service* (ISO 19142:2010).

Janowicz, K., Gao, S., McKenzie, G., Hu, Y., & Bhaduri, B. (2020). GeoAI: Spatially explicit artificial intelligence techniques for geographic knowledge discovery and beyond. *International Journal of Geographical Information Science, 34*(4), 625–636. https://doi.org/10.1080/13658816.2019.1684500

Kitchin, R. (2014). The real-time city? Big data and smart urbanism. *GeoJournal, 79*(1), 1–14. https://doi.org/10.1007/s10708-013-9516-8

Kitchin, R., & Dodge, M. (2011). *Code/space: Software and everyday life*. MIT Press.

Lefebvre, H. (1974). *La production de l'espace*. Éditions Anthropos.

Lindón, A. (2007). Los imaginarios urbanos y el constructivismo geográfico: Los hologramas espaciales. *EURE (Santiago), 33*(99), 31–46. https://doi.org/10.4067/S0250-71612007000200004

Lynch, K. (1960). *The image of the city*. MIT Press.

Montenegro Ñeco, E., Becerril del Toro, J. M., & Drouaillet Pumarino, R. (s. f.). [Entrada de blog sobre MapMap y el Mapatón Ciudadano de Xalapa]. *Conocimiento Abierto*, Banco Interamericano de Desarrollo. https://blogs.iadb.org/conocimiento-abierto/es/?p=9098

OASIS. (2019). *MQTT version 5.0* (OASIS Standard). https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html

Open Data Commons. (s. f.). *Open Database License (ODbL) v1.0*. https://opendatacommons.org/licenses/odbl/1.0/

Open Geospatial Consortium. (2006). *OpenGIS Web Map Service (WMS) implementation specification* (Versión 1.3.0; OGC 06-042). https://www.ogc.org/standards/

Open Geospatial Consortium. (2019). *OGC API – Features – Part 1: Core* (OGC 17-069r3). https://www.ogc.org/standards/

Open Source Initiative. (s. f.). *The Open Source Definition*. https://opensource.org/osd

OpenStreetMap Foundation. (s. f.). *Licence and legal FAQ*. https://osmfoundation.org/wiki/Licence_and_Legal_FAQ

Participedia. (s. f.). *Mapatón CDMX* [Caso]. https://participedia.net/case/12981

Santos, M. (1996). *A natureza do espaço: Técnica e tempo, razão e emoção*. Editora Hucitec.

Smith, N. (1996). *The new urban frontier: Gentrification and the revanchist city*. Routledge.

Soja, E. W. (1996). *Thirdspace: Journeys to Los Angeles and other real-and-imagined places*. Blackwell.

Tuan, Y.-F. (1974). *Topophilia: A study of environmental perception, attitudes, and values*. Prentice-Hall.

Tuan, Y.-F. (1977). *Space and place: The perspective of experience*. University of Minnesota Press.

Zuboff, S. (2019). *The age of surveillance capitalism: The fight for a human future at the new frontier of power*. PublicAffairs.
