# StudentCare AI

StudentCare AI est une API qui classe les difficultés décrites par un étudiant dans cinq catégories : difficultés académiques, difficultés financières, stress et motivation, problèmes administratifs et orientation universitaire.

L'API utilise le modèle multilingue préentraîné [MiniLM](https://huggingface.co/MoritzLaurer/multilingual-MiniLMv2-L6-mnli-xnli).

## API en ligne

- Adresse : https://studentcare-api-production.up.railway.app
- Documentation interactive : https://studentcare-api-production.up.railway.app/docs

| Méthode | Endpoint | Description |
| --- | --- | --- |
| GET | `/` | Présente l'API. |
| GET | `/health` | Vérifie que le modèle est disponible. |
| POST | `/predict` | Classe un message et retourne les scores des catégories. |

## Exemple de prédiction

```bash
curl -X POST 'https://studentcare-api-production.up.railway.app/predict' \
  -H 'Content-Type: application/json' \
  -d '{"message":"Je ne peux pas payer mes frais de scolarité."}'
```

Exemple de réponse :

```json
{
  "category": "difficultés financières",
  "score": 0.52,
  "all_results": [
    {"category": "difficultés financières", "score": 0.52},
    {"category": "difficultés académiques", "score": 0.22},
    {"category": "problèmes administratifs", "score": 0.18},
    {"category": "orientation universitaire", "score": 0.06},
    {"category": "stress et motivation", "score": 0.02}
  ],
  "uncertain": false
}
```

Le message doit contenir entre 1 et 2 000 caractères et ne peut pas être composé uniquement d'espaces. `uncertain` indique que le score principal est inférieur à 0,40 ou que l'écart entre les deux premiers scores est inférieur à 0,10. Les scores servent à classer les catégories et ne constituent pas un diagnostic.

## Lancer avec Docker

```bash
docker build -t studentcare-ai .
docker run --rm -p 7860:7860 -e PORT=7860 studentcare-ai
```

La documentation locale est disponible sur http://localhost:7860/docs. Le modèle est téléchargé pendant la construction de l'image.
