# SAE_Grenade
Site internet UNESCO Grenade

🧠 Votre workflow pourrait donc être
🟢 Début du cours
git switch main
git pull origin main
git switch ma-branche
git merge main

🔵 Je travaille
Je code...
Je code...
Je code...

🟠 Fin du cours
git add -A
git commit -m "Description de mes modifications"
git push origin ma-branche

🟣 Quand une fonctionnalité est terminée
GitHub → Pull requests → New pull request

ma-branche ───────→ main

Vous vérifiez le code → Merge pull request.

⭐ Et je vous recommande une règle importante pour votre groupe
Ne travaillez pas directement sur main.

Faites plutôt :

                 ┌── branche-Alice
                 │
main ────────────┼── branche-Bob
                 │
                 └── branche-Toi

Puis Pull Request → main quand une fonctionnalité est prête.

Ça vous permettra de travailler à plusieurs sans que chacun risque de casser directement la version principale du site.
