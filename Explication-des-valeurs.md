#Définition
Soit '1x1' la clé du dictionnaire [`grille`](https://github.com/IAmFrench/Demineur/wiki/Fonction-modgrille#variables) ayant pour valeur la liste suivante`[1,3,5,7,0]` 

L'explication des valeurs de la liste se fait en 2 partie :
##Partie 1 : [1,3,5,7...]
Vous l'avez compris la partie 1 porte sur les 4 premiers éléments de la liste.    
Une case a plusieurs propriété, elle peux contenir une bombe, l'utilisateur peut y placer dessus soit un point d'interrogation soit un drapeau et la case peut être visible ou non.    
Nous allons détaillé ci-dessous les différentes propriété des cases avec deux exemples:    
>**Exemple n°1** :  
>`li=[1,3,4,7]`    

>**Exemple n°2** :    
>`li=[0,2,5,6]`

###Bombe
Cette élément est défini sur le 1er élément (`li[0]`) de la liste.    
Cette propriété est soit vraie soit fausse :
####Vraie
Cet élément portera donc la valeur de `0`.   
`li=[`**`0`**`,2,5,6]` (exemple 2)
####Faux
Cet élément portera donc la valeur de `1`.    
`li=[`**`1`**`,3,4,7]` (exemple 1)

##Drapeau

Cette propriété est soit vraie soit fausse :
###Vrai
Cet élément portera donc la valeur de `2`.    
`li=[0,`**`2`**`,5,6]` (exemple 2)
###Faux
Cet élément portera donc la valeur de `3`.    
`li=[1,`**`3`**`,4,7]` (exemple 1)
## interrogation

Cette propriété est soit vraie soit fausse :
###Vrai
Cet élément portera donc la valeur de `4`.    
`li=[1,3,`**`4`**`,7]` (exemple 1)
###Faux
Cet élément portera donc la valeur de `5`.    
`li=[0,2,`**`5`**`,6]` (exemple 2)
##Visibilité

Cette propriété est soit vraie soit fausse :
###Vrai
Cet élément portera donc la valeur de `6`.    
`li=[0,2,5,`**`6`**`]` (exemple 2)
###Faux
Cet élément portera donc la valeur de `7`.    
`li=[1,3,4,`**`7`**`]` (exemple 1)

L'exemple 1 `li=[1,3,4,7]`est une case qui n'a ni bombe(`1`) ni drapeau(`3`), qui as une interrogation(`5`) et qui est masqué(`7`).
L'exemple 2 `li=[0,2,5,6]`est l'inverse : une case qui a une bombe(`0`), un drapeau(`2`), n'as pas d'interrogation(`5`) et qui est visible(`6`).



> ##Pourquoi nous n'avons pas utilisé True ou False ?
> Et bien c'est assez simple, on se serait alors retouvé avec des cases ayant pour propriété Juste des True et False. Comme dans cet exemple : `li=[True,False,False,True...]`
>C'est donc pour un confort de lisibilité que les propriétés portent simplement des chiffres

##Partie 2 : [...,0]
Cette partie porte sur le dernier élément de la liste.    
Ce chiffre représente le nombre de bombes autours de la case donné    
([en savoir plus sur le fonctionnement de la répartition des bombes?]())    

[A FINIR]


>([Qui m'a édité ?](https://github.com/IAmFrench/Demineur/wiki/Explication-des-valeurs/_history))