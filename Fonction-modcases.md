#modcases
[lien dernière version du fichier](https://github.com/IAmFrench/Demineur/blob/master/modcases.py)
##Description
Ce module permet de remplir la grille `grille` des différentes cases.    
De plus ce module contient la fonction gr() qui sera expliqué à la suite de ce document

##Variables
> ce module ne contient pas de variables

##Fonctions
### `cases(xgrille,ygrille)`
####Description
Cette fonction permet de remplir la grille, elle prend comme arguments [`xgrille`](https://github.com/IAmFrench/Demineur/wiki/Fonction-modgrille#variables) et [`ygrille`](https://github.com/IAmFrench/Demineur/wiki/Fonction-modgrille#variables).

Après son exécution, la fonction aura créer [`xgrille`](https://github.com/IAmFrench/Demineur/wiki/Fonction-modgrille#variables)x[`ygrille`](https://github.com/IAmFrench/Demineur/wiki/Fonction-modgrille#variables) cases.

Ces cases sont stockés dans le dictionnaire sous forme de clé ayant comme encodage : 
`"'xgrille'x'ygrille'"`

#####exemple :  
> pour `xgrille = 1` et `ygrille = 2`

> `'1x2'`    

#####remarque :
xgrille et ygrille sont des entiers or la clé est une chaîne de caractère.   
Le code utilisé pour convertir un entier en chaîne de caractère est `str()` tel que ci-dessous :    
> `str(x)+'x'+str(y)`    


Ces clés ont toutes la même valeur associé par défaut :
> `[1,3,5,7,0]`

Cette liste est décrite plus en détail dans la page qui lui est associé :    
[Explication des valeurs](https://github.com/IAmFrench/Demineur/wiki/Explication-des-valeurs)


####Exemples
#####Initialisation :
> `cases(1,2)`

#####résultat :
> `grille{ '1x1' = [1,3,5,7,0];`    
> `        '1x2' = [1,3,5,7,0];}`

##Références
> * [Dictionnaire - OpenClassrooms](http://openclassrooms.com/courses/apprenez-a-programmer-en-python/les-dictionnaires-2)
```
"""
>>
    Rappels
>>
"""
"""
Rappel (o=oui/n=non):
    obombe=0
    nbombe=1
    odrapeau=2
    ndrapeau=3
    ointerro=4
    ninterro=5
    ovisible=6
    nvisible=7
    chiffre=un entier entre -1 et 7 (nb de bombe-1) ou -2 si il y a une bombe.
"""
```