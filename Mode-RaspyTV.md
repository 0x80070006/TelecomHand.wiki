# Mode RaspyTV

[RaspyTV](https://github.com/0x80070006/RaspyTV) est une interface de TV maison pour Raspberry Pi. Quand l'agent tourne sur un Pi où RaspyTV est lancé, l'application affiche automatiquement cette télécommande. Le sous-titre « RaspyTV » apparaît sous le nom de l'appareil.

<p align="center">
  <img src="https://raw.githubusercontent.com/0x80070006/TelecomHand/main/docs/images/v1.10/raspytv-remote.png" alt="Télécommande RaspyTV" width="300">
</p>

## En-tête

- **Pastille manette** : batterie de la manette DualShock 4 connectée au Pi. Elle passe à l'orange sous 30 %, au rouge sous 15 %, et affiche un éclair en charge.
- **⏻** : redémarrer ou éteindre le Pi (voir plus bas).
- **⚙** : vos appareils.

## Croix directionnelle

| Bouton | Effet sur la TV |
| --- | --- |
| Flèches | Passer d'une tuile à l'autre. **Maintenue**, une direction se répète : pratique pour une longue liste. |
| OK | Valider |
| Retour | Revenir en arrière |
| Accueil | Accueil de RaspyTV ; un second appui revient à la page quittée |
| Barre | Déployer la barre latérale |
| Options (△) | Commandes du lecteur pendant une vidéo, recherche sinon |

Chaque appui vibre légèrement. Les flèches et OK envoient les mêmes touches qu'un clavier : elles fonctionnent aussi dans les sites web ouverts par RaspyTV.

## Lecture en cours

Quand une vidéo ou une musique joue, une carte apparaît en haut : jaquette, titre, artiste et application, sur un fond à la couleur de l'application.

- **Barre de lecture** : touchez ou glissez horizontalement pour vous déplacer dans le morceau. La lecture saute à l'endroit choisi au relâchement.
- **⏮ ⏯ ⏭** : précédent, lecture/pause, suivant. Dans une vidéo, « précédent » revient d'abord au début si la lecture a dépassé 5 secondes.

La position avance en direct sur le téléphone.

## Volume

| Geste | Effet |
| --- | --- |
| − / + | Baisser ou monter de 5 % |
| Glisser la jauge | Régler directement |
| Toucher la jauge | Couper ou rétablir le son |

Le volume passe par RaspyTV : l'indicateur de volume s'affiche aussi sur la TV. Un défilement vertical de la page qui commence sur la jauge ne change rien.

Le gros bouton rose à droite met en pause ou relance ce qui joue, même sans carte de lecture (vidéo plein écran, par exemple).

## Raccourcis

| Bouton | Effet |
| --- | --- |
| Panneau | Ouvre sur la TV le panneau rapide : lecture, son, sortie audio, manette, alimentation. C'est le même que l'appui long sur PS. |
| Réglages | Ouvre les paramètres de RaspyTV |
| Son (TV, Jack, nom du casque…) | Choisir la sortie audio |
| Écran | Aperçu en direct de l'écran de la TV |

## Sortie audio et casques Bluetooth

<p align="center">
  <img src="https://raw.githubusercontent.com/0x80070006/TelecomHand/main/docs/images/v1.10/raspytv-audio.png" alt="Sortie audio" width="280">
</p>

La liste montre les sorties du Pi : téléviseur (HDMI), prise jack, casque USB, casque Bluetooth connecté… La sortie active est cochée ; touchez-en une autre pour y basculer le son, y compris celui qui joue déjà.

Les casques Bluetooth **jumelés mais pas connectés** apparaissent en dessous. Allumez le casque, puis touchez **Se connecter** : le Pi s'y connecte et y envoie le son.

Pour jumeler un nouveau casque, passez par les réglages Bluetooth de RaspyTV ou par `bluetoothctl` sur le Pi.

## Applications et jeux

<p align="center">
  <img src="https://raw.githubusercontent.com/0x80070006/TelecomHand/main/docs/images/v1.10/raspytv-apps.png" alt="Applications et jeux" width="280">
</p>

Faites défiler vers le bas :

- **Applications** : celles de RaspyTV, à leurs couleurs. L'application ouverte est entourée. Un toucher l'ouvre sur la TV.
- **Jeux** : les jeux de votre PC disponibles via Moonlight, avec leur jaquette. Un toucher lance le streaming. Pour que la liste apparaisse, voir [[Agent Raspberry Pi|Agent-Raspberry-Pi#lister-les-jeux-moonlight]].

## Alimentation

<p align="center">
  <img src="https://raw.githubusercontent.com/0x80070006/TelecomHand/main/docs/images/v1.10/raspytv-power.png" alt="Alimentation" width="280">
</p>

Le bouton ⏻ de l'en-tête ouvre un choix **en deux temps** : choisissez **Redémarrer** ou **Éteindre**, puis confirmez avec le bouton coloré. Un toucher égaré n'éteint donc rien.

- Après un **redémarrage**, la télécommande se reconnecte toute seule en une minute environ.
- Après une **extinction**, il faut rallumer le Pi à la main (débrancher et rebrancher l'alimentation).

Cette fonction demande une petite autorisation sur le Pi : voir [[Agent Raspberry Pi|Agent-Raspberry-Pi#autoriser-le-redémarrage-et-lextinction-depuis-lapp]].

## Souris et clavier

<p align="center">
  <img src="https://raw.githubusercontent.com/0x80070006/TelecomHand/main/docs/images/v1.10/raspytv-mouse.png" alt="Souris" width="230">
  <img src="https://raw.githubusercontent.com/0x80070006/TelecomHand/main/docs/images/v1.10/raspytv-keyboard.png" alt="Clavier" width="230">
</p>

Les onglets du bas :

- **Télécommande** : l'écran décrit ci-dessus ;
- **Souris** : le pavé tactile, pour un site qui ne se pilote pas à la croix. Les gestes sont décrits dans [[Mode classique|Mode-classique#pavé-tactile]]. Le bouton Retour reste à portée ;
- **Clavier** : tapez dans le champ, le texte s'écrit sur la TV (recherche, identifiants). La touche Entrée du clavier du téléphone valide. En dessous, les touches spéciales.

## Le mode RaspyTV n'apparaît pas ?

Voir [[Dépannage|Depannage#le-mode-raspytv-napparaît-pas]].
