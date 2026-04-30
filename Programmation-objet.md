# Programmation Objet #

La programmation orientée objet (POO) organise le code en "objets" qui regroupent des données et des actions liées. Cela permet de mieux structurer le code, de le rendre plus facile à réutiliser et à étendre.

Explication simple de la programmation objet : c'est comme un modèle de CV auquel chacun apporte sa variante de ce même modèle.

La programmation objet regroupe les données et les actions.

## Définir une classe ##

Pour définir une classe, il faut faire la commande suivante :

`class Voiture:`

Je viens de définir une classe qui s'appelle Voiture (c'est comme si on venait de créer le modèle et le plan de la voiture). Il faut toujours attribuer une majuscule et finir par deux petits points.

## Créer un objet (Instance) ##

Pour créer un objet en Python, il faut forcément avoir créé une classe avant. Dans mon cas, j'ai déjà une classe que j'ai nommée Voiture. Je peux donc créer autant d'objets que je veux avec la commande suivante : 

`ma_voiture = Voiture()`

Dans l'exemple ci-dessus, `ma_voiture` est l'objet, et `Voiture()` permet d'appeler la classe Voiture à l'aide des parenthèses, ce qui permet de créer l'objet ma_voiture !

Le constructeur `__init__`

`__init__` est une fonction définie par Python qui permet d'initialiser un objet à chaque fois que l'on en crée un dans une classe. Elle s'exécute automatiquement chaque fois que l'on crée un objet.

```````class Voiture:```````

    ````def __init__(self, couleur, marque):````

        ````# Ces instructions s'exécutent automatiquement````

        ````print(f"Création d'une voiture {marque} {couleur}")````

        ````self.couleur = couleur  # Stocke la couleur````

        ````self.marque = marque    # Stocke la marque````

        ````self.vitesse = 0        # Initialise la vitesse à 0````

````# Création d'objets (appel de la classe)````

````ma_voiture = Voiture("rouge", "Renault")````

````# __init__ s'exécute automatiquement`````

````# Affiche : "Création d'une voiture Renault rouge"````

````# ma_voiture.couleur = "rouge"````

````# ma_voiture.marque = "Renault"````

````# ma_voiture.vitesse = 0````

````ta_voiture = Voiture("bleue", "Peugeot")````

````# __init__ s'exécute à nouveau pour ce nouvel objet`````

Dans l'exemple ci-dessus, on paramètre la couleur et la marque de la voiture chaque fois que l'on crée un objet dans la classe Voiture et on les stocke. Le constructeur peut disposer d'un nombre quelconque de paramètres ou éventuellement aucun.

## Paramètre self ##

Le paramètre self permet d'accéder à ses propres données. Il est nécessaire dans toutes les méthodes de la classe pour manipuler les attributs de l'instance de l'objet.