## 🇬🇧 English

⚠️ Work in progress
This diagram is a draft showing the relationships between the elements of the project handled by the server.
Feel free to edit, correct, or expand it as the code evolves.
The goal is to maintain a clear and up-to-date overview of the project’s structure.

---

## 🇫🇷 Français

⚠️ Travail en cours
Ce diagramme est une ébauche représentant les relations entre les éléments du projet pris en charge par le serveur.
N'hésitez pas à le modifier, le corriger ou le compléter selon l’évolution du code.
L’objectif est de garder une vue d’ensemble claire et à jour de la structure du projet.

```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
      title: Relations entre les éléments synchronisés avec le serveur
---
classDiagram
    class Entite["Entité"]
    note for Entite "Tout élément pris en charge par le serveur"
    class Astre
    class Structure
    class Vehicule["Véhicule"]
    class Etre_Vivant["Être Vivant"]
    Entite <|-- Astre
    Entite <|-- Structure
    Entite <|-- Vehicule
    Entite <|-- Etre_Vivant
    class Etoile["Étoile"]
    class Planete["Planète"]
    class Lune
    Astre <|-- Etoile
    Astre <|-- Planete
    Astre <|-- Lune
    class Station
    class Batiment["Bâtiment"]
    Structure <|-- Station
    Structure <|-- Batiment
    class Aerien["Aérien"]
    class Terrestre
    Vehicule <|-- Aerien
    Vehicule <|-- Terrestre
    class Humain
    class Animal
    Etre_Vivant <|-- Humain
    Etre_Vivant <|-- Animal
    class Controle["Contrôlé"]
    class Marionette
    Humain <|-- Controle
    Humain <|-- Marionette
    class Serveur
    class IA["I.A."]
    Marionette <|-- Serveur
    Marionette <|-- IA

```