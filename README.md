# Parte 3 (Texto — Opción D): Efecto del historial en tres modelos con Ollama

Experimento de procesamiento de lenguaje natural y evaluación de memoria conversacional utilizando tres modelos locales servidos con **Ollama** (`llama3.2:3b`, `qwen2.5:3b` y `gemma2:2b`) bajo condiciones controladas[cite: 31, 32].

## Contenido del trabajo

* `Proyecto_IA_texto.ipynb`: notebook ejecutado con la configuración de mensajes, parámetros fijos, ejecución de las 6 consultas (3 modelos $\times$ 2 condiciones), tabla comparativa, citas literales y análisis de resultados[cite: 31, 32].

## Metodología

1. Se define un `SYSTEM_PROMPT` orientado a responder únicamente con información disponible en la conversación y abstenerse si se desconoce el dato[cite: 32].
2. Se fijan los mismos parámetros de inferencia en todas las llamadas (`temperature: 0.0`, `seed: 42`, `num_predict: 150`)[cite: 32].
3. Se construye un historial con un dato ficticio inicial (*Boreal-4* para el servidor del proyecto *Solaris*), su rectificación (*Ártico-9*) y una pregunta final autosuficiente (*"¿Cuál es el nombre del servidor principal del proyecto Solaris?"*)[cite: 32].
4. Cada modelo se evalúa **con historial** (incluyendo el contexto previo y la corrección) y **sin historial** (en una conversación nueva con solo el mensaje de sistema y la pregunta final)[cite: 31, 32].

## Requisitos y ejecución

* Tener [Ollama](https://ollama.com/) instalado y en ejecución con los modelos descargados[cite: 32]:
  ```bash
  ollama pull llama3.2:3b
  ollama pull qwen2.5:3b
  ollama pull gemma2:2b
