import os
import json
from unittest.mock import patch, MagicMock

with open("local.settings.json") as f:
    settings = json.load(f)
    os.environ.update({
        k: v for k, v in settings["Values"].items()
        if isinstance(v, str)
    })

with patch("connections.get_mongodb_client", return_value=MagicMock()):
    from update_feeling_thumb_kpi_mongo import compute_sentiment_accuracy

tests = [
    (
        "Human : Mon VPN ne fonctionne pas\n"
        "AI : Redémarrez votre VPN\n"
        "Human : Merci ça fonctionne maintenant !",
        "Satisfaisante"
    ),
    (
        "Human : Outlook ne fonctionne pas\n"
        "AI : Redémarrez Outlook\n"
        "Human : Ça ne marche toujours pas, ta réponse est inutile.",
        "Non satisfaisante"
    ),
    (
        "Human : Comment réinitialiser mon mot de passe ?\n"
        "AI : Utilisez le portail de réinitialisation.",
        "Satisfaisante"
    ),
    (
        "Human : Donne-moi une recette de gâteau\n"
        "AI : Je suis uniquement spécialisé dans le support IT.",
        "Satisfaisante"
    )
]

for i, (conversation, expected) in enumerate(tests, 1):
    sentiment, accuracy, satisfaction = compute_sentiment_accuracy(conversation)

    print(f"\nTest {i}")
    print("Attendu :", expected)
    print("Obtenu :", satisfaction)
    print("Sentiment :", sentiment)
    print("Accuracy :", accuracy)
    print("PASS" if satisfaction == expected else "FAIL")
