INFORME TÉCNICO DEL PROYECTO LIMPIA 3.0

Sistema inteligente de gestión de salas, clases y tareas de limpieza

Documento académico | 2 de diciembre de 2026




<img width="1280" height="315" alt="Logo_DuocUC svg" src="https://github.com/user-attachments/assets/62b6ba9d-60e8-4cfa-aee3-0d055697d757" />


1. Resumen ejecutivo

LimpIA 3.0 es la ampliación de un prototipo desarrollado en Python que permite administrar información de salas educativas, registrar clases, mantener estados declarados de sensores, gestionar tareas de limpieza y consultar información mediante un asistente basado en un modelo de lenguaje de Groq.

La versión analizada conserva la estructura funcional del proyecto original e incorpora extensiones orientadas a la rúbrica IE1–IE13: memoria conversacional persistente, carga de documentos para recuperación RAG, fragmentación documental, planificación basada en reglas, herramientas de consulta, trazabilidad mediante identificadores de ejecución y generación de entregables académicos en Word y PowerPoint.

El código fuente revisado contiene 2.295 líneas. Esta cifra describe el archivo entregado, no constituye por sí sola una medida de calidad ni demuestra que todas las funciones hayan sido validadas en ejecución.

2. Objetivo general

Desarrollar y ampliar un sistema de apoyo a la gestión de salas y limpieza que integre una interfaz web, almacenamiento de datos, recuperación de información documental y un asistente de IA, manteniendo supervisión humana sobre las operaciones que modifican registros.

3. Objetivos específicos

Centralizar el registro y consulta de clases, salas y tareas de limpieza.

Integrar un modelo de lenguaje mediante la API de Groq para responder consultas en español.

Combinar datos estructurados de SQLite con documentos institucionales recuperados mediante RAG.

Conservar contexto conversacional acotado por sesión.

Proponer planes de trabajo y habilitar consultas de solo lectura mediante herramientas.

Registrar métricas de rendimiento, eventos y trazas técnicas.

Generar reportes y documentación para apoyar la evaluación académica.

4. Arquitectura y tecnologías

Python: lenguaje principal y capa de lógica de negocio.

Gradio: interfaz web organizada en pestañas para dashboard, clases, sensores, tareas, asistente, calendario, reportes, observabilidad y extensiones.

SQLite: persistencia local de clases, sensores, tareas, eventos, métricas, evaluaciones, memoria, documentos, fragmentos, trazas y planes.

Groq API: servicio externo de inferencia utilizado por el chatbot. El código define el modelo openai/gpt-oss-120b y obtiene la clave desde la variable de entorno GROQ_API_KEY o mediante getpass.

RAG léxico: recuperación basada en coincidencia de términos, tanto para documentos de ejemplo como para fragmentos de archivos cargados.

ReportLab, python-docx y python-pptx: bibliotecas utilizadas para generar PDF, DOCX y PPTX cuando están instaladas.

5. Funcionalidades conservadas del proyecto original

Registro de clases con validación de campos y detección de conflictos de horario.

Consulta de clases y calendario semanal.

Registro y consulta de estados de sensores, identificados expresamente como simulados.

Creación, consulta y actualización de tareas de limpieza.

Dashboard con indicadores y actividad reciente.

Asistente conversacional conectado a Groq, con contexto de datos de SQLite y documentos.

Exportación de registros a CSV.

Observabilidad de consultas, latencia, errores, memoria estimada, evaluaciones y feedback humano.

Generación de informe técnico PDF con métricas, anomalías, recomendaciones, registros y gráficos cuando Matplotlib está disponible.

6. Mejoras incorporadas en LimpIA 3.0

6.1 Memoria conversacional: se agregan tablas memoria_conversacion e índices por sesión. El sistema recupera los últimos ocho mensajes para contexto y conserva hasta cuarenta mensajes por sesión. Se aplica una sustitución básica de patrones que parecen credenciales en el texto de la pregunta; esto no equivale a un sistema completo de prevención de filtraciones.

