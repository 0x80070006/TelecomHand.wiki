# Dépannage

## L'application reste « Hors ligne » ou « Connexion… »

Vérifiez dans l'ordre :

1. **Même réseau.** Le téléphone et la machine doivent être sur le même Wi-Fi, ou tous deux sur Tailscale. Un téléphone en 4G/5G sans Tailscale ne joindra pas la machine.
2. **L'agent tourne.**
   - Raspberry Pi : `sudo systemctl status telecomhand` doit indiquer `active (running)`.
   - Windows : l'icône TelecomHand est dans la zone de notification.
3. **La bonne adresse.** L'adresse IP de la machine a pu changer (box qui redistribue les adresses). Sur le Pi : `hostname -I`. Mettez-la à jour dans l'application. Pour éviter ce problème, réservez une adresse fixe à la machine dans votre box.
4. **Le port.** `45870`, sauf si vous l'avez changé dans `config.json`.
5. **Le pare-feu (Windows).** Autorisez TelecomHand sur les réseaux privés.

## « Connexion… » puis « Hors ligne » en boucle, alors que l'agent tourne

C'est en général le **code d'accès** : l'agent refuse la connexion. Recopiez exactement la valeur de `token` du `config.json` (l'œil du formulaire permet de vérifier la saisie).

Le journal de l'agent le confirme :

```bash
sudo journalctl -u telecomhand -n 30
```

## L'agent refuse de démarrer : « code trop faible »

Depuis la v1.9, l'agent refuse l'ancien code par défaut `telecomhand` et les codes de moins de 16 caractères. Supprimez `config.json` : l'agent le recrée au prochain démarrage avec un code aléatoire. Vous pouvez aussi y saisir vous-même un code unique d'au moins 16 caractères.

## Le mode RaspyTV n'apparaît pas

L'application affiche le pavé tactile au lieu de la télécommande :

1. **Type d'appareil.** Il doit être réglé sur **Raspberry Pi / Linux** (⚙ → toucher l'appareil).
2. **Version de l'agent.** Le mode RaspyTV demande l'agent v1.10.0 ou plus récent ; avec un agent plus ancien, l'application reste en mode classique. Mettez-le à jour (voir [[Agent Raspberry Pi|Agent-Raspberry-Pi#mettre-à-jour]]).
3. **RaspyTV est lancé.** L'agent détecte RaspyTV par son socket de contrôle ; RaspyTV doit donc tourner dans la session graphique.

Le mode s'active quelques secondes après la connexion.

## Le bouton ⏻ ne fait rien

L'agent n'a pas le droit de redémarrer ou d'éteindre le Pi. Ajoutez l'autorisation décrite dans [[Agent Raspberry Pi|Agent-Raspberry-Pi#autoriser-le-redémarrage-et-lextinction-depuis-lapp]].

## La carte « Lecture en cours » n'apparaît pas

Elle n'apparaît que si une application de RaspyTV lit une vidéo ou une musique. Certains sites n'exposent pas leurs informations de lecture : la carte reste alors absente, mais le gros bouton lecture/pause fonctionne.

## Les jeux n'apparaissent pas

Indiquez l'adresse de votre PC de jeu à l'agent avec `TELECOMHAND_MOONLIGHT_HOST` : voir [[Agent Raspberry Pi|Agent-Raspberry-Pi#lister-les-jeux-moonlight]]. Moonlight doit être appairé avec ce PC. La liste est mise en cache 10 minutes.

## « Se connecter » ne connecte pas le casque Bluetooth

- Allumez le casque et mettez-le en mode connexion.
- Il doit déjà être **jumelé** avec le Pi (`bluetoothctl`, puis `pair` et `trust`).
- S'il est connecté à un autre appareil (téléphone, PC), déconnectez-le d'abord.

## L'aperçu d'écran reste noir

- Sur le Pi sous Wayland, l'aperçu utilise `grim` : vérifiez qu'il est installé (`which grim`).
- Sur Windows, l'agent doit tourner dans la session ouverte. Avec le service, c'est automatique.

## Le pointeur ne bouge pas sur le Pi

L'agent utilise le périphérique `uinput`, réservé au groupe `input`. Vérifiez ses droits :

```bash
ls -l /dev/uinput
```

La ligne doit mentionner le groupe `input` (`crw-rw---- 1 root input`). Sinon, relancez `./install.sh`, puis `sudo systemctl restart telecomhand`.
