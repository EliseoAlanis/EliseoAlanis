# Eliseo Alanis

Desarrollador backend con Kotlin y Python. Me interesa el software bien diseñado y testeado, y la evaluación de LLMs y agentes.

## Stack

- **Lenguajes:** Kotlin · Java · Python
- **Build e infraestructura:** Gradle · Docker · Nix · Git · GitHub Actions
- **Calidad de código:** JUnit · JaCoCo · ktlint · detekt
- **LLMs:** SDKs de Anthropic y OpenAI · OpenRouter · LiteLLM · Langfuse · HuggingFace Datasets

## Proyectos

### [PrintScript](https://github.com/Ingsis-printscript-grupo3/printscript)

Intérprete en Kotlin del lenguaje PrintScript, versiones 1.0 y 1.1. Además de ejecutar código, trae un formateador y un linter, y todo se usa desde un CLI.

- Build multi-módulo de Gradle: lexer, parser, AST, análisis semántico, intérprete, formatter, linter, runner y CLI.
- Cobertura mínima del 80% por módulo, ktlint y detekt en hooks de git y un test de carga con heap acotado.
- CI y publicación del paquete con GitHub Actions.
- Diagramas de componentes, de secuencia y de clases en `docs/`.

### LabAI *(repo privado)*

Framework en Python para evaluar LLMs y agentes con tool-calling.

- **Orquestador:** un agente recibe una instrucción en lenguaje natural (por ejemplo, "benchmark de física con 25 preguntas usando gpt-4o-mini y claude-haiku"), busca el dataset en HuggingFace, arma el plan, ejecuta y evalúa el benchmark, y genera un reporte en HTML, PDF y CSV.
- **Evaluación de agentes:** corre la matriz de toolsets × modelos sobre datasets propios o en vivo. Por ejemplo, preguntas financieras que el agente resuelve con herramientas de Yahoo Finance.
- **Providers:** SDKs nativos de Anthropic y OpenAI, y LiteLLM como fallback para Llama, Gemini, DeepSeek, Qwen y otros. Las trazas se guardan en Langfuse.
- **Evaluadores:** regex para multiple choice y LLM-as-judge.

### [Chess & Checkers Engine](https://github.com/EliseoAlanis/chess)

Motor de juegos de tablero en Kotlin con reglas configurables.

- Variantes de ajedrez: clásico, Capablanca, Extinction y Progressive. También damas.
- Los movimientos se arman combinando movimientos atómicos con efectos (enroque, captura al paso, promoción), y cada variante es una fábrica que combina esas piezas con sus propias reglas y condiciones de victoria.
