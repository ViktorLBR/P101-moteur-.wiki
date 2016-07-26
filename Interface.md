L'interface du P101 utilisera des slots, sortes de drapeaux pouvant prendre différentes valeurs. Il peut leur être associé des fonctions callback pour : 
1. un changement de valeur
2. une valeur constante
3. une valeur fixe
4. une non-valeur
5. chaque cycle

# Classe Slot
Gère le slot et les différentes fonctions callback sur des nombres entiers signés.

## Slot::Set(int valeur)
Permet de changer la valeur du slot.

## Slot::Get()
Retourne la valeur du Slot.

## Les callback
Les fonctions callback sont de type 

### Slot::ExecCallback(int type)
Exécute les fonctions callback en fonction du type (de 1 à 5 précisé plus haut) d'évènement.

### Slot::Enregistrer(int type, fontion)
Enregistre la fonction callback.