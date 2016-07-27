L'interface du P101 utilisera des slots, sortes de drapeaux pouvant prendre différentes valeurs. Il peut leur être associé des fonctions callback pour : 
1.un changement de valeur
2.une valeur constante
3.une valeur nulle
4.une valeur non nulle
5.chaque cycle

# Classe BSlot
Gère le slot et les différentes fonctions callback sur des nombres entiers signés.
* BSlot::Set(int valeur) :
Permet de changer la valeur du slot.
* BSlot::Get() :
Retourne la valeur du Slot.
* BSlot::Variation() :
Est exécutée par Slot::Cycle() quand la valeur du slot varie.
* BSlot::Constant() :
Est exécutée par Slot::Cycle() quand la valeur du slot est constante.
* BSlot::Vrai() :
Est exécutée par Slot::Cycle() quand la valeur n'est pas nulle.
* BSlot::Faux() :
Est exécutée par Slot::Cycle() quand la valeur est nulle.
* BSlot::Normal() :
Est exécutée systématiquement par Slot::Cycle(). 
* BSlot::Cycle() :
Se charge d'exécuter les différentes méthodes. Met à jour le booléens BSlot::valeur_constante.
* BSlot::valeur_constante :
Booléen, vrai = constant faux = variant
* BSlot::valeur :
Int, valeur du slot.

