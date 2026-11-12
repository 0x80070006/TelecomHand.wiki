# Sécurité

TelecomHand pilote une machine à distance : clavier, souris, et sur le Pi, l'extinction. Quelques règles simples suffisent.

## Le code d'accès

- L'agent crée un code **aléatoire** à la première installation. Il refuse l'ancien code par défaut `telecomhand` et tout code de moins de 16 caractères.
- Chaque commande envoyée par l'application contient ce code ; sans lui, l'agent ignore la demande.
- Ne publiez jamais votre `config.json`, ni une capture où le code apparaît.
- Si vous pensez que le code a fuité, supprimez `config.json` et redémarrez l'agent : il recrée le fichier avec un nouveau code. Saisissez ensuite ce code dans l'application.

## Le réseau

- Le trafic **n'est pas chiffré**. Utilisez TelecomHand sur votre réseau domestique, ou via un réseau privé comme **Tailscale** pour piloter à distance.
- **N'ouvrez jamais** les ports `45870` et `45871` sur votre box Internet.
- Sur Windows, autorisez l'agent uniquement sur les **réseaux privés**.

## Les droits de l'agent

- Sur le Pi, l'agent tourne avec **votre compte**, pas en administrateur.
- L'autorisation `sudo` conseillée pour le bouton ⏻ est limitée à `systemctl reboot` et `systemctl poweroff`, rien d'autre.
- L'agent n'accepte qu'une liste fermée de touches, de raccourcis et de commandes RaspyTV. Une commande inconnue est rejetée. L'aperçu, les icônes et les jaquettes ne servent que des fichiers des dossiers prévus.

## Signaler un problème

Ouvrez une [issue](https://github.com/0x80070006/TelecomHand/issues) sans y mettre votre code d'accès, votre adresse IP publique ni vos fichiers de configuration.
