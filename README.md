# SI7011 - Deep Learning - Talleres

Repositorio con los talleres del curso **SI7011 - Deep Learning** (Aprendizaje Profundo).

## Autor
Eider Díaz

## Contenido

### Taller 1 — Fundamentos
- `Taller 1.ipynb`

### Taller 2 — Deep Learning básico
- `Taller 2 parte 1.ipynb`
- `Talle 2 Deep Learning.ipynb`

### Taller 3 — CNN (TinyImageNet Competition)
- `Taller 3 - si7011-tinyimagenetcompetition-fb...ipynb`

### Taller 4 — Transformers para NLP (TweetEval)
Clasificación de emociones en tweets usando DistilBERT, BERTweet y LoRA.

- `T4-tweeteval-part-1-data.ipynb` — Datos y tokenización
- `T4tweeteval-part-2-pipeline.ipynb` — Pipeline reutilizable
- `T4tweeteval-part-3-distilbert.ipynb` — Fine-tuning DistilBERT
- `T4tweeteval-part-4-bertweet.ipynb` — Fine-tuning BERTweet
- `T4tweeteval-part-5-lora.ipynb` — Fine-tuning eficiente con LoRA
- `T4tweeteval-part-6-deployment.ipynb` — Despliegue con FastAPI

**Resultados del Taller 4:**

| Modelo | Parámetros entrenables | Test F1 macro |
|---|---|---|
| DistilBERT | 67M (100%) | 0.765 |
| **BERTweet** | 135M (100%) | **0.803** |
| BERTweet + LoRA (r=8) | 888K (0.65%) | 0.784 |

**Modelo publicado en Hugging Face:**
- 🤗 https://huggingface.co/eiderdiaz/tweeteval-emotion-bertweet-lora

## Tecnologías
- Python 3.12
- PyTorch
- Hugging Face (transformers, datasets, peft, evaluate)
- FastAPI + Uvicorn
- Entrenamiento en Lightning AI con GPU L4
