# Protocole

Cette page décrit comment l'application parle à l'agent. Elle est utile pour écrire votre propre client ou déboguer. Version actuelle : **5**.

## Canal de commandes (TCP 45870)

Une connexion TCP, un objet JSON par ligne. Chaque message contient `type` et `token` (le code d'accès).

La connexion commence par :

```json
{"type": "hello", "token": "…"}
```

L'agent répond `{"status": "ok", "version": 5}`, puis ne répond plus aux commandes suivantes. L'application envoie un `ping` toutes les deux secondes pour détecter une coupure.

### Souris

| `type` | Champs |
| --- | --- |
| `move` | `dx`, `dy` (pixels) |
| `click` | `button` : `left`, `right` ou `middle` |
| `button_down`, `button_up` | `button` |
| `scroll` | `dy` : crans sur Linux, unités de 1/120 de cran sur Windows |

### Clavier

| `type` | Champs |
| --- | --- |
| `text` | `value` : texte à taper |
| `key` | `value` : `enter`, `escape`, `backspace`, `tab`, `space`, `delete`, `up`, `down`, `left`, `right`, `home`, `end`, `pageup`, `pagedown`, `capslock`, `f1`…`f12` |
| `key_down`, `key_up` | `value` : `ctrl` ou `alt` |
| `hotkey` | `keys` : liste de 1 à 4 touches parmi `win`, `ctrl`, `alt`, `shift`, `escape`, `delete`, `tab` et `l d e s c v x z a` |
| `lock_screen` | aucun (Windows) |

### Son, lecture, lanceur

| `type` | Champs |
| --- | --- |
| `volume` | `action` : `up`, `down`, `mute` |
| `media_control` | `action` : `previous`, `play_pause`, `next` |
| `audio_output` | `id` : sortie audio ; sur RaspyTV, `bt:ADRESSE` connecte un casque Bluetooth jumelé |
| `launch_app` | `id` de l'application |
| `launch_game` | `id` du jeu Moonlight |

### RaspyTV (agent Raspberry Pi, protocole 5)

| `type` | Champs |
| --- | --- |
| `tv` | `action` : `home`, `back`, `settings`, `nav-peek`, `panel`, `play-pause`, `context` |
| `tv_media` | `op` : `toggle`, `next`, `previous`, `seek` ; `value` : position en secondes pour `seek` |
| `tv_volume` | `delta` (−20 à 20) ou `value` (0 à 100) |
| `system_power` | `op` : `reboot` ou `poweroff` |

Sur un agent sans RaspyTV, ces commandes sont rejetées.

## Pages HTTP (port 45871)

Toutes demandent `?token=…` ; un mauvais code renvoie `403`.

| Page | Contenu |
| --- | --- |
| `/screen.jpg` | Capture de l'écran |
| `/audio-outputs.json` | `{"outputs": [{"id", "name", "active"}]}` |
| `/remote-state.json` | Applications, jeux Moonlight, lecture en cours |
| `/game-image?id=` | Jaquette d'un jeu |
| `/tv-state.json` | État RaspyTV (voir ci-dessous) |
| `/tv-art` | Jaquette du morceau en cours |
| `/app-icon?id=` | Icône d'une application RaspyTV |

### `/tv-state.json`

```json
{
  "raspyTv": true,
  "activeId": "jellyfin",
  "inGame": false,
  "volume": 42,
  "muted": false,
  "apps": [{"id": "jellyfin", "name": "Jellyfin", "native": true, "color": "#a855f7", "hasIcon": false}],
  "media": {"title": "…", "artist": "…", "app": "…", "position": 83.0, "duration": 214.0, "playing": true, "hasArtwork": true},
  "outputs": [{"id": "…", "name": "…", "kind": "hdmi", "headset": false, "active": true}],
  "bluetooth": [{"id": "bt:…", "name": "…"}],
  "controller": {"battery": 72, "status": "Discharging"}
}
```

`media` et `controller` valent `null` quand rien ne joue ou qu'aucune manette n'est connectée. Sans RaspyTV, la page renvoie `{"raspyTv": false}`. `kind` vaut `hdmi`, `bluetooth`, `usb` ou `internal`.
