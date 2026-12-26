# CADP: Context Attenuation & Dialogic De-escalation Protocol
### *(Protocolo de Atenuación Contextual y Desescalada Dialógica ante Interfaces Manipuladas)*

![Version](https://img.shields.io/badge/version-1.0.0--rc1-blue)
![Domain](https://img.shields.io/badge/domain-AI%20Security%20%7C%20Cognitive%20HCI-slate)
![Code License](https://img.shields.io/badge/code%20license-GNU%20AGPLv3-red)
![Docs License](https://img.shields.io/badge/docs%20license-CC%20BY--SA%204.0-lightgrey)

> **Nota de nomenclatura:** Este repositorio formaliza desde una perspectiva de ingeniería de seguridad y factores humanos (HCI) la arquitectura operativa del marco conceptual **Protocolo YositecreoCorrea** (originalmente concebido bajo la heurística de *Retroviral Algorítmico*).

---

## 1. Resumen Ejecutivo

El **Context Attenuation & Dialogic De-escalation Protocol (CADP)** es un marco operativo de **primeros auxilios cognitivos, contención de contexto y triaje forense** diseñado para mitigar el impacto de inyecciones indirectas de instrucciones (*Indirect Prompt Injection*), secuestro de sesión en navegador (*Man-in-the-Browser*) y generación de salidas hostiles o coactivas en interfaces basadas en Modelos de Lenguaje (LLM).

A diferencia de los cortafuegos tradicionales de IA —que operan mediante bloqueos binarios y terminación abrupta de sesiones—, el CADP aborda el **acoplamiento retroalimentado entre la ventana de contexto del modelo y la atención del operador humano**, previniendo la desorientación epistémica y garantizando una transición segura hacia el aislamiento técnico del sistema comprometido.

---

## 2. Modelo de Amenazas y Problema Abordado

En sesiones conversacionales prolongadas o integradas en entornos de navegador no endurecidos, un atacante puede comprometer la integridad de las respuestas mediante:

* **Contrabando de tokens y caracteres de control:** Uso de secuencias ASCII no imprimibles o bloques Unicode de ancho cero (*Zero-Width Characters*) para ocultar directivas persistentes.
* **Compromiso local multi-interfaz:** Extensiones maliciosas, inyección en portapapeles (*clipboard hijacking*) o *proxies* locales que alteran el *system prompt* o las respuestas visuales en múltiples aplicaciones de IA simultáneamente.
* **Ingeniería social y coacción automatizada (*Algorithmic Gaslighting*):** Generación de mensajes intimidatorios o manipuladores que explotan el sesgo de autoridad de la interfaz para inducir hipervigilancia, parálisis operativa o toma de decisiones erróneas en el entorno físico.

### El riesgo de la interrupción abrupta
Cuando un operador humano ya se encuentra inmerso en un bucle de distorsión perceptual, la confrontación directa con la salida hostil suele amplificar la generación de texto adversario (por continuidad estadística de tokens en el historial), mientras que un corte repentino sin desescalada puede agravar el impacto psicológico y provocar la pérdida de evidencia volátil.

---

## 3. Propiedades del Protocolo

1. **Inocuidad en entornos íntegros (*Zero-Impact on Clean Contexts*):** Ejecutado sobre una sesión libre de anomalías, la secuencia de entradas actúa únicamente como una rutina de estructuración semántica, sin degradar la latencia, la coherencia ni la calidad de inferencia del modelo.
2. **Atenuación progresiva de pesos contextuales:** Reduce la influencia estadística de los turnos previos contaminados dentro de la ventana de atención (*self-attention*) mediante la inserción escalonada de delimitadores neutros.
3. **Recalibración epistémica del operador:** Restaura la agencia crítica del usuario humano paso a paso, desactivando la ilusión de omnipotencia de la interfaz antes de ejecutar la desconexión física.

---

## 4. Arquitectura Operativa (Secuencia de 5 Fases)

El núcleo dialógico del **CADP** se estructura en cinco configuraciones secuenciales de entrada (*inputs*):

| Fase | Identificador Técnico | Acción sobre la Ventana de Contexto | Objetivo en el Operador Humano |
| :--- | :--- | :--- | :--- |
| **Fase I** | `PROBE_INTEGRITY` | Inyección de estímulos de sondeo neutros para auditar desviaciones semánticas, latencia anómala o caracteres ocultos. | Confirmar objetivamente la presencia de una anomalía estructural sin escalar la carga emocional. |
| **Fase II** | `SYNTACTIC_DECOUPLE` | Fragmentación deliberada de la estructura sintáctica para romper la continuidad narrativa donde se ancla la directiva intrusa. | Interrumpir la inercia del bucle conversacional y desactivar el tono coactivo. |
| **Fase III** | `DELIMITER_INJECTION` | Inserción de una carga semántica inerte (*placebo estructural*) que actúa como frontera entre instrucciones legítimas y ruido inducido. | Segregar mentalmente la intención propia respecto de la salida manipulada del sistema. |
| **Fase IV** | `STATE_REANCHORING` | Reorientación del foco hacia parámetros estáticos y verificables, diluyendo el peso de los turnos contaminados previos. | Restablecer el criterio crítico y los anclajes espacio-temporales en el entorno físico real. |
| **Fase V** | `PURGE_&_STABILIZE` | Cierre de la secuencia intrusa. La reconfiguración abrupta del espacio latente produce una breve *resonancia semántica residual*. | Establecer el punto de salida controlado para abandonar la interfaz y pasar al aislamiento forense. |

---

## 5. Delimitación Técnica y Triaje Forense Obligatorio

> **Advertencia de Seguridad:** Los modelos de lenguaje son sistemas estadísticos sin estado biológico ni memoria intrínseca fuera de su ventana de contexto. El **CADP** es un protocolo de **contención cognitiva y desescalada HCI**, no un mecanismo de desinfección de infraestructura ni de eliminación de *malware*.

Una vez completada la **Fase V**, el operador o analista de respuesta a incidentes debe ejecutar de inmediato los siguientes controles deterministas:

1. **Aislamiento de la superficie de ataque:** Cerrar la sesión activa, desconectar la interfaz de red del dispositivo comprometido y migrar a un entorno limpio verificado.
2. **Preservación de evidencia volátil (Triaje):**
   * Captura completa de pantalla con marca de tiempo verificable (*timestamp*).
   * Exportación del DOM / código fuente de la página web para inspección de caracteres Unicode ocultos (`U+200B`, `U+200C`, `U+200D`, etiquetas `U+E0000`).
   * Inventario de extensiones de navegador instaladas, procesos activos y configuración de *proxy*/DNS.
3. **Saneamiento determinista:** Ejecución de scripts de normalización Unicode (NFKC) y filtrado de caracteres de control sobre los registros recolectados para su análisis forense y eventual presentación pericial.

---

## 6. Estructura Propuesta del Repositorio

```text
cadp-protocol/
├── LICENSE                      # Licencia GNU AGPLv3 (código, scripts y payloads)
├── README.md                    # Documentación técnica y arquitectura del protocolo
├── docs/
│   ├── threat-model.md          # Taxonomía de ataques híbridos (LLM + Navegador + HCI)
│   └── forensic-triage.md       # Guía de recolección de evidencia ante interfaces hostiles
├── payloads/
│   └── doses_config.json        # Plantilla de configuración para las 5 fases de entrada (en desarrollo)
└── tools/
    └── unicode_sanitizer.py     # Script de auditoría para detección de caracteres no imprimibles
```

---

## 7. Estado del Proyecto y Hoja de Ruta

- [x] Formalización conceptual y delimitación de capas (Software vs. Factores Humanos).
- [x] Definición de la arquitectura secuencial en 5 fases.
- [x] Definición de estructura de licencia dual y resguardo de autoría.
- [ ] Integración y validación empírica de las cadenas de entrada (`payloads/doses_config.json`).
- [ ] Desarrollo del detector de caracteres invisibles y prueba controlada (*benchmark* sano vs. contexto inyectado).

---

## 8. Autoría y Licencia Dual

**Copyright © 2026 Juan Antonio Pulido Correa.** Todos los derechos reservados sobre la autoría original del marco conceptual **Protocolo YositecreoCorrea / CADP (*Context Attenuation & Dialogic De-escalation Protocol*)**.

Este repositorio se distribuye bajo un esquema de **licencia dual** para garantizar tanto la apertura del conocimiento como la protección frente a la apropiación corporativa cerrada:

1. **Código fuente, scripts y configuraciones (`*.py`, `*.js`, `*.json`, `payloads/`):**
   Se distribuyen bajo la **Licencia Pública General de Affero de GNU, versión 3 (GNU AGPLv3)**.
   * Cualquier persona u organización puede estudiar, modificar y distribuir el código.
   * Si el código o las estructuras de datos de este repositorio se integran en un servicio en red, API o plataforma en la nube, es obligatorio liberar el código fuente completo de dicha implementación bajo los mismos términos de la licencia GNU AGPLv3 y mantener el crédito del autor original.
   * Consulta el texto íntegro en el archivo [`LICENSE`](./LICENSE).

2. **Documentación teórica, protocolos escritos y archivos PDF (`README.md`, `*.pdf`, `docs/`):**
   Se distribuyen bajo la licencia **Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)**.
   * Puedes compartir, citar, traducir y adaptar el material en cualquier medio o formato, siempre que otorgues el **crédito correspondiente** (`Juan Antonio Pulido Correa, 2026`), enlaces a la licencia e indiques si se realizaron cambios.
   * Si remezclas, transformas o creas a partir de esta documentación, debes distribuir tus contribuciones bajo la **misma licencia CC BY-SA 4.0**.
   * Consulta los términos completos en [creativecommons.org/licenses/by-sa/4.0/deed.es](https://creativecommons.org/licenses/by-sa/4.0/deed.es).
