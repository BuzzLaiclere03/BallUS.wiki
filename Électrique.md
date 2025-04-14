# ⚡ Documentation technique – Électrique

## ⚙️ 2.2.2 Système moteur

- 3 servomoteurs Dynamixel :
  - **Yaw** : XM430 (plus puissant)
  - **Pitch** : XM430
  - **Roll** : XL430
- Contrôleur : OpenRB (compatibilité native Dynamixel)

### 🔢 Justification des choix

- Dynamixel = encodeur intégré + contrôle précis
- Couplage poids/puissance optimal
- Calcul de couple effectué (axe de yaw)

## 🎯 IMU GY-521

- Combinaison gyroscope + accéléromètre
- Positionnée horizontalement au sommet du manche
- Librairie MPU6050_light utilisée pour simplifier le traitement

## 🔌 Alimentation et connexions

- Alimentation commune pour les moteurs
- Communication en série entre OpenRB et Raspberry Pi

## 📊 Schéma bloc de la communication

*(Insérer ici un schéma bloc illustrant la communication entre IMU, moteurs, OpenRB, et Raspberry Pi)*

## 📄 Ressources

- Schéma électrique : [PDF à insérer](#)
- Fiche technique moteurs : [Lien vers datasheet](#)
