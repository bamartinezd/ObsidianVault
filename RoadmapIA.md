# AI Engineering — Zero to Production

## Roadmap de transición desde Backend / .NET

**Perfil de partida:** Software Engineer con experiencia en backend, C#/.NET, Go, Python/ETL, bases de datos, arquitectura distribuida, cloud y observabilidad.
**Objetivo:** desarrollar capacidades demostrables para diseñar, construir, evaluar, desplegar y operar sistemas de inteligencia artificial en producción.

---

## 1. Resumen ejecutivo

La transición hacia AI Engineering no exige abandonar la ingeniería backend ni comenzar una carrera desde cero. La experiencia en APIs, sistemas distribuidos, procesamiento de datos, seguridad, resiliencia, arquitectura y operación de software constituye una base valiosa para construir productos de IA confiables.

La brecha principal consiste en ampliar esa base con conocimientos específicos de:

- Machine Learning, Deep Learning y fundamentos de LLMs.
- Ingeniería de datos para sistemas de IA.
- Retrieval-Augmented Generation (RAG).
- Aplicaciones con LLMs, workflows y agentes.
- Evaluación sistemática, seguridad y confiabilidad.
- Ingeniería de modelos e inferencia.
- Infraestructura, MLOps y operación de plataformas de IA.
- Arquitectura de sistemas empresariales basados en IA.

El objetivo no es acumular frameworks, sino aprender a seleccionar arquitecturas y tecnologías de acuerdo con los requisitos funcionales y no funcionales de cada problema.

### 1.1 Roles objetivo

| Rol                                                 | ¿Que hace? (Según video)                                                                                                                                                                                                                              | Sueldo promedio                    | Enfoque                                                                                                                                                                            |
| :-------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Backend / Platform Engineer (AI Products)           | APIs, integración de modelos, datos, colas, seguridad, latencia y observabilidad                                                                                                                                                                      |                                    |                                                                                                                                                                                    |
| AI Engineer / AI Agent Engineer Applied AI Engineer | Construye aplicaciones con IA, conectamodelos a datos empresariales, evalua y asegura que las salidas sean confiables y precisas; en el caso de agentes, construye agentes que usan herramientas, toman desiciones y ejecutan flujos de varios pasos. | $151.000 USD/Yr - $12583 USD/Month | **Applied AI Engineer**: RAG, workflows, agentes, herramientas, evaluacion y optimización. **LLM Engineer** Integración, contexto, recuperación, inferencia y optimización de LLMs |
| AI Platform Engineer                                | Infraestructura, gateways, serving, evaluación, observabilidad y plataformas multi-tenant                                                                                                                                                             |                                    |                                                                                                                                                                                    |
| AI Systems Architect                                | Diseño de plataformas y sistemas empresariales de IA                                                                                                                                                                                                  |                                    |                                                                                                                                                                                    |
| ML Engineer                                         | Entrenamiento, adaptación, despliegue y evaluación de modelos ML                                                                                                                                                                                      |                                    |                                                                                                                                                                                    |
| Research Scientist / Deep Learning Researcher       | Investigación y desarrollo de modelos                                                                                                                                                                                                                 |                                    |                                                                                                                                                                                    |
|                                                     |                                                                                                                                                                                                                                                       |                                    |                                                                                                                                                                                    |

### 1.2 Estrategia de posicionamiento

Una narrativa profesional posible:

> Software Engineer with extensive backend and distributed systems experience, specializing in production-grade AI systems.

La experiencia total en ingeniería de software debe distinguirse de la experiencia específica construyendo y operando sistemas de IA. No se deben atribuir años de experiencia productiva con LLMs, RAG o agentes que no puedan demostrarse.

### 1.3 Qué permanece y qué se incorpora

**Fundamentos que permanecen:**

- Algoritmos y estructuras de datos.
- Patrones de diseño, SOLID, Clean Code y testing.
- DDD, arquitectura limpia y hexagonal.
- Monolitos modulares, microservicios y arquitecturas orientadas a eventos.
- APIs, bases de datos, concurrencia y procesamiento asíncrono.
- Seguridad, resiliencia, observabilidad y operación.

**Capacidades que se incorporan:**

- Modelos no deterministas y gestión de contexto.
- Embeddings, recuperación y búsqueda semántica.
- RAG, tool calling y agentes.
- Evaluación probabilística y datasets de prueba.
- Guardrails, seguridad específica de LLMs y gobernanza.
- Inferencia, serving, costos y rendimiento de modelos.
- MLOps y operación de sistemas de IA.

---

## 2. Roadmap de aprendizaje

