# 🔩 Documentation technique – Mécanique

## 🏗️ 2.1 Architecture globale

Le Gimbus2000 repose sur une architecture à **trois degrés de liberté** : roll, pitch et yaw. Chaque axe est articulé et isolé pour permettre une stabilisation optimale.

### 2.1.1 La base

- Point d’ancrage structurel
- Support du Raspberry Pi pour un câblage court et une meilleure maniabilité

### 2.1.2 Le manche

- Relie la base aux bras articulés
- Intègre l’IMU et le contrôleur OpenRB
- Optimisé pour une bonne répartition des masses

### 2.1.3 Les bras

- Trois bras montés en série
- Mouvement autour de chacun des axes
- Forme étudiée pour permettre le dégagement et une stabilité maximale

## 🧱 2.2.1 Impression 3D & assemblage

- Matériau : PLA
- Paramètres recommandés :  
  `3 murs, 5 plafonds, 3 planchers, 8% de remplissage cubique`
- Pas de support pour la poignée, la base et le support caméra  
  Supports requis pour les bras (près de la base)

### 🔧 Assemblage

1. Installer le contrôleur et l’IMU dans la poignée
2. Fixer le premier moteur (XM430)
3. Monter le premier bras
4. Répéter pour le second bras
5. Installer le XL430 en bout de chaîne avec la caméra

## 📐 Dessins techniques

*(Insérer ici ou lier les fichiers STL/dessins techniques)*

- [Lien vers dessins techniques](#)
- [Fichiers STL](Gimbus 2000/Mecatronique/V4)
