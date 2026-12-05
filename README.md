# Parte 3 (Texto — Opción D): Efecto del historial en tres modelos con Ollama

Repositorio: [SantiSrz/ollama-context-memory-eval](https://github.com/SantiSrz/ollama-context-memory-eval)

Experimento de procesamiento de lenguaje natural y evaluación de memoria conversacional utilizando tres modelos locales servidos con **Ollama** (`llama3.2:3b`, `qwen2.5:3b` y `gemma2:2b`) bajo condiciones controladas.

## Contenido del trabajo

* `Proyecto_IA_texto_2.ipynb`: notebook ejecutable con la configuración de mensajes, parámetros fijos, las seis consultas en Ollama (tres modelos × dos condiciones) y las observaciones directas de salida.
* `informe.ipynb`: documento con el planteamiento experimental, la tabla resumen de resultados, el análisis comparativo y las conclusiones.

## Metodología

1. Se define un `SYSTEM_PROMPT` orientado a responder únicamente con información disponible en la conversación y abstenerse si se desconoce el dato.
2. Se fijan los mismos parámetros de inferencia en todas las llamadas (`temperature: 0.0`, `seed: 42`, `num_predict: 150`).
3. Se construye un historial con un dato ficticio inicial (*Boreal-4* para el servidor del proyecto *Solaris*), su rectificación (*Ártico-9*) y una pregunta final (*"¿Cuál es el nombre del servidor principal del proyecto Solaris?"*).
4. Cada modelo se evalúa **con historial** (incluyendo el contexto previo y la corrección) y **sin historial** (en una conversación nueva con solo el mensaje de sistema y la pregunta final).

## Requisitos y ejecución

* Tener [Ollama](https://ollama.com/) instalado y en ejecución con los modelos descargados:
  ```bash
  ollama pull llama3.2:3b
  ollama pull qwen2.5:3b
  ollama pull gemma2:2b
  ```
