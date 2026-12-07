# TOJI NUTRITION — projet Android (prototype 1.0)

## Compiler l'APK sans ordinateur (GitHub Actions)

Le téléphone sert à envoyer le projet ; GitHub compile l'APK dans le cloud.

1. Ouvre https://github.com dans Chrome et connecte-toi ou crée un compte gratuit.
2. Crée un dépôt public nommé `toji-nutrition` (Add/Create repository).
3. Dans le dépôt, utilise **Add file > Upload files**.
4. Décompresse cette archive sur ton téléphone puis téléverse le contenu du dossier `toji_nutrition` (y compris le dossier caché `.github`).
   - Si ton navigateur ne permet pas d'envoyer les dossiers, utilise l'application GitHub ou un gestionnaire de fichiers avec partage multi-fichiers.
   - Vérifie surtout que `.github/workflows/android-apk.yml` est bien présent à la racine du dépôt.
5. Valide avec **Commit changes** sur la branche `main`.
6. Ouvre l'onglet **Actions**, sélectionne **Build TOJI NUTRITION APK**, puis **Run workflow** si le lancement automatique ne s'est pas fait.
7. Attends que le workflow passe au vert. Ouvre son exécution, descends à **Artifacts**, puis télécharge `TOJI-NUTRITION-debug-APK`.
8. Décompresse l'archive téléchargée et ouvre `app-debug.apk`. Autorise l'installation depuis Chrome/Fichiers si Android le demande.

## Contenu de cette version
- Application Android Java avec interface WebView.
- Choix d'une photo et aperçu local.
- Saisie manuelle des aliments et portions.
- Estimation des calories, protéines, glucides et lipides.
- Journal local sur le téléphone.
- Quelques plats sénégalais pré-enregistrés.

## Limites actuelles
- L'image n'est pas encore analysée par une IA : les aliments et portions doivent être saisis manuellement.
- Les valeurs nutritionnelles sont des estimations moyennes.
- Cette compilation produit un APK de test (`debug`), pas une version publiée sur Play Store.

## Dépôt public et confidentialité
Ce prototype ne contient pas de données personnelles. Ne téléverse jamais de clés API, mots de passe ou photos de repas dans le dépôt.
