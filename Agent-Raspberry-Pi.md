# Agent Raspberry Pi (et Linux)

L'agent reçoit les commandes du téléphone. Sur un Raspberry Pi avec RaspyTV, il active en plus le [[mode RaspyTV|Mode-RaspyTV]].

**Compatibilité :** Raspberry Pi OS ou Debian récents, sous Wayland (labwc) ou X11.

## Installation

Téléchargez l'archive `TelecomHand-RaspberryPi-vX.Y.Z.tar.gz` depuis la [dernière version](https://github.com/0x80070006/TelecomHand/releases/latest), puis sur le Pi :

```bash
tar -xzf TelecomHand-RaspberryPi-v1.10.0.tar.gz
cd client/raspberry-pi
chmod +x install.sh
./install.sh
```

L'installateur :

- installe les paquets nécessaires (`wtype`, `grim`, `playerctl`, `python3-evdev`…) ;
- copie l'agent dans `~/.local/share/telecomhand/` ;
- donne à votre compte l'accès au périphérique `uinput`, la souris virtuelle ;
- crée et démarre deux services : `telecomhand`, l'agent, et `telecomhand-gamepad`, pour la [[manette|Manette-DualShock-4]].

À la fin, il affiche l'**adresse IP** à saisir dans l'application.

## Le code d'accès

Au premier démarrage, l'agent crée un code aléatoire dans :

```text
~/.local/share/telecomhand/config.json
```

Pour l'afficher :

```bash
cat ~/.local/share/telecomhand/config.json
```

Recopiez la valeur de `token` dans l'application. Ne la partagez pas.

## Autoriser le redémarrage et l'extinction depuis l'app

Le bouton ⏻ du [[mode RaspyTV|Mode-RaspyTV]] demande à l'agent de lancer `systemctl reboot` ou `systemctl poweroff`. L'agent tourne avec votre compte : il lui faut une autorisation `sudo` limitée à ces deux commandes.

```bash
echo "$USER ALL=(root) NOPASSWD: /usr/bin/systemctl reboot, /usr/bin/systemctl poweroff" | sudo tee /etc/sudoers.d/telecomhand-power
sudo chmod 440 /etc/sudoers.d/telecomhand-power
sudo visudo -c
```

La dernière commande vérifie la syntaxe : elle doit répondre `parsed OK`. Sans cette règle, le bouton ⏻ reste sans effet ; tout le reste fonctionne.

## Lister les jeux Moonlight

Pour que l'application affiche vos jeux, indiquez l'adresse de votre PC de jeu (serveur Sunshine) au service :

```bash
sudo systemctl edit telecomhand
```

Ajoutez :

```ini
[Service]
Environment=TELECOMHAND_MOONLIGHT_HOST=adresse-de-votre-pc
```

Puis `sudo systemctl restart telecomhand`. Moonlight doit déjà être appairé avec ce PC.

## Commandes utiles

| Action | Commande |
| --- | --- |
| État de l'agent | `sudo systemctl status telecomhand` |
| Journal en direct | `sudo journalctl -u telecomhand -f` |
| Redémarrer l'agent | `sudo systemctl restart telecomhand` |
| État de la manette | `sudo systemctl status telecomhand-gamepad` |

## Mettre à jour

Téléchargez la nouvelle archive et relancez `./install.sh`. Votre code d'accès et votre configuration de manette sont conservés.

## Étape suivante

[[Ajouter le Pi dans l'application|Ajouter-un-appareil]].
