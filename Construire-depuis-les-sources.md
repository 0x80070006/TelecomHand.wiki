# Construire depuis les sources

```bash
git clone https://github.com/0x80070006/TelecomHand.git
cd TelecomHand
```

## Application Android

**Prérequis :** le SDK Android (API 36) et un JDK 17. Le plus simple est d'installer Android Studio, qui fournit les deux.

```bash
./gradlew assembleDebug
```

Sous Windows, utilisez `gradlew.bat assembleDebug`. L'APK est produit dans `app/build/outputs/apk/debug/app-debug.apk`.

Si `JAVA_HOME` pointe vers un JRE au lieu d'un JDK, utilisez celui d'Android Studio :

```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
```

### Organisation du code

| Fichier | Contenu |
| --- | --- |
| `MainActivity.kt` | Écrans communs, pavé tactile, clavier, appareils, connexion à l'agent |
| `RaspyTvRemote.kt` | Mode RaspyTV : modèle de l'état, croix, lecture, volume, sortie audio, alimentation |
| `ui/theme/` | Couleurs et thème |

Technologies : Kotlin, Jetpack Compose, Material 3, icônes Material (Rounded), Coil pour les images.

## Agent

**Prérequis :** Python 3.10 ou plus récent.

```bash
pip install -r client/requirements.txt
python client/telecomhand_client.py
```

Au premier lancement, l'agent crée `config.json` avec un code aléatoire. Le même fichier sert à Windows, Linux et au Raspberry Pi : il choisit sa méthode au démarrage (Win32, Wayland avec `uinput` et `wtype`, ou X11).

Les scripts d'installation et de construction sont dans `client/raspberry-pi/` et `client/windows/`.

## Tests du service manette

Sur le Raspberry Pi :

```bash
cd client/raspberry-pi
python3 -m unittest test_telecomhand_gamepad
```

## Contribuer

Les issues et pull requests sont les bienvenues. Ne joignez jamais de `config.json`, de code d'accès ou de capture contenant vos données personnelles.
