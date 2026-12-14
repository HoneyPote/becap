<!-- bmad:context -->
<!-- Vérifié le 2026-12-14 sur d8dcaf1. Géré par bmad-project-context ; les modifications dans ce bloc sont remplacées au prochain refresh. Gardez ce que vous voulez conserver hors des marqueurs. -->

## becap

App iOS de défis entre amis : on crée un défi (sport, dessin, lecture…), on invite des proches et chacun poste chaque jour une preuve en photo ou vidéo. SwiftUI + Firebase (Auth, Firestore, Storage, Cloud Functions) + OneSignal pour les push. La planification BMAD vit dans `_bmad-output/` ; le travail de la v1 est dans `_bmad-output/initiative-v1-app-store/`, dont le cadrage dans `notes/2026-12-14-cadrage-v1.md`.

## Règles

- Ne jamais commiter ni pousser directement sur `develop` ou `main` : travailler sur une branche dédiée et ouvrir une PR vers `develop` (vers `release/v1` pour le travail de la v1).
- `main` doit être la copie de ce qui est en production : n'y merger que ce qui part en prod.
- Ne jamais lancer `firebase deploy` ni modifier les données, règles ou config de `honeypote-becap`, l'unique projet Firebase, qui est la prod : préparer le changement dans le code, un humain déploie (procédure dans `functions/README.md`).
- Ne pas modifier sans accord explicite : `DEVELOPMENT_TEAM` et bundle ids, `*.entitlements`, `becap/GoogleService-Info.plist`, les permissions de `becap/Info.plist`.
- Ne jamais écrire de clé ou de secret dans le code : la clé OpenAI est le secret Firebase `OPENAI_API_KEY`, lu uniquement par la Cloud Function.

## Où sont les choses

- Firestore n'est appelé que depuis `becap/Services/` ; les vues passent par ViewModels → Managers (singletons `.shared`) → Services.
- Noms des collections Firestore : constantes `collec*` dans `becap/Services/ChallengeService.swift` et `FirestoreUserKeys` dans `becap/Services/AccountService.swift`.
- Dans `functions/` (Node 22) : la Cloud Function `scoreChallengePhoto` est dans `index.js`. Avant toute PR qui touche ce dossier, réinstaller les dépendances puis lancer le check comme décrit dans `functions/README.md` : tel quel, `npm run check` échoue, car le `functions/node_modules` commité est incomplet (la règle `build/` du `.gitignore` en exclut des fichiers).
- Extension de notifications OneSignal : `OneSignalNotificationServiceExtension/`.

## Lancer et vérifier

- Build : `xcodebuild -project becap.xcodeproj -scheme becap -destination 'generic/platform=iOS Simulator' build`.
- Tests (Swift Testing, `becapTests/`) : `xcodebuild -project becap.xcodeproj -scheme becap -destination 'platform=iOS Simulator,name=iPhone 17,OS=latest' test`. Le simulateur doit tourner sous iOS 18.5 ou plus (deployment target), sinon la destination est introuvable : prendre un iPhone installé qui remplit cette condition.
- Ne jamais déclarer une tâche terminée sans que le build passe, ni sans avoir lancé les tests.
- Deux tests de `MultimodalScoreTests` (`scoringUsesCloudFunctionWithoutOpenAIKey`, `resizingLimitsPortraitImagesWithoutUpscaling`) échouent déjà sur d8dcaf1 : ne pas les attribuer à ton changement, et ne pas modifier leurs valeurs attendues pour les faire passer.

## Conventions qui diffèrent des habitudes

- Ne jamais renommer une collection Firestore ni une propriété d'un modèle `Codable` persisté sans migration : les documents existants des utilisateurs ne se décoderaient plus. Ajouter un champ optionnel à la place.
- Les fichiers ajoutés sous `becap/` sont inclus automatiquement (dossiers synchronisés Xcode) : ne jamais éditer `project.pbxproj` à la main pour ajouter un fichier.

<!-- /bmad:context -->