La siguiente secuencia representa una ruta intensiva de aproximadamente **22 semanas**. Es una planificación orientativa, no una promesa de dominio profesional. A tiempo parcial, es razonable contemplar **6 a 9 meses** para construir una base sólida y un portafolio demostrable.

| Fase | Área | Duración orientativa |
| :--- | :--- | :--- |
| 0 | AI, Machine Learning & Deep Learning Fundamentals | 3 semanas |
| 1 | Python & AI Development Foundations | 3 semanas |
| 2 | LLM Engineering | 3 semanas |
| 3 | AI Data Engineering & Retrieval-Augmented Generation | 4 semanas |
| 4 | AI Application & Agent Engineering | 3 semanas |
| 5 | Evaluation, Testing, Security & Reliability | 3 semanas |
| 6 | Model Engineering & Inference | 3 semanas |
| 7 | AI Infrastructure, Cloud & MLOps | 3 semanas |

Las áreas de arquitectura empresarial, seguridad, multimodalidad y optimización deben estudiarse transversalmente y profundizarse según el proyecto y el rol objetivo.

---

## Fase 0 — AI, Machine Learning & Deep Learning Fundamentals

**Duración orientativa:** 3 semanas

**Objetivo:** comprender los fundamentos matemáticos y conceptuales que explican cómo se entrenan, representan, evalúan y utilizan los modelos.

### 0.1 Artificial Intelligence Fundamentals
- Artificial Intelligence vs. Machine Learning vs. Deep Learning.
- AI basada en reglas y enfoques estadísticos.
- Modelos predictivos y generativos.
- Capacidades, limitaciones y casos de uso.
- Sistemas deterministas frente a sistemas probabilísticos.

### 0.2 Mathematics & Statistics
- Álgebra lineal: vectores, matrices, producto punto y normas.
- Distancias y similitud: Euclidean Distance, Cosine Similarity.
- Probabilidad y distribuciones.
- Estadística descriptiva e inferencial.
- Teorema de Bayes.
- Correlación y causalidad.
- Conceptos básicos de optimización y gradientes.

### 0.3 Machine Learning
- Supervised Learning: Classification y Regression.
- Unsupervised Learning: Clustering y Dimensionality Reduction.
- Training, Validation y Test Sets.
- Feature Engineering.
- Overfitting y Underfitting.
- Bias-Variance Trade-off.
- Métricas: Accuracy, Precision, Recall, F1, ROC-AUC.
- Data Leakage y class imbalance.

### 0.4 Neural Networks & Deep Learning
- Perceptrons y redes neuronales.
- Funciones de activación.
- Forward Propagation y Backpropagation.
- Loss Functions.
- Gradient Descent y optimizadores.
- CNN, RNN y arquitecturas recurrentes.
- Conceptos generales de entrenamiento y generalización.

### 0.5 NLP, Transformers & LLMs
- Natural Language Processing.
- Tokenization y vocabularios.
- Word Embeddings y contextual embeddings.
- Attention y Self-Attention.
- Arquitectura Transformer: encoder, decoder y encoder-decoder.
- Positional Encoding.
- Pretraining y fine-tuning.
- Inference y generación autoregresiva.
- Context Windows y limitaciones de los modelos.

**Entregable práctico:** notebook que compare modelos sencillos de clasificación o regresión, documente el dataset, el proceso de entrenamiento, las métricas y los errores. Complementarlo con una explicación visual y conceptual de embeddings y atención.

**Criterio de salida:** explicar con claridad entrenamiento frente a inferencia, overfitting, embeddings, similitud semántica, atención y las principales limitaciones de un LLM.

---

## Fase 1 — Python & AI Development Foundations

**Duración orientativa:** 3 semanas

**Objetivo:** adquirir fluidez práctica en Python y en las herramientas habituales del ecosistema de IA, manteniendo C#/.NET como plataforma complementaria.

### 1.1 Python para ingeniería
- Sintaxis, tipos, colecciones y estructuras de datos.
- Funciones, módulos y paquetes.
- Type hints y typing avanzado.
- Pydantic y validación de datos.
- Excepciones y gestión de recursos.
- Iterators, generators y decorators.
- AsyncIO, concurrencia y programación asíncrona.
- Gestión de dependencias y entornos virtuales.
- Packaging y estructura de proyectos.

### 1.2 Ecosistema de datos
- NumPy.
- Pandas.
- Serialización: JSON, CSV y Parquet.
- Procesamiento y transformación de datos.
- Lectura de archivos y formatos documentales.

