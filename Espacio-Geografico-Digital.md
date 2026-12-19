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
          <li><strong>Código/espacio (<em>Code/Space</em>):</strong> Formulado por Martin Dodge y Rob Kitchin (2011), describe la condición ontológica en la que el software y la espacialidad humana se coproducen mutuamente al punto de que uno no puede existir sin el otro. A diferencia de un &laquo;espacio con código&raquo; (donde una falla de software no cancela la función material de la sala), en un <em>código/espacio</em> (como un aeropuerto, una central logística automatizada o un sistema semafórico algorítmico), si el código informático se interrumpe, la espacialidad c
