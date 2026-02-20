# Présentation de python

python est un langage de programmation open source, utilisé dans divers domaines tels que le dév  de logiciel, l'analyse de donnée et le machine learning

# Installation IDE ( environnement de dev intégrer )

Un IDE est une application logiciel qui regroupe tous les outils nécessaire pour le dév de logiciel

# Installation de PyCharmMiscProject 

1. On vas sur leurs site officielle 
2. On installe pour notre système ( Windows, macOS, Linux)
3. On double clique pour lance le .exe de Pycharm et on suis la procédure d'installation
4. On commence a codé

# Présentation de Github

L’utilité première de GitHub, c’est de gérer et collaborer sur du code source grâce au système de contrôle de version Git.
 
# Lien utile 

[Github](https://github.com/)

[Pycharm](https://www.jetbrains.com/fr-fr/)

[Mémento python 3](https://scouv.lisn.upsaclay.fr/python-memento/memento-python3-fr-latest.pdf)

- Types de Base : **int, float, bool, str, bytes**

- Types Conteneurs : **lis, tuple, str, bytes, dict, set, frozenset**

- Identificateurs : 

**◽ accents possibles mais a eviter**

**◽ mots cles du langage interdits**

**◽ distinction casse min/MAJ**

- Variables & Affectation : **x=, a=b=c=x, y,z,r=x, a,b=b,a, a,b=seq, a,b=seq, x+=3, x-=2, x=None, del x

- Conversions : **int("x"), int("xf",x), int (x.x),float("x"), round(x), bool(x), str(x), chr(x), repr(x)bytes([xx,x]), list("abc"), dict(["un","deux"]), set (["un","deux"])** 

- Indexation conteneurs séquences : **1st, len(lst), del ist,**

- Logique booléenne : **a and b, a or b, not a**

- Bloc d'instructions : **indentation représenté par des espaces**

- Imports modules : **import,from**

- Instruction Concordance : **match,case**

- Maths **abs,round,pow,sin,cos,sqrt,log,ceil,floor**

- Exceptions sur Erreurs **raise,try,except**

- Instruction Boucle Conditionnelle **while**

- Contrôle de boucle **break,continue,else**

- Instruction Boucle Itérative **for in,if**

- Affichage **print**

- Saisie **input**

- Opérations Génériques sur Conteneurs **len (c),min(c),max(c),sum(c),sorted(c),enumerate (c),zip(c1,c2),all(c),any(c),reversed(c),c.index,c*5, c,count(val)**

- Séquences d'Entiers **range([début],fin,[,pas])**

- Opérations sur Listes **lst.append,lst.extend,lst.insert,lst.remove,lst.pop,lst.sort**

- Définition de Fonction **def,return,global,tuple,dict**

- Opérations sur Dictionnaires **d.clear(),d.keys(),d.values(),d.items(),d.pop(),d.popitem(),d.get(),d.setdefault()**

- Opérations sur Ensembles **s.update(),s.copy(),s.add(),s.remove(),s.discard(),s.clear(),s.pop()**

- Appel de fonction **r = fct()**

- Opérations sur chaines **s.startswith(),s.endswith(),s.count(),s.index(),s.is...(),s.isalpha(),s.strip(),s.partition(),s.find(),s.upper(),s.lower(),s.title(),s.swapcase(),s.casfold(),s.cappitalize(),s.center(),s.1just(),s.rjust(),s.zfill(),s.encode(),s.split(),s.join(),s.removeprefix(),s.removesuffix(),s.format()**

- Fichiers **f = open, f.write(),f.writelines(),f.read(),f.readlines(),f.readline(),f.close(),f.flush(),f.truncate(),f.tell(),f.seek()**

# Exemple de programme 

nom = input("Quel est ton nom ? ")
print("Bonjour, " + nom + " !")

# Programmation objet

**LES RAISON DE LA PROGRAMMATION OBJET**

La programmation orientée objet (POO) organise le code en "objets" qui regroupent des données et des actions liées. Cela permet de mieux structurer le code, de le rendre plus facile à réutiliser et à étendre.

**Explication simple de programmation objet** : c'est comme un model de CV auquel chacun apporte ca variante de ce même model 

La programmation objet regroupe les donné et les actions

**EXEMPLE RAPIDE**

class class Chien:
    
    def __init__(self, nom, age):
       
        self.nom = nom
       
        self.age = age
    
    def aboyer(self):
        
        print(f"{self.nom} dit: Woof!")Chien:
    
    def __init__(self, nom, age):
       
        self.nom = nom
       
        self.age = age
    
    def aboyer(self):
        
        print(f"{self.nom} dit: Woof!")

# Utilisation
rex = Chien("Rex", 3)

max = Chien("Max", 5)

rex.aboyer()  # Rex dit: Woof!

max.aboyer()  # Max dit: Woof!

print(f"{rex.nom} a {rex.age} ans")  # Rex a 3 ans