### 1.3 Backend y calidad
- FastAPI.
- REST APIs.
- Pytest.
- Mocking y test fixtures.
- Logging y configuración.
- Dependency injection y separación de responsabilidades.
- Docker y ejecución local.

### 1.4 Integración con .NET
- Microsoft.Extensions.AI.
- Semantic Kernel.
- Integración mediante APIs y contratos independientes del proveedor.
- Structured Outputs y validación con tipos.
- Separación entre dominio, orquestación y proveedor de modelos.

**Entregable práctico:** servicio API en Python que procese entradas no estructuradas, invoque un modelo, valide una salida estructurada y registre latencia, errores y consumo. Crear un cliente o integración equivalente desde .NET.

**Criterio de salida:** construir, probar y desplegar localmente un servicio Python mantenible, tipado y asíncrono.

---

## Fase 2 — LLM Engineering

**Duración orientativa:** 3 semanas

**Objetivo:** dominar la interacción programática con modelos, controlando contexto, salidas, latencia, disponibilidad y costos.

### 2.1 Model APIs & Inference
- Model providers y APIs.
- Proprietary vs. Open-weight Models.
- Chat Completions y APIs de generación.
- Roles y mensajes.
- Streaming y respuestas incrementales.
- Parámetros de generación.
- Tokenización y conteo de tokens.
- Context windows y límites de salida.

### 2.2 Prompt Engineering
- System, Developer y User Instructions.
- Zero-shot y Few-shot prompting.
- Prompt templates.
- Delimitación y estructuración de contexto.
- Chain-of-thought: uso y limitaciones; no depender de razonamiento privado como mecanismo de verificación.
- Prompt injection como riesgo de seguridad.
- Versionado y experimentación de prompts.

### 2.3 Structured Outputs
- JSON Mode y Structured Outputs.
- JSON Schema.
- Function Calling / Tool Calling.
- Validación con Pydantic y tipos de .NET.
- Manejo de salidas inválidas, incompletas o incompatibles.

### 2.4 Context Engineering
- Context windows.
- Selección y priorización de información.
- Context assembly.
- Context compression.
- Conversational state y memoria.
- Gestión de historial.
- Separación entre instrucciones confiables y contenido externo.

### 2.5 Reliability, Routing & Cost
- Timeouts y cancellation.
- Retries con exponential backoff y jitter.
- Fallbacks.
- Rate limiting y quotas.
- Circuit breakers.
- Model routing.
- Semantic caching y caching de respuestas.
- Token budgets.
- Cost per request y cost per tenant.
- Latency y Time to First Token (TTFT).

**Stack sugerido:** APIs de OpenAI, Anthropic o Gemini; Python; Pydantic; Microsoft.Extensions.AI para integración .NET.

**Entregable práctico:** servicio de procesamiento de tickets o documentos que produzca JSON validado, aplique retries y fallbacks, registre tokens y latencia, y permita comparar al menos dos modelos.

**Criterio de salida:** explicar y medir las decisiones de selección de modelo, contexto, resiliencia, costo y latencia.

---

## Fase 3 — AI Data Engineering & Retrieval-Augmented Generation

**Duración orientativa:** 4 semanas

**Objetivo:** construir pipelines confiables de datos y sistemas de recuperación que proporcionen contexto pertinente, actualizado y autorizado a los modelos.

### 3.1 AI Data Engineering
- Data ingestion pipelines.
- ETL / ELT.
- Batch y streaming ingestion.
- Event-driven ingestion.
- Document parsing y extraction.
- OCR y procesamiento de documentos escaneados.
- Normalización y enriquecimiento de metadata.
- Deduplication.
- Data quality validation.
- Data lineage y provenance.
- Incremental processing e idempotencia.
- Document versioning y deletion.
- Reprocessing y dead-letter queues.
- Data privacy y retención.

### 3.2 Embeddings
- Representaciones vectoriales.
- Embedding models.
- Dimensionalidad.
- Similaridad semántica.
- Cosine Similarity, Dot Product y Euclidean Distance.
- Modelos especializados por idioma y dominio.
- Versionado de modelos de embeddings.
- Re-embedding y migraciones de índices.

### 3.3 Vector Databases & Search
- Índices vectoriales.
- Approximate Nearest Neighbors (ANN).
- HNSW y otros enfoques de indexación.
- PostgreSQL + pgvector.
- Qdrant.
- OpenSearch.
- Metadata filtering.
- Sparse retrieval y BM25.
- Dense retrieval.
- Hybrid search.
- Filtrado por tenant y permisos.

