# Programmation Objet #

La programmation orientée objet (POO) organise le code en "objets" qui regroupent des données et des actions liées. Cela permet de mieux structurer le code, de le rendre plus facile à réutiliser et à étendre.

Explication simple de programmation objet : c'est comme un modèle de CV auquel chacun apporte sa variante de ce même modèle

La programmation objet regroupe les données et les actions

## Définir une classe ##

Pour définir une classe il faut faire la commande suivante :

`class Voiture:`

Je viens de définir une classe qui s'appelle Voiture (c'est comme si on venais crée le modèle et le plan la voiture), il faut toujours attribuer une majuscule et finir par 2 petits points.

## Créer un objet (Instance) ##

Pour créer un objet sur python il faut forcément avoir crée une classe avant, dans mon cas j'ai déjà une classe que j'ai nommé Voiture je peux donc crée autant objet que je veux avec la commande suivante :

`ma_voiture = Voiture()`

Dans l'exemple au dessus ma_voiture est l'objet et Voiture() à appeler grâce au parenthèse la classe voiture ce qui a permit de créer objet ma_voiture !

## Le constructeur init ##

__init__ est une fonction définit par python qui permet initialiser un objet à chaque fois que on en crée un dans une classe, il s'exécute automatiquement à chaque fois que l'on crée un objet.

```class Voiture:

    def __init__(self, couleur, marque):

        # Ces instructions s'exécutent automatiquement

        print(f"Création d'une voiture {marque} {couleur}")

        self.couleur = couleur  # Stocke la couleur

        self.marque = marque    # Stocke la marque

        self.vitesse = 0        # Initialise la vitesse à 0

 # Création d'objets (appel de la classe)

 ma_voiture = Voiture("rouge", "Renault")

 # __init__ s'exécute automatiquement

 # Affiche : "Création d'une voiture Renault rouge"

 # ma_voiture.couleur = "rouge"

 # ma_voiture.marque = "Renault"

 # ma_voiture.vitesse = 0"

 ta_voiture = Voiture("bleue", "Peugeot")

 # __init__ s'exécute à nouveau pour ce nouvel objet
```

Dans l'exemple au dessus, on paramètres la couleur et la marque de la voiture à chaque fois que l'on crée un objet dans la classe voiture et on les stocks, le constructeur peux disposer d'un nombre quelconque de paramètres ou éventuellement aucun.

## Paramètres Self ##

Le paramètres Self permet accéder à ses propres données.

