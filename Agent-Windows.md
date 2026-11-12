# Agent Windows

Téléchargez `TelecomHand-Windows-x64-vX.Y.Z.zip` depuis les [releases](https://github.com/0x80070006/TelecomHand/releases), puis décompressez-le dans un dossier.

## Installation recommandée : service Windows

1. Double-cliquez sur `Installer-service-Windows.cmd`.
2. Acceptez la demande d'autorisation (UAC).

Le service « TelecomHand Remote Control » démarre avec Windows et relance l'agent en cas de problème. Une icône TelecomHand apparaît dans la zone de notification ; son menu permet de redémarrer l'agent.

**Emplacements :** l'agent s'installe dans `C:\Users\Public\TelecomHand`, le service dans `C:\ProgramData\TelecomHand`.

Pour le retirer : `Desinstaller-service-Windows.cmd`.

## Essai sans installation

1. Double-cliquez sur `TelecomHand-Windows.exe`.
2. Au premier lancement, Windows demande l'autorisation réseau : cochez uniquement **Réseaux privés**.
3. La fenêtre affiche l'adresse IP à saisir dans l'application.

Gardez la fenêtre ouverte pendant l'utilisation.

## Le code d'accès

Au premier lancement, l'agent crée un fichier `config.json` à côté de l'exécutable (ou dans `C:\Users\Public\TelecomHand` pour le service). Ouvrez-le avec le Bloc-notes et recopiez la valeur de `token` dans l'application.

## Avec Tailscale

Utilisez dans l'application l'adresse affichée en face de « IP Tailscale recommandée » (elle commence par `100.`). Si la connexion échoue, autorisez `TelecomHand-Windows.exe` dans le pare-feu Windows pour l'interface Tailscale.

## Ce que permet l'agent Windows

Pavé tactile, clavier, volume, lecture, aperçu de l'écran, lanceur d'applications et raccourcis Windows : Démarrer, Ctrl et Alt maintenus, verrouillage, changement de fenêtre, bureau, explorateur, capture, copier/coller. Voir [[Mode classique|Mode-classique]].

## Étape suivante

[[Ajouter le PC dans l'application|Ajouter-un-appareil]].