### 3.4 RAG Architectures
- RAG básico.
- Chunking por tamaño, estructura y semántica.
- Overlap y límites de fragmentos.
- Parent-child retrieval.
- Contextual retrieval.
- Query rewriting.
- Query expansion.
- Multi-query retrieval.
- Hybrid retrieval.
- Reranking con Cross-Encoders.
- Context assembly y compresión.
- Citations y provenance.
- Advanced RAG.

### 3.5 RAG Security & Evaluation
- ACL-aware retrieval.
- Autorización antes de recuperar información.
- Aislamiento multi-tenant.
- Document poisoning.
- Prompt injection indirecto en documentos.
- Retrieval Precision y Recall.
- Context Precision y Recall.
- Relevancia de resultados.
- Evaluación de citas y trazabilidad.

**Stack sugerido:** PostgreSQL + pgvector como primera opción; Qdrant u OpenSearch para comparar alternativas. Pipelines en Python y procesamiento asíncrono.

**Entregable práctico:** motor de consulta sobre una colección documental realista, con ingesta incremental e idempotente, búsqueda híbrida, reranking, citas verificables y filtrado por permisos. Comparar resultados con una línea base de búsqueda vectorial.

**Criterio de salida:** demostrar con un dataset de evaluación cuándo y cuánto mejora una estrategia de retrieval frente a otra.

---

## Fase 4 — AI Application & Agent Engineering

**Duración orientativa:** 3 semanas

**Objetivo:** diseñar aplicaciones que combinen modelos, workflows y herramientas externas sin introducir autonomía innecesaria ni perder control operativo.

### 4.1 LLM-powered Applications
- Separación entre dominio, orquestación y proveedor.
- Prompt orchestration.
- Model gateways.
- Estado conversacional.
- Streaming.
- Gestión de sesiones.
- Human-in-the-loop.

### 4.2 Workflows
- Deterministic workflows.
- LLM-powered workflows.
- Chains y pipelines.
- DAG y state machines.
- Routers y dispatchers.
- Parallelization.
- Evaluación y validación entre etapas.
- Compensación, retries y recuperación.

### 4.3 Tool Use & Function Calling
- Contratos de herramientas.
- Schemas y validación de argumentos.
- Autorización por herramienta.
- Idempotencia.
- Timeouts y límites de ejecución.
- Manejo de errores.
- Auditoría de acciones.
- Read-only vs. write operations.
- Aprobación humana para acciones sensibles.

### 4.4 Agent Architectures
- Agent loops.
- ReAct.
- Planning y execution.
- Tool-using agents.
- State management.
- Memory: tipos, alcance y persistencia.
- Límites de pasos, tokens, tiempo y presupuesto.
- Stop conditions.
- Agent observability.
- Failure recovery.

### 4.5 MCP & Interoperability
- Model Context Protocol.
- MCP clients y servers.
- Tools, resources y prompts.
- Autenticación y autorización.
- Límites de confianza.
- Exposición segura de herramientas.
- Versionado y compatibilidad.

### 4.6 Multi-Agent Systems
- Roles y especialización.
- Delegación y coordinación.
- Comunicación entre agentes.
- Shared state.
- Supervisión y límites.
- Costos y latencia de coordinación.
- Casos en los que un sistema multiagente no aporta valor.

**Stack sugerido:** LangGraph como framework principal de orquestación; comprender LlamaIndex y Semantic Kernel como alternativas según el caso. MCP para interoperabilidad.

**Entregable práctico:** agente acotado que consulte APIs y bases de datos internas. Las consultas de lectura estarán limitadas por permisos; las operaciones de escritura exigirán validación y aprobación explícita. Incluir límites de ejecución y auditoría.

**Ajuste de seguridad (MCP como superficie de ataque):** el agente debe operar contra un servidor MCP con permisos de solo lectura (por ejemplo, un service account de Kubernetes limitado a `get`, `list`, `watch`). Documentar un escenario de *prompt injection* indirecto en un documento recuperado que **no logre** escalar privilegios ni ejecutar escrituras. El entregable debe demostrar que el diseño de permisos, la validación de argumentos y la separación entre lectura y escritura contienen el fallo. Este ajuste convierte el entregable en una demostración de criterio de seguridad, no solo de funcionalidad.

**Criterio de salida:** justificar cuándo utilizar código determinista, workflow con LLM o agente, y demostrar controles de ejecución seguros.

---

## Fase 5 — Evaluation, Testing, Security & Reliability

**Duración orientativa:** 3 semanas

**Objetivo:** sustituir evaluaciones subjetivas por mediciones reproducibles de calidad, seguridad, rendimiento y costo, y usar esas mediciones para tomar decisiones de arquitectura y producto.

