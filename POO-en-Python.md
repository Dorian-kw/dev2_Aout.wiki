# Exemple POO en Python : Mini gestionnaire de Zoo

Ce petit code montre plusieurs principes de la **Programmation Orientée Objet (POO)** en Python :

- Classe et objet  
- Attributs d’instance et constructeur (`__init__`)  
- Méthodes d’instance  
- Encapsulation (attribut protégé avec `_`)  
- Héritage  
- Polymorphisme (redéfinition de méthodes)  
- Composition (un Zoo contient plusieurs Animaux)  

---

## Code

```python
class Animal:
    def __init__(self, nom, age, regime_alimentaire):
        self.nom = nom
        self.age = age
        self._regime_alimentaire = regime_alimentaire  # attribut protégé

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
