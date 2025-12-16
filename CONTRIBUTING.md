# Guide de Contribution

Merci de votre intérêt pour contribuer au projet AntiDrone ! Ce guide vous aidera à démarrer.

## 🚀 Comment Contribuer

### Signaler un Bug

1. Vérifiez que le bug n'a pas déjà été signalé dans les Issues
2. Créez une nouvelle Issue avec :
   - Un titre descriptif
   - Les étapes pour reproduire le problème
   - Le comportement attendu vs observé
   - Votre environnement (OS, version Python, etc.)

### Proposer une Amélioration

1. Ouvrez une Issue pour discuter de votre idée
2. Attendez la validation avant de commencer le développement
3. Suivez le processus de Pull Request

### Soumettre du Code

1. Forkez le repository
2. Créez une branche pour votre feature : `git checkout -b feature/ma-feature`
3. Committez vos changements : `git commit -m "Add: description"`
4. Poussez vers votre fork : `git push origin feature/ma-feature`
5. Ouvrez une Pull Request

## 📝 Conventions de Code

### Python

- Suivez PEP 8
- Utilisez des docstrings pour les fonctions et classes
- Nommez les variables en snake_case
- Nommez les classes en PascalCase

### Commits

Format : `<type>: <description>`

Types :
- `Add` : Nouvelle fonctionnalité
- `Fix` : Correction de bug
- `Update` : Mise à jour de fonctionnalité existante
- `Refactor` : Refactorisation du code
- `Docs` : Documentation
- `Test` : Ajout/modification de tests

### Tests

- Ajoutez des tests pour toute nouvelle fonctionnalité
- Assurez-vous que tous les tests passent avant de soumettre

```bash
pytest tests/ -v
```

## 🔍 Review Process

1. Au moins un reviewer doit approuver
2. Tous les tests CI doivent passer
3. Le code doit être documenté
4. Pas de conflits avec la branche principale

## 📧 Contact

Pour toute question, ouvrez une Issue ou contactez les mainteneurs.