### 5.1 Evaluation Engineering
- Construcción de datasets representativos.
- Golden datasets.
- Casos borde y regresiones históricas.
- Human evaluation.
- Offline evaluation y online evaluation.
- A/B testing.
- Experiment tracking.
- Versionado de datasets, prompts y modelos.

### 5.2 Evaluation Metrics
- Correctness.
- Relevance.
- Faithfulness.
- Answer relevance.
- Context Precision y Recall.
- Retrieval Precision y Recall.
- Citation accuracy.
- Tool calling accuracy.
- Structured output validity.
- Latency y cost.
- Task completion rate.

### 5.3 Evaluation Methods
- Aserciones deterministas.
- Unit y integration tests.
- LLM-as-a-Judge.
- Calibración contra evaluaciones humanas.
- Pairwise comparison.
- Regression testing.
- Error analysis.
- Análisis de falsos positivos y falsos negativos.
- Evaluación de consistencia y variabilidad.

### 5.4 AI Security Engineering
- Threat modeling para aplicaciones LLM.
- Direct y indirect prompt injection.
- Data leakage y exfiltration.
- PII detection y minimization.
- RAG poisoning.
- ACL bypass.
- Tool abuse.
- Privilege escalation.
- Agent security.
- Output validation y sanitization.
- Secrets management.
- Supply-chain security de modelos, datasets y dependencias.
- Least privilege.
- Auditoría y trazabilidad.

### 5.5 Reliability & Guardrails
- Input validation.
- Output validation.
- Policy enforcement.
- Content filtering.
- Refusal handling.
- Rate limits y quotas.
- Timeout y cancellation.
- Fallback behavior.
- Human escalation.
- Incident analysis.

**Herramientas sugeridas:** Langfuse, Arize Phoenix, Promptfoo y Ragas. LangSmith puede evaluarse como alternativa de observabilidad y experimentación.

**Entregable práctico:** pipeline de CI que ejecute evaluaciones cada vez que cambie un prompt, modelo, dataset o estrategia de retrieval. Bloquear despliegues cuando la calidad caiga o el costo supere umbrales definidos.

**Ajuste: evals como herramienta de decisión de negocio.** Además del pipeline de CI, documentar un **caso de decisión** donde las evals cambiaron una decisión de arquitectura o producto. Ejemplo de estructura: "la búsqueda híbrida + reranking mejoró la precisión de recuperación en X%, pero el análisis de errores mostró que los fallos restantes se concentraban en consultas con jerga interna; eso justificó añadir un paso de expansión de consultas con un modelo ligero, que costó Y adicionales por consulta pero redujo las escalaciones humanas en Z%". El objetivo es demostrar que no solo se ejecutan evals, sino que se **gobiernan sistemas no deterministas con criterio de negocio**: qué medir, por qué medirlo y cómo la medición cambia una decisión.

**Criterio de salida:** identificar y clasificar fallos, medir regresiones, justificar con datos si una modificación mejora el sistema y explicar cómo esa medición informó una decisión de arquitectura o producto.

---

## Fase 6 — Model Engineering & Inference

**Duración orientativa:** 3 semanas

**Objetivo:** comprender y experimentar con modelos open-weight, su despliegue y sus restricciones de rendimiento e infraestructura.

### 6.1 Model Ecosystem
- Proprietary vs. open-weight models.
- Model cards y licencias.
- Hugging Face ecosystem.
- Selección por capacidad, costo, latencia y restricciones.
- Benchmarks y sus limitaciones.
- Model versioning.

### 6.2 Model Deployment & Serving
- Hosted inference APIs.
- Self-hosted inference.
- Ollama para experimentación local.
- vLLM.
- Hugging Face TGI.
- Inference servers.
- Model loading y serving.
- Concurrency y request batching.
- Streaming generation.

### 6.3 Hardware & Optimization
- CPU y GPU inference.
- GPU memory y VRAM.
- Quantization: INT8, INT4 y formatos relacionados.
- GGUF.
- KV Cache.
- Batching.
- Caching.
- Throughput y latency.
- Continuous batching.
- Speculative decoding: fundamentos.
- Trade-offs de calidad, memoria y rendimiento.

### 6.4 Model Adaptation
- Prompting vs. RAG vs. fine-tuning.
- Supervised fine-tuning.
- LoRA.
- QLoRA.
- Dataset preparation.
- Training y validation.
- Evaluación antes y después de adaptar un modelo.
- Riesgos de overfitting y degradación.

**Entregable práctico:** desplegar localmente al menos un modelo open-weight, exponerlo mediante una API y comparar latencia, throughput, consumo de memoria y calidad con una API gestionada.

