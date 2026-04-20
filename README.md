#  Lab 19 – Snake 


## 🎯 Objectif

Exploiter une vulnérabilité de désérialisation SnakeYAML dans une application Android pour instancier la classe `BigBoss` et récupérer le flag via logcat.

---

## 🛠️ Outils utilisés

| Outil | Usage |
|-------|-------|
| [apktool](https://apktool.org/) | Décompilation / Recompilation APK |
| [JADX](https://github.com/skylot/jadx) | Analyse statique du code Java |
| [uber-apk-signer](https://github.com/patrickfav/uber-apk-signer) | Signature APK avec debug keystore |
| adb | Communication avec l'émulateur Android |

---

## 📱 Étape 1 – Récupération de l'APK

```bash
adb shell pm path com.pwnsec.snake
adb pull /data/app/.../base.apk snake_real.apk
```

---

## 🔍 Étape 2 – Analyse statique avec JADX

### Classe `BigBoss`

<img width="1405" height="971" alt="5" src="https://github.com/user-attachments/assets/849aded6-aa2e-4521-bf05-eb6aed42c88f" />

- Prend une `String` en paramètre
- Compare avec `"Snaaaaaaaaaaaaaake"` (16 x 'a')
- Si égal → appelle `hexToAscii()` → log le flag avec le tag `BigBoss`

### Classe `MainActivity`

<img width="1483" height="868" alt="6" src="https://github.com/user-attachments/assets/8cad3f98-db39-49e5-87c9-85078b70dfee" />

- **`isDeviceRooted()`** → 4 méthodes de détection root
- **`C()`** → lit l'Intent extra `SNAKE`, si = `"BigBoss"` → parse `/sdcard/Snake/Skull_Face.yml` avec SnakeYAML

---

## 🔧 Étape 3 – Décompilation et patch Smali

### Décompilation

```bash
java -jar apktool_3.0.2.jar d snake_real.apk -o snake_smali
```

<img width="1270" height="555" alt="2" src="https://github.com/user-attachments/assets/beb1a35c-a23d-4f1b-999c-591aeae417ea" />

### Patch de `isDeviceRooted`

Avant (code original) :

```java
public static boolean isDeviceRooted(Context context) {
    return checkForDangerousBinaries() || checkForRootManagementApps(context) 
        || checkForWritableSystem() || checkForRootShell();
}
```

Après (patch Smali) :

```smali
.method public static isDeviceRooted(Landroid/content/Context;)Z
    .locals 1

    const/4 p0, 0x0

    return p0
.end method
```


## ✍️ Étape 4 – Signature de l'APK

```bash
java -jar uber-apk-signer.jar --apks snake_patched.apk
```

<img width="1458" height="667" alt="3" src="https://github.com/user-attachments/assets/502e1c89-284e-4cdc-bd82-eb0e3ac56528" />

---

## 📲 Étape 5 – Installation

```bash
adb uninstall com.pwnsec.snake
adb install snake_patched-aligned-debugSigned.apk
```

<img width="1553" height="265" alt="4" src="https://github.com/user-attachments/assets/d475caf0-bdb7-45fa-a868-b75791283584" />

---

## 💣 Étape 6 – Création du payload YAML

```bash
adb shell mkdir -p /sdcard/Snake
adb push Skull_Face.yml /sdcard/Snake/Skull_Face.yml
```

Contenu de `Skull_Face.yml` :

```yaml
!!com.pwnsec.snake.BigBoss ["Snaaaaaaaaaaaaaake"]
```

<img width="1325" height="49" alt="7" src="https://github.com/user-attachments/assets/ccf30cd4-20b1-40ee-9d3f-3a42ebd2530f" />

---

## 🚀 Étape 7 – Lancement avec l'Intent

```bash
adb shell am start -n com.pwnsec.snake/.MainActivity -e SNAKE BigBoss
```

<img width="286" height="561" alt="1" src="https://github.com/user-attachments/assets/1971e53d-5e63-4462-861c-9c8f74bdcd30" />

---

## 🏁 Étape 8 – Récupération du flag

```bash
adb logcat -s BigBoss:I


## 🚩 Flag

```
PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}
```

---

## 📌 Résumé

| Étape | Action |
|-------|--------|
| 1 | Extraction de l'APK depuis l'émulateur |
| 2 | Analyse statique JADX → identification des classes `BigBoss` et `MainActivity` |
| 3 | Patch Smali → bypass `isDeviceRooted()` + correction chemin `Snake` |
| 4 | Recompilation + signature avec debug keystore |
| 5 | Installation de l'APK patché |
| 6 | Création du payload YAML SnakeYAML |
| 7 | Lancement via Intent avec extra `SNAKE=BigBoss` |
| 8 | Récupération du flag via logcat |
