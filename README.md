# LAB13 - Bypass Root Detection avec Objection

## Objectif

Ce lab montre comment contourner une detection root dans l'application Android **RootBeer Sample** en utilisant **Frida** et **Objection** sur un emulateur Android.

L'objectif etait de verifier que l'application detecte l'environnement root, puis d'utiliser Objection pour neutraliser les controles root au runtime sans modifier l'APK.

## Environnement utilise

- Systeme hote : Windows
- Terminal : PowerShell
- Emulateur Android : Android 13
- Architecture cible : `x86_64`
- Outils : `adb`, `frida`, `frida-server`, `objection`
- Application cible : `RootBeer Sample`
- Package cible : `com.scottyab.rootbeer.sample`

Preuve des versions et de la detection de l'emulateur :

![Versions Python, pip, adb et Frida](assets/screenshots/01-environment-versions.png)

Dans cette capture, les commandes suivantes confirment l'environnement :

```powershell
python --version
pip --version
adb devices
frida --version
```

Resultats observes :

- Python est installe.
- `pip` est disponible.
- Un device Android est connecte via ADB : `emulator-5554`.
- Frida est disponible en version `17.9.11`.

## 1. Installation et verification d'Objection

Objection a ete installe avec `pipx`, puis mis a jour avec `pip`.

![Installation Objection](assets/screenshots/02-install-objection.png)

Commandes executees :

```powershell
pipx install objection
pip install --upgrade objection
```

La sortie montre que le package `objection` est installe et que l'executable `objection.exe` est disponible.

Une verification supplementaire a ete faite avec l'aide integree d'Objection :

![Aide Objection](assets/screenshots/03-objection-help-version-command.png)

Remarque : la commande `objection --version` n'est pas acceptee par cette version de l'outil. L'aide indique que la bonne commande disponible est :

```powershell
objection version
```

## 2. Verification de l'architecture Android

Avant de pousser `frida-server`, l'architecture de l'emulateur a ete verifiee.

![Architecture x86_64](assets/screenshots/04-device-abi-x86-64.png)

Commande executee :

```powershell
adb shell getprop ro.product.cpu.abi
```

Resultat :

```text
x86_64
```

Cette information permet d'utiliser la bonne version de `frida-server` pour l'emulateur.

## 3. Installation de frida-server sur l'emulateur

Le binaire `frida-server` a ete pousse dans `/data/local/tmp/`, puis rendu executable.

![Push frida-server et chmod](assets/screenshots/05-push-frida-server-chmod.png)

Commandes executees :

```powershell
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
```

La capture confirme que le fichier a ete transfere correctement vers l'emulateur.

## 4. Lancement de frida-server

ADB a ete redemarre avec les privileges root, puis `frida-server` a ete lance sur l'interface locale de l'emulateur.

![Lancement frida-server](assets/screenshots/06-start-frida-server.png)

Commandes executees :

```powershell
adb root
adb shell "/data/local/tmp/frida-server -l 0.0.0.0 &"
```

Resultat observe :

- `adbd` tourne en root.
- `frida-server` est lance en arriere-plan sur l'emulateur.

## 5. Redirection des ports Frida

Les ports utilises par Frida ont ete rediriges entre la machine Windows et l'emulateur.

![ADB forward](assets/screenshots/07-adb-port-forward.png)

Commandes executees :

```powershell
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

Les deux commandes retournent les ports `27042` et `27043`, ce qui confirme que la redirection est active.

## 6. Identification de l'application cible avec Frida

La liste des applications et processus visibles par Frida a ete affichee.

![Liste des processus Frida](assets/screenshots/08-frida-process-list-rootbeer.png)

Commande executee :

```powershell
frida-ps -Uai
```

Dans la liste, l'application cible apparait avec les informations suivantes :

```text
Name: RootBeer Sample
Identifier: com.scottyab.rootbeer.sample
```

Ce package est ensuite utilise pour demarrer une session Objection.

## 7. Etat initial : detection root active

Avant le bypass, l'application RootBeer Sample detecte que l'appareil est roote.

![RootBeer avant bypass](assets/screenshots/09-rootbeer-before-bypass-rooted.png)

Observation :

- L'application affiche `ROOTED*`.
- Plusieurs checks de detection root sont positifs.
- Cela confirme que l'application bloque ou signale l'environnement comme compromis.

## 8. Bypass de la detection root avec Objection

Une session Objection a ete lancee sur le package `com.scottyab.rootbeer.sample`, puis la commande `android root disable` a ete executee.

![Bypass root avec Objection](assets/screenshots/10-objection-android-root-disable.png)

Commandes executees :

```powershell
objection -n com.scottyab.rootbeer.sample start
android root disable
```

Resultat observe dans Objection :

```text
(agent) Registering job ... Name: root-detection-disable
```

Cela signifie qu'Objection a installe un job de hook pour intercepter et neutraliser les controles de detection root pendant l'execution de l'application.

## 9. Validation du bypass

Apres l'execution de `android root disable`, l'application est relancee ou rafraichie pour verifier le resultat.

![RootBeer apres bypass](assets/screenshots/11-rootbeer-after-bypass-not-rooted.png)

Observation :

- L'application affiche maintenant `NOT ROOTED`.
- Les controles qui etaient utilises pour detecter le root sont contournes au runtime.
- Le bypass est donc valide pour cette execution.

## Conclusion

Le lab est reussi : l'application RootBeer Sample detectait initialement l'emulateur comme roote, puis la detection a ete contournee avec Objection.

La methode utilisee repose sur :

1. La preparation de l'environnement Frida/Objection.
2. Le lancement de `frida-server` sur l'emulateur Android.
3. L'identification du package cible avec `frida-ps`.
4. L'attachement d'Objection au package `com.scottyab.rootbeer.sample`.
5. L'execution de `android root disable`.
6. La validation visuelle dans l'application avec le passage de `ROOTED*` a `NOT ROOTED`.

## Arborescence du depot

```text
.
├── README.md
└── assets/
    └── screenshots/
        ├── 01-environment-versions.png
        ├── 02-install-objection.png
        ├── 03-objection-help-version-command.png
        ├── 04-device-abi-x86-64.png
        ├── 05-push-frida-server-chmod.png
        ├── 06-start-frida-server.png
        ├── 07-adb-port-forward.png
        ├── 08-frida-process-list-rootbeer.png
        ├── 09-rootbeer-before-bypass-rooted.png
        ├── 10-objection-android-root-disable.png
        └── 11-rootbeer-after-bypass-not-rooted.png
```

## Note ethique

Ce travail est realise dans un cadre de lab de securite mobile, sur une application de demonstration. Les techniques presentees doivent etre utilisees uniquement dans un environnement autorise.