**Criterio de salida:** justificar cuándo conviene consumir una API, desplegar un modelo propio o adaptar un modelo existente.

---

## Fase 7 — AI Infrastructure, Cloud & MLOps

**Duración orientativa:** 3 semanas

**Objetivo:** desplegar, escalar y operar sistemas de IA con prácticas de infraestructura, seguridad, observabilidad y gestión del ciclo de vida, aplicando el rigor de operación de sistemas distribuidos a las cargas de IA.

### 7.1 Cloud AI Services

**AWS:**
- Amazon Bedrock.
- ECS / EKS / Lambda.
- SQS y EventBridge.
- OpenSearch.
- Aurora PostgreSQL / pgvector.
- IAM y Secrets Manager.
- CloudWatch.

**Azure:**
- Azure OpenAI.
- Azure AI Search.
- Azure Container Apps / Functions.
- Azure Kubernetes Service.
- Entra ID.
- Key Vault.
- Azure Monitor.

Elegir una nube como plataforma principal. Aprender los equivalentes de la segunda sin intentar profundizar en ambas simultáneamente.

### 7.2 Infrastructure & Deployment
- Docker y container orchestration.
- Kubernetes: fundamentos y operación según necesidad.
- Terraform o AWS CDK.
- Network architecture.
- IAM y permisos de mínimo privilegio.
- Secrets management.
- CI/CD.
- Canary deployments.
- Blue-green deployments.
- Rollbacks.
- Environment configuration.

### 7.3 MLOps & Lifecycle Management
- Model registry.
- Model versioning.
- Prompt versioning.
- Dataset versioning.
- Experiment tracking.
- Deployment pipelines.
- Model evaluation gates.
- Model monitoring.
- Quality drift.
- Model rollback.
- Reproducibility.

### 7.4 AI Observability & Operations
- Distributed tracing.
- Traces y spans por etapa.
- Logging estructurado.
- Métricas de inferencia.
- TTFT y end-to-end latency.
- Tokens por petición.
- Cost per request y per tenant.
- Error rates.
- Retrieval metrics.
- Quality monitoring.
- Alerting.
- Incident response.
- Capacity planning.
- Load testing.

**Entregable práctico:** desplegar la plataforma del proyecto insignia en AWS o Azure con infraestructura reproducible, ingesta asíncrona, permisos de mínimo privilegio, CI/CD, trazas y panel de costos, latencia y errores.

**Ajuste: operación como ventaja consolidada.** El criterio de salida no debe ser solo "demostrar que el sistema puede desplegarse, monitorearse, escalarse y recuperarse", sino demostrar que las decisiones de operación reflejan experiencia previa operando sistemas distribuidos:
- Ingesta asíncrona que aísla picos de documentos de la latencia de inferencia síncrona.
- Políticas IAM granulares que restringen qué modelos y fuentes de datos puede consultar cada servicio.
- Trazabilidad de costo por tenant que permite atribuir gasto a unidades de negocio.
- Mecanismos de recuperación ante fallos y degradación controlada.

**Criterio de salida:** demostrar que el sistema puede desplegarse, monitorearse, escalarse y recuperarse de forma reproducible, y que las decisiones de operación reflejan experiencia previa operando sistemas distribuidos: aislamiento de ingesta y latencia, permisos granulares y atribución de costos por tenant.

---

## 3. Disciplinas transversales

Estas disciplinas no deben tratarse como fases aisladas: deben aparecer en las decisiones y entregables de todas las fases.

### 3.1 AI Systems Architecture

El objetivo es aprender a seleccionar arquitecturas en función de requisitos y trade-offs, no memorizar nombres de frameworks.

| Tipo de sistema | Arquitecturas y patrones relevantes |
| :--- | :--- |
| LLM Applications | Prompt orchestration, Model Gateway |
| RAG Systems | Two-stage retrieval, Hybrid Search, Reranking |
| AI Agents | ReAct, Tool Calling, State Machines |
| AI Workflows | DAG, Pipeline, Event-driven |
| AI Data Platforms | Batch ingestion, Streaming ingestion |
| Model Serving | Model Gateway, Inference Server |
| AI Platforms | Multi-tenant AI Platform, Model Registry |
| Evaluation Systems | Offline Evaluation, Online Evaluation |
| Multimodal Systems | Vision-Language, Audio Processing |

Para cada arquitectura, analizar:

- Functional requirements.
- Non-functional requirements.
- Consistency y correctness.
- Scalability y availability.
- Latency y throughput.
- Cost y resource utilization.
- Security y isolation.
- Observability.
- Failure handling y recovery.
- Operability y maintainability.