6.2 RAG documental: permite cargar archivos TXT, MD, CSV, PDF y DOCX. El texto se divide en fragmentos de aproximadamente 900 caracteres con solapamiento de 120 caracteres y se almacena en SQLite. Se calcula un hash SHA-256 para evitar indexar nuevamente el mismo contenido.

6.3 Recuperación de fragmentos: la búsqueda compara términos de la pregunta con palabras presentes en los fragmentos y ordena los resultados por coincidencias. No utiliza embeddings, búsqueda vectorial ni reranking semántico.

6.4 Planificación: planificar_solicitud genera una secuencia de pasos mediante reglas y registra el plan en SQLite. El plan es una propuesta y no ejecuta automáticamente cambios.

6.5 Herramientas: consultar_herramienta_agente permite consultar salas, clases y tareas en modo de solo lectura. Las modificaciones continúan realizándose mediante los formularios existentes.

6.6 Trazabilidad: cada consulta del chatbot recibe un UUID como Trace ID y registra etapas de inicio, recuperación/generación y cierre, junto con estado, duración y detalles. Es una trazabilidad local básica, no una plataforma distribuida de observabilidad.

6.7 Entregables: se incorporan generadores de documentos Word y presentaciones PowerPoint con descripción del proyecto, arquitectura, capacidades, límites y relación con la rúbrica.

7. Relación con los indicadores IE1–IE13

IE1 – Prompts: existe un prompt de sistema que define el rol de LimpIA, el idioma, el tono, el uso de datos y la prohibición de inventar registros. La configuración es manual; no se observa un gestor de versiones o experimentación sistemática de prompts.

IE2 – RAG: se recuperan documentos de ejemplo y archivos internos cargados por el usuario. La recuperación es léxica; no integra fuentes externas automáticas ni embeddings.

IE3 – Arquitectura: se integran interfaz Gradio, lógica Python, Groq, SQLite y recuperación documental en una aplicación monolítica.

IE4 – Justificación: el código y sus informes describen tecnologías y limitaciones. Para demostrar el indicador se recomienda complementar con una defensa de decisiones, alternativas consideradas y requisitos organizacionales.

IE5 – Agentes: el chatbot utiliza contexto y existen herramientas de consulta de solo lectura. No se observa un agente autónomo que seleccione dinámicamente herramientas y ejecute operaciones de escritura.

IE6 – Memoria: se almacena y recupera historial conversacional por identificador de sesión, con límites de retención.

IE7 – Planificación: se generan planes mediante reglas y se guardan en SQLite. No es planificación autónoma basada en razonamiento del LLM ni ejecución automática de cada paso.

IE8 – Documentación: existen reportes PDF, Word y PowerPoint, además de una matriz de evidencias. Deben añadirse capturas, resultados reales y explicación del flujo implementado.

IE9 – Observabilidad: se miden latencia, errores y memoria estimada; también hay evaluación por conceptos, consistencia textual aproximada y feedback humano.

IE10 – Trazabilidad: se registra un Trace ID por interacción y etapas principales. El nivel de detalle puede ampliarse para medir por separado recuperación, consulta SQLite y llamada a Groq.

IE11 – Seguridad: hay consultas SQL parametrizadas, manejo de API Key fuera del texto del prompt, validaciones y supervisión humana. No existe autenticación robusta, autorización por roles ni protección integral para producción.

IE12 – Mejora continua: se calculan anomalías y recomendaciones a partir de métricas. Para evidenciar mejora se requieren mediciones comparables antes y después de cada cambio.

IE13 – Fundamentación: existen pruebas de coincidencia de conceptos, feedback, eventos e informes. Se debe acompañar cada conclusión con ejemplos verificables y revisión humana.

8. Seguridad, privacidad y limitaciones

La aplicación utiliza share=True al iniciar Gradio, lo que puede crear un enlace compartible. No se recomienda utilizarlo con información personal, confidencial o institucional sin controles de acceso adecuados.

La base de datos se guarda en /content/limpia.db. En Google Colab, el almacenamiento local de la sesión puede perderse al finalizar o reiniciar el entorno; se recomienda implementar respaldos persistentes.

