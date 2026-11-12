# Ajouter un appareil

<p align="center">
  <img src="https://raw.githubusercontent.com/0x80070006/TelecomHand/main/docs/images/v1.10/devices.png" alt="Liste des appareils" width="250">
  <img src="https://raw.githubusercontent.com/0x80070006/TelecomHand/main/docs/images/v1.10/add-device.png" alt="Formulaire d'ajout" width="250">
</p>

Il vous faut l'**adresse IP** affichée par l'agent à l'installation et son **code d'accès**.

1. Touchez ⚙ en haut à droite.
2. Touchez **Ajouter un appareil**.
3. Choisissez **Raspberry Pi / Linux** ou **Windows**.
4. Remplissez les champs :
   - **Nom** : ce que vous voulez, par exemple « Salon » ;
   - **Adresse IP** : celle affichée par l'agent ;
   - **Port** : laissez `45870` ;
   - **Code d'accès** : la valeur de `token` dans le `config.json` de l'agent. L'œil permet de vérifier la saisie.
5. Touchez **Ajouter**.

De retour sur l'écran principal, le point à côté du logo passe au vert et « Connecté » s'affiche. Si RaspyTV tourne sur la machine, l'application bascule d'elle-même en [[mode RaspyTV|Mode-RaspyTV]].

## Plusieurs appareils

Touchez le nom de l'appareil en haut de l'écran pour passer de l'un à l'autre. L'appareil actif est entouré dans la liste.

## Modifier ou supprimer

Dans la liste des appareils :

- touchez une carte pour la modifier (par exemple après un changement de code) ;
- touchez la corbeille pour la supprimer, après confirmation.

## L'état de connexion

| Point | Signification |
| --- | --- |
| Vert, « Connecté » ou « RaspyTV » | Tout fonctionne |
| Orange, « Connexion… » | L'application cherche l'agent ; elle réessaie toute seule |
| Gris, « Hors ligne » | L'agent ne répond pas : voir [[Dépannage|Depannage]] |