### 3.2 Multimodal AI Engineering

El roadmap no debe limitarse a texto. Muchas soluciones empresariales trabajan con documentos escaneados, imágenes, audio y video.

Temas que conviene conocer:

- Vision-Language Models (VLM).
- Image understanding.
- OCR y document understanding.
- Speech-to-Text.
- Text-to-Speech.
- Audio understanding.
- Video understanding.
- Multimodal embeddings.
- Multimodal RAG.

La profundidad dependerá del proyecto y del rol objetivo. Inicialmente basta con comprender las capacidades, limitaciones y arquitecturas de integración.

### 3.3 AI Security & Governance

La seguridad debe formar parte del diseño, no añadirse al final.

- Threat modeling.
- Data classification.
- Privacy y data minimization.
- Access control.
- Tenant isolation.
- Prompt injection.
- Model y data provenance.
- Audit logging.
- Human oversight.
- Retention y deletion policies.
- Supply-chain controls.
- Risk assessment.

Referencias para estudiar: OWASP Top 10 for LLM Applications, OWASP guidance for Agentic AI y documentación de seguridad de los proveedores de modelos.

---

## 4. Stack tecnológico recomendado

La estrategia es elegir una tecnología principal por dominio y conocer alternativas sin intentar dominarlas todas.

| Dominio | Tecnología principal sugerida | Alternativas a conocer |
| :--- | :--- | :--- |
| AI development | Python | C# |
| .NET AI integration | Microsoft.Extensions.AI | Semantic Kernel |
| LLM APIs | OpenAI API | Anthropic, Gemini |
| Validation | Pydantic | JSON Schema |
| Backend API | FastAPI | ASP.NET Core |
| AI orchestration | LangGraph | LlamaIndex |
| Vector database | PostgreSQL + pgvector | Qdrant |
| Search | OpenSearch | Elasticsearch |
| Model ecosystem | Hugging Face | ModelScope |
| Local model runtime | Ollama | llama.cpp |
| Model serving | vLLM | Hugging Face TGI |
| Evaluation | Promptfoo / Ragas | Frameworks propios |
| Observability | Langfuse | Arize Phoenix, LangSmith |
| Containers | Docker | Kubernetes |
| Cloud | AWS o Azure | La otra nube como equivalencia |
| IaC | Terraform | AWS CDK |
| CI/CD | GitHub Actions | GitLab CI |

**Regla:** no aprender todos los frameworks. Dominar una opción y comprender los criterios que justifican elegir otra.

---

## 5. Proyecto insignia: Enterprise AI Knowledge & Operations Platform

En lugar de crear numerosos proyectos tutoriales independientes, construir una plataforma que evolucione durante todo el roadmap.

### 5.1 Objetivo

Desarrollar una plataforma empresarial de conocimiento y automatización capaz de ingerir documentación, responder preguntas con fuentes verificables y ejecutar operaciones controladas mediante herramientas.

### 5.2 Componentes

| Componente | Capacidades demostradas |
| :--- | :--- |
| API Gateway | Authentication, authorization, rate limiting |
| Document Ingestion | ETL, OCR, parsing, event-driven processing |
| Knowledge Store | PostgreSQL, pgvector, metadata |
| Retrieval Engine | Hybrid search, reranking, ACL-aware retrieval |
| LLM Gateway | Model routing, fallbacks, token management |
| Agent Runtime | Tool calling, MCP, state management |
| Evaluation Engine | Evals, regression testing |
| Security Layer | Tenant isolation, least privilege, audit |
| Observability | Traces, metrics, cost monitoring |
| Infrastructure | Docker, Terraform, AWS/Azure |

### 5.3 Evolución incremental

1. Servicio básico de inferencia.
2. Ingesta y procesamiento documental.
3. RAG básico.
4. Búsqueda híbrida y reranking.
5. Evaluación automatizada.
6. Agentes y herramientas controladas.
7. Seguridad y aislamiento multi-tenant.
8. Despliegue cloud.
9. Observabilidad y optimización.
10. Pruebas de carga y documentación arquitectónica.

### 5.4 Evidencias que debe producir

- Repositorio limpio y reproducible.
- README con alcance y decisiones.
- Diagramas C4 y diagramas de secuencia.
- ADRs (Architecture Decision Records).
- Dataset de evaluación y metodología.
- Resultados comparativos de retrieval.
- Métricas reales de latencia y costos.
- Pruebas unitarias, integración y regresión.
- Threat model y controles de seguridad.
- Pipeline CI/CD.
- Instrucciones de despliegue.
- Demo funcional y casos de uso.

