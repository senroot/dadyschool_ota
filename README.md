# Daddy's School — serveur OTA

Ce dépôt héberge les mises à jour de l'application **Daddy's School**
(`sn.apprenti_savoir`).

## Fonctionnement

1. L'application lit `version.json` au démarrage (et via
   **Paramètres → Mises à jour**).
2. Si `versionCode` est supérieur à celui de l'application installée, une mise
   à jour est proposée.
3. L'APK est téléchargé depuis la dernière **GitHub Release**, vérifié par
   SHA-256, puis installé par Android.

Les utilisateurs ayant installé l'application depuis le **Google Play Store**
passent par l'API officielle Google Play (`in_app_update`). Ce dépôt sert aux
installations **APKPure / APK direct**.

## `version.json`

| Champ         | Description                                              |
|---------------|----------------------------------------------------------|
| `versionCode` | Numéro de version Android (doit toujours augmenter).     |
| `versionName` | Version affichée (ex. `0.1.1`).                          |
| `apkUrl`      | URL directe de l'APK (asset de la GitHub Release).       |
| `sha256`      | Empreinte SHA-256 de l'APK (contrôle d'intégrité).       |
| `mandatory`   | `true` pour bloquer l'application tant qu'elle n'est pas mise à jour. |
| `title`       | Titre du dialogue dans l'application.                    |
| `body`        | Notes de version affichées à l'utilisateur.              |

## Publier une mise à jour

1. Incrémenter la version dans `pubspec.yaml` (`version: 0.1.1+2`).
2. Construire l'APK signé : `flutter build apk --release`.
3. Publier la release et mettre à jour le manifeste :

```bash
GITHUB_TOKEN=... python3 scripts/publish_ota.py \
  --apk build/app/outputs/flutter-apk/app-release.apk \
  --version-code 2 \
  --version-name 0.1.1 \
  --notes "Corrections de bugs et nouveaux cours."
```

Le script crée la release, envoie l'APK, calcule le SHA-256 et met à jour
`version.json`. Ajouter `--mandatory` pour une mise à jour obligatoire.

## Règles importantes

- Toujours signer les APK avec **la même keystore** que l'application
  installée, sinon Android refuse la mise à jour (« certificat ne correspond
  pas »).
- Le `versionCode` doit **toujours augmenter**.
- Ne jamais committer la keystore ni les mots de passe dans ce dépôt.
- Le jeton GitHub utilisé pour publier doit rester secret.
