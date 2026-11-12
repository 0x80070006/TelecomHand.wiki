# Manette DualShock 4

Le service `telecomhand-gamepad`, installé avec l'[[agent Raspberry Pi|Agent-Raspberry-Pi]], fait d'une manette PS4 une télécommande pour RaspyTV. Pendant un jeu Moonlight, elle redevient une manette de jeu normale.

## Associer la manette (une seule fois)

1. Sur la manette, maintenez **Share + PS** jusqu'à ce que la barre lumineuse clignote rapidement.
2. Sur le Pi, lancez `bluetoothctl` et tapez :

```text
power on
agent on
default-agent
scan on
```

3. Attendez la ligne `Wireless Controller` et notez son adresse (six paires de caractères séparées par `:`). Puis :

```text
pair ADRESSE
trust ADRESSE
connect ADRESSE
scan off
exit
```

Ensuite, un appui sur **PS** rallume la manette et la reconnecte, tant que le Pi est allumé.

## Les boutons

| Manette | Action |
| --- | --- |
| Croix directionnelle | Passer de tuile en tuile ; dans une vidéo, reculer ou avancer de 10 s |
| ✕ | Valider ; clic gauche si le joystick vient de servir |
| ○ | Retour |
| □ | Lecture/pause |
| △ | Commandes du lecteur pendant une vidéo, recherche sinon |
| PS (appui bref) | Accueil ; un second appui revient à la page quittée |
| PS (maintenu 1 s) | Panneau rapide : lecture, son, sortie audio, batterie, extinction |
| Options | Paramètres de RaspyTV |
| Share | Barre latérale |
| Joystick gauche / droit | Souris / défilement |
| L1 / R1 | Volume − / + (en continu si maintenu) |
| L2 / R2 | Titre précédent / suivant |
| L3 / R3 | Clic gauche / clic droit |

## Pendant un jeu

Dès que Moonlight lance un jeu, le service libère la manette : elle sert au jeu. Maintenir **PS** une seconde ouvre quand même le panneau de la manette, pour l'éteindre ou quitter le jeu.

## Personnaliser

Modifiez `~/.local/share/telecomhand/gamepad.json`, puis :

```bash
sudo systemctl restart telecomhand-gamepad
```

Une mise à jour n'écrase pas ce fichier. Le format est décrit dans le [LISEZ-MOI du Raspberry Pi](https://github.com/0x80070006/TelecomHand/blob/main/client/raspberry-pi/LISEZ-MOI.md#personnaliser).

## Problèmes courants

**La manette se coupe une seconde après chaque connexion.** Vérifiez sa batterie : sous 5 %, le Bluetooth ne tient pas, alors qu'elle fonctionne encore par câble.

```bash
cat /sys/class/power_supply/ps-controller-battery-*/capacity
```

**Elle ne s'allume pas sur un câble USB.** Beaucoup de câbles ne font que charger, sans transmettre de données. Testez-en un autre ; la barre lumineuse doit s'allumer en orange pendant la charge.

**Le pointeur dérive ou la manette ne répond plus.** Le service détecte une liaison figée : il suspend les commandes au bout d'une seconde, puis coupe la liaison après 8 secondes. Un appui sur PS la rétablit.