### 5.5 Métricas mínimas

Registrar, sin inventar ni extrapolar resultados:

- Número de documentos y chunks procesados.
- Tiempo de ingesta e indexación.
- Retrieval Precision / Recall.
- Calidad de respuestas y fidelidad de citas.
- Latencia p50 y p95.
- TTFT.
- Tokens de entrada y salida.
- Costo promedio por consulta.
- Tasa de errores.
- Tasa de éxito de herramientas.
- Resultados de pruebas de carga.
- Regresiones detectadas por el pipeline de evaluación.

---

## 6. Preparación para entrevistas técnicas

La preparación debe conectar experiencia previa demostrable con las nuevas capacidades de IA.

### 6.1 Experiencia en software vs. experiencia en IA

Distinguir claramente:

1. Años totales de ingeniería de software.
2. Experiencia real en backend, datos y sistemas distribuidos.
3. Tiempo específico construyendo sistemas con LLMs, RAG y agentes.
4. Qué proyectos fueron productivos, internos, experimentales o personales.

Estructura para explicar un proyecto:

- Problema y usuarios.
- Arquitectura general.
- Decisiones técnicas.
- Datos y modelos utilizados.
- Evaluación y métricas.
- Seguridad y operación.
- Trade-offs y aprendizajes.

No presentar laboratorios personales como sistemas productivos utilizados por clientes.

### 6.2 System Design para IA

Preparar diseños que cubran:

- Enterprise RAG.
- Document ingestion platform.
- LLM gateway.
- Agentic workflow.
- Multi-tenant AI platform.
- Model serving platform.
- Evaluation platform.

Para cada caso, explicar requisitos, componentes, flujos, persistencia, seguridad, fallos, escalabilidad, observabilidad y costos.

### 6.3 Preguntas técnicas que se deben poder responder

- ¿Cuándo elegir RAG frente a fine-tuning?
- ¿Cuándo usar búsqueda vectorial, BM25 o búsqueda híbrida?
- ¿Qué aporta un reranker?
- ¿Cómo medir la calidad de retrieval?
- ¿Cómo evitar que un usuario recupere documentos de otro tenant?
- ¿Cómo controlar prompt injection en documentos externos?
- ¿Cuándo usar un workflow determinista frente a un agente?
- ¿Cómo hacer idempotentes las herramientas?
- ¿Cómo evaluar una respuesta generada?
- ¿Cómo reducir latencia y costo?
- ¿Cuándo conviene un modelo open-weight?
- ¿Qué métricas observar en producción?
- ¿Cómo desplegar cambios de prompts y modelos sin introducir regresiones?
- ¿Cómo asegurar un servidor MCP y qué riesgos implica exponer herramientas a un agente?

### 6.4 Experiencia cloud

Separar explícitamente:

- Servicios operados en producción.
- Servicios utilizados en proyectos personales.
- Servicios estudiados conceptualmente.

Explicar por qué se elige una cola para desacoplar ingesta, cómo se gestionan permisos y secretos, y cómo se monitorean los procesos. Enfatizar las decisiones de operación que reflejan experiencia previa operando sistemas distribuidos: aislamiento de ingesta y latencia, permisos granulares y atribución de costos por tenant.

### 6.5 Comunicación técnica en inglés

Practicar explicaciones de arquitectura de tres minutos:

- Problem and constraints.
- Proposed architecture.
- Alternatives considered.
- Trade-offs.
- Risks and mitigations.
- Operational metrics.

Frases útiles:

- "Given the latency constraint, I propose..."
- "The main trade-off here is..."
- "We chose this approach because..."
- "The main failure mode is..."
- "I would validate this assumption by measuring..."

---

## 7. Estrategia de aprendizaje y priorización

El principal riesgo es convertir el roadmap en una lista interminable de cursos, tecnologías y frameworks. El aprendizaje debe estar orientado a capacidades demostrables.

### 7.1 Prioridades

| Prioridad | Área | Motivo |
| :--- | :--- | :--- |
| P1 | AI Backend / Platform Engineering | Aprovecha directamente la experiencia existente |
| P1 | Applied AI Engineering | Permite construir soluciones empresariales con LLMs |
| P1 | RAG & Evaluation | Capacidades centrales para aplicaciones empresariales |
| P2 | Agent Engineering | Automatización controlada y tool use |
| P2 | AI Systems Architecture | Diseño y justificación de soluciones completas |
| P2 | AI Security | Requisito transversal para producción |
| P3 | MLOps / Model