# 💻 Documentation technique – Informatique

## 🎮 2.2.3 Modes d'opération

- **Mode stabilisation** (caméra stable malgré les mouvements)
- **Mode manuel** (contrôle par l’utilisateur via HMI)
- **Mode suivi d’objet** (tracking par vision artificielle)

---

### 🎯 2.2.3.1 Stabilisation

- Lecture des angles d’Euler avec GY-521 + `MPU6050_light`
- Filtre complémentaire intégré à la librairie
- Utilisation des quaternions :
  - Pour éviter les gimbal locks
  - Calculs robustes des corrections à appliquer

#### 📌 Fonctions principales :

- `updateMotorPosition()` : calcule les corrections pour chaque moteur
- `eulerToQuaternion()` : convertit les angles d’Euler en quaternions

---

### 🖥️ 2.2.3.2 Interface utilisateur HMI

- Codée en **PySide6** (Qt pour Python), exécutée sur Raspberry Pi 5
- Deux écrans :
  - **HDMI0** : panneau de contrôle (photos, vidéos, sélection des modes)
  - **HDMI1** : retour vidéo caméra

#### 🎛️ Fonctionnalités

- Sélection du mode (manuel, stabilisation, home, suivi)
- Entrée d’angles en mode manuel (-180 à 180°)
- Détection d’objet configurable avec facteur de confiance (potentiomètre)
- Communication série bidirectionnelle à 10 Hz

---

### 🎯 2.2.3.3 Suivi d'objet (YOLOv8)

- Implémentation dans l’interface HMI (Python)
- Modèle YOLOv8 (Ultralytics) converti en **NCNN**
- Traitement sur Raspberry Pi 5 :
  - Résolution 320x320 px
  - Débit : 15 à 30 FPS

#### 🔄 Fonctionnement

1. Capture image par caméra
2. Traitement YOLOv8
3. Détection et centrage de l’objet sélectionné
4. Calcul des angles à corriger (trigonométrie avec FOV)
5. Transmission à l’Arduino via port série
6. Lissage des angles (filtre RII)
7. Mouvements moteurs Pitch + Yaw

## 📉 Schéma bloc (vision, HMI, contrôle moteur)

![image](https://github.com/user-attachments/assets/76f49596-05ac-4cc3-912c-775d70f65f0a)

