<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="author" content="Juan Antonio Pulido Correa">
  <meta name="description" content="Registro Histórico y Conceptual del Espacio Geográfico Digital y la GeoIA: Genealogía, Ontología Híbrida y Gobernanza Algorítmica">
  <title>Registro Histórico y Conceptual del Espacio Geográfico Digital y la GeoIA</title>
  <style>
    :root {
      --bg-primary: #0f1115;
      --bg-secondary: #161920;
      --bg-tertiary: #1e222b;
      --text-primary: #e6e8ec;
      --text-secondary: #a0a6b5;
      --accent: #4f8cff;
      --accent-subtle: rgba(79, 140, 255, 0.12);
      --border: #2a2f3c;
      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      --font-serif: "Georgia", "Times New Roman", serif;
      --font-mono: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: var(--font-sans);
      line-height: 1.75;
      font-size: 16px;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
      background-color: var(--bg-secondary);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 3rem 3.5rem;
    }

    header.doc-header {
      border-bottom: 2px solid var(--border);
      padding-bottom: 2rem;
      margin-bottom: 2.5rem;
    }

    .badge {
      display: inline-block;
      background-color: var(--accent-subtle);
      color: var(--accent);
      font-family: var(--font-mono);
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      padding: 0.25rem 0.65rem;
      border-radius: 4px;
      margin-bottom: 1rem;
    }

    h1 {
      font-size: 1.95rem;
      line-height: 1.25;
      font-weight: 700;
      color: #ffffff;
      margin-bottom: 0.75rem;
      letter-spacing: -0.01em;
    }

    .subtitle {
      font-family: var(--font-serif);
      font-style: italic;
      font-size: 1.15rem;
      color: var(--text-secondary);
      margin-bottom: 1.25rem;
    }

    .credits {
      background-color: var(--bg-tertiary);
      border-left: 3px solid var(--accent);
      padding: 0.85rem 1.2rem;
      font-size: 0.92rem;
      color: var(--text-secondary);
    }

    .credits strong {
      color: var(--text-primary);
    }

    nav.toc {
      background-color: var(--bg-primary);
      border: 1px solid var(--border);
      padding: 1.25rem 1.5rem;
      border-radius: 4px;
      margin-bottom: 2.5rem;
    }

    nav.toc h2 {
      font-size: 0.9rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-secondary);
      border: none;
      margin: 0 0 0.75rem 0;
      padding: 0;
    }

    nav.toc ul {
      list-style: none;
      margin: 0;
      padding: 0;
    }

    nav.toc li {
      margin-bottom: 0.35rem;
      font-size: 0.95rem;
    }

    nav.toc a {
      color: var(--accent);
      text-decoration: none;
    }

    nav.toc a:hover {
      text-decoration: underline;
    }

    section {
      margin-bottom: 3rem;
    }

    h2 {
      font-size: 1.4rem;
      color: #ffffff;
      border-bottom: 1px solid var(--border);
      padding-bottom: 0.5rem;
      margin-bottom: 1.25rem;
      margin-top: 2rem;
    }

    h3 {
      font-size: 1.12rem;
      color: var(--accent);
      margin-top: 1.75rem;
      margin-bottom: 0.75rem;
    }

    p {
      margin-bottom: 1.15rem;
      text-align: justify;
    }

    ul, ol {
      margin: 1rem 0 1.25rem 1.5rem;
    }

    li {
      margin-bottom: 0.65rem;
    }

    li strong {
      color: #ffffff;
    }

    pre.diagram {
      background-color: var(--bg-primary);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 1.25rem;
      overflow-x: auto;
      font-family: var(--font-mono);
      font-size: 0.82rem;
      line-height: 1.45;
      color: #c9d1d9;
      margin: 1.5rem 0;
    }

    .table-wrapper {
      overflow-x: auto;
      margin: 1.5rem 0;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
      text-align: left;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 0.85rem;
      vertical-align: top;
    }

    th {
      background-color: var(--bg-tertiary);
      color: #ffffff;
      font-weight: 600;
    }

    tr:nth-child(even) td {
      background-color: rgba(255, 255, 255, 0.015);
    }

    ul.bibliography {
      list-style: none;
      margin-left: 0;
      padding-left: 0;
    }

    ul.bibliography li {
      padding-left: 2rem;
      text-indent: -2rem;
      margin-bottom: 0.75rem;
      font-size: 0.93rem;
      color: var(--text-secondary);
    }

    footer.doc-footer {
      border-top: 1px solid var(--border);
      padding-top: 1.5rem;
      margin-top: 3rem;
      font-size: 0.85rem;
      color: var(--text-secondary);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 1rem;
    }

    footer.doc-footer a {
      color: var(--accent);
      text-decoration: none;
    }

    @media (max-width: 768px) {
      .container {
        padding: 1.5rem 1.25rem;
      }
      h1 {
        font-size: 1.5rem;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="doc-header">
      <span class="badge">Repositorio Epistemológico · Geografía Crítica &amp; Cibergeografía</span>
      <h1>REGISTRO HISTÓRICO Y CONCEPTUAL DEL ESPACIO GEOGRÁFICO DIGITAL Y LA GEOIA: GENEALOGÍA, ONTOLOGÍA HÍBRIDA Y GOBERNANZA ALGORÍTMICA</h1>
      <p class="subtitle">Tratado de sistematización teórica, materialismo geográfico y crítica de la razón algorítmica territorial</p>
      <div class="credits">
        <strong>Autoría y dirección de investigación:</strong> Juan Antonio Pulido Correa &nbsp;|&nbsp;
        <strong>Colaboración técnica y estructuración:</strong> Modelos de Inteligencia Artificial (Gemini)
      </div>
    </header>

    <nav class="toc" aria-label="Índice del documento">
      <h2>Estructura del Registro</h2>
      <ul>
        <li><a href="#seccion-1">1. Nota de alcance y propósito de registro</a></li>
        <li><a href="#seccion-2">2. Genealogía y antecedentes histórico-epistemológicos del espacio geográfico digital</a></li>
        <li><a href="#seccion-3">3. Definición contemporánea del espacio geográfico digital (Ontología del espacio híbrido)</a></li>
        <li><a href="#seccion-4">4. Reflexiones sobre la GeoIA (Inteligencia Artificial Geoespacial) y los Modelos de Mundo</a></li>
        <li><a href="#seccion-5">5. Matriz de síntesis cronológica del concepto</a></li>
        <li><a href="#seccion-6">6. Fuentes consultadas y aparato bibliográfico</a></li>
      </ul>
    </nav>

    <main>
      <section id="seccion-1">
        <h2>1. NOTA DE ALCANCE Y PROPÓSITO DE REGISTRO</h2>
        <p>El presente documento constituye un registro histórico-epistemológico sistemático orientado a examinar el surgimiento, la evolución material y la reformulación ontológica contemporánea del concepto de &laquo;espacio geográfico digital&raquo;. Redactado en el marco de una investigación personal independiente y continua encabezada por el autor <strong>Juan Antonio Pulido Correa</strong> en coautoría colaborativa con modelos avanzados de inteligencia artificial (específicamente <strong>Gemini</strong>), este cuerpo analítico no persigue fines normativos, comerciales, operacionales ni prescriptivos dentro de la industria del software o la planificación tecnocrática. Su función radica estrictamente en documentar, clarificar y categorizar críticamente las coordenadas teóricas mediante las cuales la disciplina geográfica y sus campos limítrofes han interpretado la mediación técnica del espacio.</p>
        <p>En el plano metodológico, esta coautoría humano-IA tiene como propósito deliberado evidenciar y registrar cómo la interacción sinérgica entre la conducción intelectual humana y las capacidades analítico-computacionales de los modelos de lenguaje puede potenciar la recopilación exhaustiva, la estructuración relacional y la síntesis de densos corpus histórico-epistemológicos. Bajo una estricta supervisión conceptual, validación crítica de fuentes y directriz teórica por parte del autor humano, el modelo opera como un dispositivo de aceleración y articulación taxonómica, salvaguardando en todo momento el rigor epistemológico y el posicionamiento crítico de la investigación.</p>
        <p>La investigación adopta una perspectiva teórica anclada en la geografía crítica radical, la economía política de la información y la epistemología histórica de las ciencias espaciales. En este sentido, se propone deconstruir el espacio geográfico digital no como un subproducto técnico neutral o un éter incorpóreo, sino como un ensamblaje sociotécnico estructurado por relaciones de poder, fricciones materiales, lógicas de acumulación de capital y regímenes emergentes de gobernanza algorítmica.</p>
      </section>

      <section id="seccion-2">
        <h2>2. GENEALOGÍA Y ANTECEDENTES HISTÓRICO-EPISTEMOLÓGICOS DEL ESPACIO GEOGRÁFICO DIGITAL</h2>

        <h3>2.1 La Revolución Cuantitativa y el nacimiento de los SIG (1950–1980)</h3>
        <p>La génesis epistemológica de la digitalización espacial remite a la profunda reconfiguración disciplinar operada por la Revolución Cuantitativa a mediados del siglo XX. En abierta ruptura con la tradición regional historicista y descriptiva de raigambre vidaliana o hartshorniana, autores como Fred K. Schaefer impulsaron la concepción de la geografía como una ciencia nomotética abocada a la formulación de leyes espaciales abstractas. La noción del espacio isotrópico, formalizada geométricamente en las elaboraciones de William Bunge y Brian Berry, despojó al territorio de su espesor cualitativo e histórico para traducirlo en una superficie matemática de costos de transporte, gradientes de fricción y distribuciones puntuales susceptibles de cálculo estocástico.</p>
        <p>Esta abstracción posibilitó la convergencia entre modelización espacial y computación electrónica. En la década de 1960, Roger Tomlinson lideró el diseño y puesta en marcha del <em>Canada Geographic Information System</em> (CGIS), considerado el hito fundacional de los Sistemas de Información Geográfica (SIG). El CGIS inauguró la descomposición y recomposición computacional del espacio geográfico a través de capas temáticas superpuestas (<em>overlay mapping</em>), codificando el sustrato biofísico y socioeconómico en vectores y cuadrículas de almacenamiento binario. Esta operación técnica, funcional a las exigencias de gestión y explotación de recursos por parte del Estado moderno, fundó una ontología geométrica donde el espacio fue asimilado a una matriz ordenable, cuantificable y reproducible en arquitecturas computacionales cerradas.</p>

        <h3>2.2 El mito fundacional del &laquo;ciberespacio&raquo; inmaterial (1984–1999)</h3>
        <p>Hacia finales del siglo XX, la acelerada interconexión de redes informáticas dio origen a un imaginario tecnoutópico centrado en la supuesta evaporación de los constreñimientos geográficos. La formulación literaria de William Gibson en su novela <em>Neuromante</em> (1984), que definió el &laquo;ciberespacio&raquo; como una &laquo;alucinación consensual experimentada diariamente por millones de operadores legítimos&raquo;, catalizó lecturas teóricas que proclamaron la anulación radical de la distancia física. Tesis ensayísticas de corte neoliberal, como &laquo;la muerte de la distancia&raquo; enunciada por Frances Cairncross, pronosticaron la pérdida de relevancia de la localización territorial frente al dinamismo de las telecomunicaciones globales.</p>
        <p>En el campo disciplinar, este fenómeno obligó a una revisión epistemológica exhaustiva. Horacio Capel advirtió tempranamente sobre la necesidad de no desvincular las redes de telecomunicación de las estructuras urbanas históricas y los sistemas socioinstitucionales preexistentes. Por su parte, Manuel Castells teorizó el advenimiento de una morfología social hegemónica: la articulación del <em>espacio de los flujos</em> en contraposición al tradicional <em>espacio de los lugares</em>, argumentando que la lógica espacial dominante de la sociedad red tendía a subordinar la experiencia física situada al movimiento simultáneo de capitales, imágenes y comandos informacionales. En paralelo, Michael Batty introdujo la noción de &laquo;geografías virtuales&raquo;, explorando los primeros estadios de la simulación de formas urbanas complejas en entornos sintéticos, advirtiendo simultáneamente las complejas relaciones de duplicación y complementariedad entre los asentamientos físicos y sus proyecciones en pantalla.</p>

        <h3>2.3 La crítica de los SIG y el giro hacia la cibergeografía materialista (1995–2010)</h3>
        <p>La ilusión desmaterializadora del ciberespacio colapsó ante el advenimiento de la geografía crítica de la información. El punto de inflexión disciplinar quedó establecido por la publicación colectiva coordinada por John Pickles, <em>Ground Truth: The Social Implications of Geographic Information Systems</em> (1995), que desarticuló las pretensiones de neutralidad de los SIG corporativos y estatales. Apoyándose en las premisas de J.B. Harley respecto a la naturaleza del mapa como proposición de poder y no como espejo verídico de la realidad, la corriente de los <em>SIG Críticos</em> denunció que el procesamiento digital del espacio actuaba como una tecnología de vigilancia, disciplinamiento social, especulación inmobiliaria y control militar.</p>
        <p>A comienzos del siglo XXI, Martin Dodge y Rob Kitchin institucionalizaron el proyecto de la &laquo;cibergeografía&raquo; a través de <em>Mapping Cyberspace</em> (2001). Mediante atlas analíticos y cartografías de la infraestructura de red, Kitchin y Dodge demostraron que internet distaba radicalmente de ser una nube informe o incorpórea; por el contrario, poseía una topología física indisociable del suelo: cables submarinos de fibra óptica que calcaban antiguas rutas del colonialismo transatlántico, conductos urbanos enterrados, estaciones de conmutación y centros de datos de altísima densidad energética.</p>
        <p>Desde América Latina y la geografía radical anglosajona, autores como Gustavo Buzai y Liliana López-Levi articularon marcos metodológicos para reinterpretar la relación entre territorialidad y medios telemáticos, denunciando las asimetrías de conectividad y la concentración de la producción de software en los centros hegemónicos. Simultáneamente, Stephen Graham y Simon Marvin conceptualizaron el &laquo;urbanismo fragmentado&raquo; (<em>Splintering Urbanism</em>, 2001), evidenciando cómo las redes digitales, lejos de democratizar universalmente el espacio urbano, producían enclaves hiperconectados y encapsulados para el capital transnacional, segregando activamente a las periferias marginales mediante bypasses infraestructurales.</p>
      </section>

      <section id="seccion-3">
        <h2>3. DEFINICIÓN CONTEMPORÁNEA DEL ESPACIO GEOGRÁFICO DIGITAL (ONTOLOGÍA DEL ESPACIO HÍBRIDO)</h2>

        <h3>3.1 El ensamblaje sociotécnico y la superación del binarismo físico/virtual</h3>
        <p>Superadas las nociones decimonónicas de separación dualista, la geografía crítica contemporánea rechaza categorizaciones como &laquo;mundo real&raquo; versus &laquo;mundo virtual&raquo; o &laquo;espacio físico&raquo; versus &laquo;espacio digital&raquo;. El espacio geográfico digital se define ontológicamente como un <strong>ensamblaje sociotécnico híbrido</strong> y una dimensión co-constitutiva del espacio geográfico <em>tout court</em>. Constituye una producción material, relacional e histórica originada en la interpenetración indisoluble entre la base biofísica del planeta, las redes infraestructurales de telecomunicación y cómputo, los flujos incesantes de código binario, los algoritmos de clasificación y las prácticas cotidianas de sujetos corporizados e históricamente situados.</p>
        <p>No se trata de una esfera paralela a la cual el individuo accede o de la cual se desconecta, sino de una capa técnica omnipresente que estructura, modula y condiciona de manera dialéctica la experiencia, la producción y la disputa por el territorio en todas sus escalas. La materialidad del espacio digital comprende tanto la huella geológica de la extracción de litio y tierras raras para hardware como la microfísica del movimiento humano canalizado por plataformas digitales de movilidad, consumo y habitar.</p>

        <h3>3.2 Categorías operativas contemporáneas</h3>
        <p>Para la articulación teórica y empírica de esta ontología híbrida, la investigación recurre a cuatro matrices analíticas nodales:</p>

        <pre class="diagram" role="img" aria-label="Diagrama conceptual del Espacio Híbrido Total">
                  ┌─────────────────────────────────────────────────────────┐
                  │                 ESPACIO HÍBRIDO TOTAL                   │
                  └───────────────────────────┬─────────────────────────────┘
                                              │
              ┌───────────────────────────────┴───────────────────────────────┐
              ▼                                                               ▼
┌───────────────────────────┐                                   ┌───────────────────────────┐
│     VERTICALIDADES        │                                   │       HORIZONTALIDADES    │
│  (Milton Santos, 1996)    │                                   │   (Espacio vivido local)  │
│  Flujos hegemónicos,      │                                   │   Cuerpo situado, suelo,  │
│  cómputo en la nube,      │                                   │   topofilia y resistencia │
│  plataformas globales     │                                   │   comunitaria cotidiana   │
└─────────────┬─────────────┘                                   └─────────────┬─────────────┘
              │                                                               │
              └───────────────────────────────┬───────────────────────────────┘
                                              │
                                              ▼
                             ┌─────────────────────────────────┐
                             │          CÓDIGO/ESPACIO         │
                             │     (Dodge &amp; Kitchin, 2011)     │
                             │  Coproducción indisociable de   │
                             │  infraestructura y funcionalidad│
                             └────────────────┬────────────────┘
                                              │
                                              ▼
                             ┌─────────────────────────────────┐
                             │      TRÍADA DE LEFEBVRE         │
                             │ Percepción / Concepción / Vida  │
                             │ mediadas por la gobernanza de   │
                             │ algoritmos y excedente espacial │
                             └─────────────────────────────────┘
        </pre>

        <ul>
          <li><strong>Código/espacio (<em>Code/Space</em>):</strong> Formulado por Martin Dodge y Rob Kitchin (2011), describe la condición ontológica en la que el software y la espacialidad humana se coproducen mutuamente al punto de que uno no puede existir sin el otro. A diferencia de un &laquo;espacio con código&raquo; (donde una falla de software no cancela la función material de la sala), en un <em>código/espacio</em> (como un aeropuerto, una central logística automatizada o un sistema semafórico algorítmico), si el código informático se interrumpe, la espacialidad colapsa y la función territorial deja de existir fácticamente.</li>
          <li><strong>Medio técnico-científico-informacional:</strong> Categoría acuñada por Milton Santos (1996) para dar cuenta del estadio contemporáneo del espacio geográfico. En este periodo, los objetos geográficos son concebidos simultáneamente como técnicos e informacionales. Santos articula la dialéctica entre las <em>verticalidades</em> (vectores de integración abstracta, global y desterritorializante impuestos por grandes corporaciones o plataformas tecnológicas) y las <em>horizontalidades</em> (el territorio de todos, la solidaridad cotidiana contigua y las prácticas de resistencia de las poblaciones locales frente al mandato del algoritmo corporativo).</li>
          <li><strong>Triangulación de la producción espacial lefebvriana:</strong> La reelaboración de la tríada de Henri Lefebvre (espacio percibido, concebido y vivido) permite descifrar las capas del espacio digital:
            <ol type="a">
              <li><strong>Espacio concebido algorítmicamente:</strong> La cartografía corporativa, el código fuente propietario y los modelos vectoriales que establecen el plano regulador del espacio informacional, esto es, la representación abstracta del espacio por parte de tecnócratas e ingenieros de software.</li>
              <li><strong>Espacio percibido:</strong> Las prácticas espaciales mediadas por pantallas, rutas optimizadas por GPS y flujos materiales organizados por el cálculo logístico en tiempo real.</li>
              <li><strong>Espacio vivido:</strong> Los espacios de representación donde el sujeto contemporáneo experimenta la alienación de la vigilancia algorítmica, pero también despliega tácticas cotidianas, afectividades híbridas y apropiaciones simbólicas que exceden la programación del software.</li>
            </ol>
          </li>
          <li><strong>Geografías sintéticas, trabajo invisible y excedente conductual espacial:</strong> Las plataformas contemporáneas no solo mapean el mundo, sino que generan geografías sintéticas (Antonello Romano), es decir, simulaciones espaciales probabilísticas que anticipan y provocan el movimiento humano. Esta arquitectura descansa sobre una vasta división internacional del trabajo constituida por trabajadores fantasma (<em>ghost workers</em>, Brandon Marc Finn): moderadores de contenido, anotadores de datos satelitales y clasificadores de imágenes en el Sur Global sometidos a precarización absoluta. Dicha maquinaria viabiliza lo que Shoshana Zuboff identifica como la extracción del excedente conductual: el rastreo exhaustivo de la localización, el ritmo de desplazamiento y la proxémica de los cuerpos con fines de monetización y modelado conductual dentro del capitalismo de vigilancia.</li>
        </ul>
      </section>

      <section id="seccion-4">
        <h2>4. REFLEXIONES SOBRE LA GEOIA (INTELIGENCIA ARTIFICIAL GEOESPACIAL) Y LOS MODELOS DE MUNDO</h2>

        <h3>4.1 Del mapeo descriptivo a la gobernanza anticipatoria y los Modelos de Mundo</h3>
        <p>La convergencia entre la inteligencia artificial y el análisis espacial ha provocado una mutación epistemológica cualitativa. Se ha transitado desde la cartografía representacional pasiva, aquella orientada a registrar <em>post hoc</em> lo ocurrido sobre la superficie terrestre, hacia una gobernanza territorial algorítmica y anticipatoria. Las arquitecturas de GeoIA (Geospatial Artificial Intelligence) acopladas a la sensorización pervasiva del Internet de las Cosas (IoT) ya no se limitan a describir la localización de los fenómenos, sino que operan mediante aprendizaje profundo (<em>deep learning</em>) para clasificar, simular y gobernar el espacio en tiempo real.</p>
        <p>En la frontera de esta técnica se sitúan los denominados World Models (Modelos de Mundo) aplicados a la geocomputación: sistemas de redes neuronales autorregresivas y generativas diseñados para internalizar la física, las dinámicas poblacionales y las variaciones climáticas del planeta. Estos modelos simulan escenarios territoriales prospectivos con el propósito de optimizar desde la dispersión de patrullas policiales predictivas hasta la canalización de inversiones inmobiliarias mediante análisis hedónicos automatizados. En este punto, la cartografía deja de ser una representación mimética de la superficie para erigirse en un motor cibernético directivo: una máquina de cálculo ontológico que produce la realidad espacial antes de que acontezca físicamente.</p>

        <h3>4.2 El mapa invisible y la reconfiguración perceptiva de la ciudad</h3>
        <p>La GeoIA opera fenomenológicamente como un &laquo;mapa invisible&raquo;. El usuario urbano contemporáneo ya no interactúa frontalmente con una proyección cartográfica estática de papel o un atlas topográfico, sino con interfaces dinámicas de baja fricción que filtran algorítmicamente el entorno en función de perfiles predictivos y subastas de visibilidad publicitaria en microsegundos.</p>
        <p>Esta mediación reconfigura de raíz la noción clásica de legibilidad urbana y los &laquo;mapas mentales&raquo; que Kevin Lynch sistematizó en la década de 1960. Los hitos, sendas, nodos, bordes y barrios lynchianos ya no se consolidan exclusivamente a través del recorrido corpóreo, la experiencia sensible y la sedimentación mnémica en el tejido físico. En su lugar, el algoritmo genera túneles perceptivos personalizados: la ruta más rápida calculada por un motor de ruteo minimiza la fricción espacial, elimina la contingencia y el encuentro imprevisto con la alteridad urbana, y reduce el territorio a un corredor optimizado de consumo y desplazamiento funcional. La ciudad percibida se vuelve fragmentaria, aséptica y atomizada según parámetros de conveniencia algorítmica.</p>

        <h3>4.3 Soberanía territorial de datos, gemelos digitales y despojo simbólico</h3>
        <p>El despliegue de los gemelos digitales territoriales (Digital Twins) agudiza asimetrías geoeconómicas estructurales. Se consolida una dinámica de extractivismo informacional donde los datos abiertos generados por agencias públicas, institutos estadísticos nacionales e infraestructuras urbanas estatales son absorbidos, procesados y privatizados por conglomerados tecnológicos transnacionales (las denominadas Big Tech globales).</p>
        <p>Este fenómeno deviene en una erosión crítica de la soberanía de los Estados-nación periféricos. Mientras las corporaciones construyen réplicas digitales hiperprecisas de los territorios para monetizar la gestión de servicios y predecir conductas colectivas, amplias regiones del Sur Global quedan relegadas a la categoría de &laquo;desiertos de datos&raquo; (<em>data voids</em>) o son representadas a través de &laquo;geografías falsas&raquo; distorsionadas por sesgos algorítmicos colonizantes. Simultáneamente, la conversión del topos en metadato propietario privatiza el archivo memorial de las comunidades: la toponimia vernácula, los relatos barriales, el patrimonio inmaterial y los conflictos socioespaciales históricos son omitidos de la cartografía algorítmica por carecer de valor transaccional, provocando un despojo de la memoria territorial colectiva.</p>

        <pre class="diagram" role="img" aria-label="Flujo extractivo de datos espaciales y despojo soberano">
       FLUJO EXTRACTIVO DE DATOS ESPACIALES Y DESPOJO SOBERANO

    Territorio Material Situado (Sur Global / Comunidades Locales)
               │
               ▼  [Extracción no remunerada de datos de movilidad,
               │   imágenes de calles y catastro público abierto]
               │
    Enclaves Corporativos de Cómputo (Big Tech / Nube Transnacional)
               │
               ▼  [Entrenamiento de GeoIA, Redes Convolucionales
               │   y Modelos de Mundo Propietarios]
               │
    Gemelo Digital Territorial y Gobernanza Algorítmica Anticipatoria
               │
               ▼  [Venta de servicios de optimización urbana a los
               │   propios Estados de donde se extrajo el dato primario]
               │
    Dependencia Tecnocrática, Desierto de Datos y Amnesia Simbólica
        </pre>

        <h3>4.4 Tensión epistemológica: Crítica materialista y poética del habitar</h3>
        <p>Frente a la hegemonía del tecnosolucionismo, se torna imperativo evitar una doble trampa epistemológica: por un lado, el determinismo técnico pesimista que concibe a la sociedad como un autómata impotente sometido a la computación planetaria; por el otro, el humanismo ingenuo que ignora la coerción material de los dispositivos digitales contemporáneos.</p>
        <p>La investigación postula la necesidad de articular dialécticamente la geografía crítica radical con la geografía humanista y fenomenológica (Alicia Lindón, Daniel Hiernaux, Yi-Fu Tuan). Es preciso denunciar las relaciones asimétricas de producción, el extractivismo infraestructural y los algoritmos securitarios que subyacen a la GeoIA, pero sin resignar el análisis de la resistencia microscópica: la persistencia del afecto territorial, la topofilia, el vagabundeo azaroso como desobediencia cibernética y la resignificación poética del habitar que los cuerpos despliegan diariamente para fracturar el orden unívoco del código.</p>
      </section>

      <section id="seccion-5">
        <h2>5. MATRIZ DE SÍNTESIS CRONOLÓGICA DEL CONCEPTO</h2>
        <div class="table-wrapper">
          <table>
            <thead>
              <tr>
                <th>Fase / periodo</th>
                <th>Denominación dominante</th>
                <th>Concepción ontológica</th>
                <th>Referentes clave</th>
                <th>Contradicción / crítica material</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td><strong>Fase I (1950–1980)</strong></td>
                <td>Espacio isotrópico / capas computacionales de información</td>
                <td>Espacio absoluto y relacional geométrico; sustrato material reducible a matrices binarias y leyes físico-matemáticas universales.</td>
                <td>Fred K. Schaefer, William Bunge, Brian Berry, Roger Tomlinson.</td>
                <td>Reduccionismo fisicalista; funcionalismo burocrático estatal y omisión de los antagonismos de clase y poder territorial.</td>
              </tr>
              <tr>
                <td><strong>Fase II (1984–1999)</strong></td>
                <td>Ciberespacio / geografía virtual / espacio de los flujos</td>
                <td>Espacio inmaterial, paralelo y desencarnado; mito de la anulación de la distancia física por las redes telemáticas globales.</td>
                <td>William Gibson, Frances Cairncross, Manuel Castells, Horacio Capel, Michael Batty.</td>
                <td>Fetichismo tecnológico; ocultamiento de las redes físicas de cableado y reproducción de desigualdades centro-periferia.</td>
              </tr>
              <tr>
                <td><strong>Fase III (1995–2010)</strong></td>
                <td>SIG críticos / cibergeografía materialista</td>
                <td>Ensamblaje técnico-político; el código y la red concebidos como infraestructuras territoriales físicas de poder y vigilancia.</td>
                <td>John Pickles, Martin Dodge, Rob Kitchin, Stephen Graham, Simon Marvin, Gustavo Buzai.</td>
                <td>Cooptación de los SIG por la tecnocracia de seguridad; inicio de la fragmentación urbana digital y asimetrías Norte-Sur.</td>
              </tr>
              <tr>
                <td><strong>Fase IV (2010–presente)</strong></td>
                <td>Código/Espacio / GeoIA y ensamblajes de gobernanza algorítmica</td>
                <td>Espacio híbrido indisoluble; gobernanza predictiva y producción automatizada del territorio mediante IA y modelos de mundo.</td>
                <td>Henri Lefebvre, Milton Santos, Martin Dodge, Rob Kitchin, Shoshana Zuboff, Brandon Marc Finn, Antonello Romano.</td>
                <td>Extractivismo masivo de datos espaciales, precarización del trabajo invisible (ghost work) y pérdida de la soberanía territorial.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>

      <section id="seccion-6">
        <h2>6. FUENTES CONSULTADAS Y APARATO BIBLIOGRÁFICO</h2>
        <ul class="bibliography">
          <li>Batty, M. (1997). The computable city. <em>International Planning Studies</em>, 2(2), 155–173.</li>
          <li>Berry, B. J. L. (1964). Approaches to regional analysis: A synthesis. <em>Annals of the Association of American Geographers</em>, 54(1), 2–11.</li>
          <li>Bunge, W. (1962). <em>Theoretical Geography</em>. C. W. K. Gleerup.</li>
          <li>Buzai, G. D. (2003). <em>Mapas Sociales Urbanos</em>. Lugar Editorial.</li>
          <li>Cairncross, F. (1997). <em>The Death of Distance: How the Communications Revolution Will Change Our Lives</em>. Harvard Business School Press.</li>
          <li>Capel, H. (1994). Las telecomunicaciones y el espacio geográfico. <em>Scripta Nova. Revista Electrónica de Geografía y Ciencias Sociales</em>, (en línea).</li>
          <li>Castells, M. (1996). <em>The Rise of the Network Society</em> (The Information Age: Economy, Society and Culture, Vol. I). Blackwell Publishers.</li>
          <li>Dodge, M., &amp; Kitchin, R. (2001). <em>Mapping Cyberspace</em>. Routledge.</li>
          <li>Dodge, M., &amp; Kitchin, R. (2011). <em>Code/Space: Software and Everyday Life</em>. The MIT Press.</li>
          <li>Finn, B. M. (2022). Labouring the automated city: Invisible work in the geospatial pipeline. <em>Urban Geography</em>, 43(8), 1189–1209.</li>
          <li>Gibson, W. (1984). <em>Neuromancer</em>. Ace Books.</li>
          <li>Graham, S., &amp; Marvin, S. (2001). <em>Splintering Urbanism: Networked Infrastructures, Technological Mobilities and the Urban Condition</em>. Routledge.</li>
          <li>Harley, J. B. (1989). Deconstructing the map. <em>Cartographica: The International Journal for Geographic Information and Geovisualization</em>, 26(2), 1–20.</li>
          <li>Harvey, D. (1989). <em>The Condition of Postmodernity: An Enquiry into the Origins of Cultural Change</em>. Blackwell.</li>
          <li>Lefebvre, H. (1974). <em>La production de l'espace</em>. Éditions Anthropos.</li>
          <li>Lindón, A., &amp; Hiernaux, D. (Eds.). (2006). <em>Tratado de Geografía Humana</em>. Anthropos / Universidad Autónoma Metropolitana.</li>
          <li>López-Levi, L. (2003). Espacio y ciberespacio: Ensayando una aproximación geográfica. <em>Revista Bibliográfica de Geografía y Ciencias Sociales</em>, 8(456).</li>
          <li>Lynch, K. (1960). <em>The Image of the City</em>. MIT Press.</li>
          <li>Massey, D. (2005). <em>For Space</em>. SAGE.</li>
          <li>Pickles, J. (Ed.). (1995). <em>Ground Truth: The Social Implications of Geographic Information Systems</em>. Guilford Press.</li>
          <li>Romano, A. (2020). <em>Geografie Sintetiche: Mappatura, algoritmi e produzione dello spazio urbano</em>. FrancoAngeli.</li>
          <li>Santos, M. (1996). <em>A Natureza do Espaço: Técnica e Tempo, Razão e Emoção</em>. Hucitec.</li>
          <li>Schaefer, F. K. (1953). Exceptionalism in geography: A methodological examination. <em>Annals of the Association of American Geographers</em>, 43(3), 226–249.</li>
          <li>Tomlinson, R. F. (1967). <em>An Introduction to the Geo-Information System of the Canada Land Inventory</em>. Department of Forestry and Rural Development.</li>
          <li>Tuan, Y.-F. (1977). <em>Space and Place: The Perspective of Experience</em>. University of Minnesota Press.</li>
          <li>Zuboff, S. (2019). <em>The Age of Surveillance Capitalism: The Fight for a Human Future at the New Frontier of Power</em>. PublicAffairs.</li>
        </ul>
      </section>
    </main>

    <footer class="doc-footer">
      <span>Registro histórico y conceptual · 2026</span>
      <a href="#seccion-1">Volver al inicio</a>
    </footer>
  </div>
</body>
</html>
