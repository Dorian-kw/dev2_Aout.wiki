# Exemple POO en Python : Mini gestionnaire de Zoo

Petit code montrant plusieurs principes de la **Programmation Orientée Objet (POO)** en Python :

Classe et objet, avec Animal, Zoo, etc.

Constructeur et attributs d’instance avec nom, age, _regime_alimentaire.

Encapsulation avec l’attribut protégé.

Méthodes d’instance comme manger ou crier.

Héritage des classes animales.

Polymorphisme avec la méthode crier redéfinie différemment.

Composition avec le zoo qui contient plusieurs animaux. »
## Code

```python
class Animal:
    def __init__(self, nom, age, regime_alimentaire):
        self.nom = nom
        self.age = age
        self._regime_alimentaire = regime_alimentaire  

    def manger(self):
        return f"{self.nom} mange {self._regime_alimentaire}."

    def crier(self):
        return f"{self.nom} pousse un cri."


class Lion(Animal):
    def crier(self):
        return f"{self.nom} rugit puissamment !"


class Perroquet(Animal):
    def crier(self):
        return f"{self.nom} dit : 'Bonjour !'"


class Serpent(Animal):
    def crier(self):
        return f"{self.nom} siffle : Sssss..."


class Zoo:
    def __init__(self, nom):
        self.nom = nom
        self.animaux = []  # composition : le zoo contient des animaux

    def ajouter_animal(self, animal):
        self.animaux.append(animal)

    def nourrir_tous(self):
        return [animal.manger() for animal in self.animaux]

    def faire_crier_tous(self):
        return [animal.crier() for animal in self.animaux]


# --- Programme principal ---
if __name__ == "__main__":
    # Création du zoo
    mon_zoo = Zoo("Parc Safari")

    # Création d'animaux
    simba = Lion("Simba", 5, "viande")
    coco = Perroquet("Coco", 2, "graines")
    nagini = Serpent("Nagini", 4, "petits rongeurs")

    # Ajout au zoo
    mon_zoo.ajouter_animal(simba)
    mon_zoo.ajouter_animal(coco)
    mon_zoo.ajouter_animal(nagini)

    # Nourrir tous les animaux
    print("=== Nourrir les animaux ===")
    for action in mon_zoo.nourrir_tous():
        print(action)

    # Faire crier tous les animaux (polymorphisme)
    print("\n=== Cris des animaux ===")
    for cri in mon_zoo.faire_crier_tous():
        print(cri)