Los sensores son simulados y sus estados no constituyen mediciones físicas.

La recuperación RAG es léxica y depende de coincidencias de palabras; puede omitir documentos relevantes o recuperar fragmentos que coincidan superficialmente.

La métrica de precisión de pruebas representa coincidencia de conceptos esperados, no precisión semántica completa.

La consistencia se aproxima mediante similitud textual entre respuestas repetidas; no evalúa por sí sola la corrección factual.

La estimación de memoria depende del proceso y del entorno disponible.

El ocultamiento de secretos se basa en patrones de texto y no garantiza detectar todos los formatos de credenciales.

El código debe ejecutarse en el entorno objetivo para verificar compatibilidad de versiones, disponibilidad de dependencias, permisos, conectividad y funcionamiento de la API.

9. Plan de pruebas recomendado

Prueba funcional: registrar clases válidas y comprobar que se rechacen conflictos de horario.

Prueba de tareas: crear, consultar y cambiar el estado de una tarea; verificar el evento correspondiente.

Prueba de chatbot: realizar preguntas sobre clases, salas y protocolos; contrastar cada respuesta con los datos almacenados.

Prueba de memoria: mantener una conversación en una sesión y comprobar si el asistente utiliza correctamente el contexto anterior; abrir otra sesión y comprobar el aislamiento.

Prueba RAG: cargar un archivo de cada formato admitido, indexarlo y formular preguntas cuyas respuestas aparezcan explícitamente en el documento.

Prueba de duplicados: cargar dos veces el mismo contenido y verificar que el hash evite la indexación duplicada.

Prueba de planificación: ingresar solicitudes de limpieza, clases y consultas generales; comprobar que se genere un plan y que no se modifiquen datos automáticamente.

Prueba de herramientas: consultar salas, clases y tareas y verificar que las consultas no alteren registros.

Prueba de trazabilidad: realizar consultas correctas y fallidas; revisar que existan Trace ID, estados y etapas.

Prueba de exportación: generar CSV, PDF, DOCX y PPTX; abrir cada archivo y verificar su contenido.

Prueba de seguridad: confirmar que la clave no esté escrita directamente en el archivo, no compartir enlaces públicos con datos reales y probar entradas inválidas.

10. Resultados y evidencias

No se proporcionaron registros de una ejecución real de esta versión ni resultados medidos en el entorno de Google Colab. Por ello, este informe no asigna valores ficticios a latencia, tasa de error, precisión, satisfacción o memoria.

Para completar esta sección se deben ejecutar las pruebas propuestas, registrar fecha, entorno, versión de dependencias, cantidad de casos, resultados obtenidos y capturas de pantalla. Las métricas que entregue la aplicación deben identificarse como observaciones del prototipo y no como resultados universales.

11. Conclusiones

LimpIA 3.0 amplía el prototipo original mediante capacidades de memoria conversacional, recuperación documental desde archivos, planificación basada en reglas, consultas de herramientas, trazabilidad básica y generación de entregables. Estas mejoras ofrecen evidencia técnica relacionada con varios indicadores IE1–IE13.

El proyecto mantiene límites propios de un prototipo académico: sensores simulados, RAG léxico, planificación no autónoma, trazabilidad local y ausencia de autenticación robusta. Estas limitaciones deben comunicarse claramente durante la presentación.

La siguiente etapa recomendada es ejecutar pruebas reproducibles en Colab, revisar el funcionamiento de cada pestaña, completar evidencias y priorizar autenticación, respaldos y controles de acceso antes de utilizar datos reales.

12. Referencia de ejecución

Entorno previsto: Google Colab o entorno Python compatible.

Dependencias principales: gradio, requests; y, según las funciones utilizadas, psutil, matplotlib, reportlab, pypdf, python-docx y python-pptx.

Clave de Groq: configurar GROQ_API_KEY como variable de entorno o ingresarla mediante el mecanismo getpass incluido en el programa.

Base de datos: /content/limpia.db (ruta definida en el código fuente).
