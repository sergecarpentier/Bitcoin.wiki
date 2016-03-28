#Générer une clé privée

Avec la version de l'algorithme ECDSA utilisée par Bitcoin, une clé privée est simplement un nombre entier compris entre 1 et 115792089237316195423570985008687907852837564279074904382605163141518161494337

[Courbes elliptiques (1)](https://fr.wikipedia.org/wiki/Courbe_elliptique) 
[Courbes elliptiques (2)](http://www.miximum.fr/blog/cryptographie-courbes-elliptiques-ecdsa/)


    >>>> import random
    >>>> N = 115792089237316195423570985008687907852837564279074904382605163141518161494337
    >>>> privkey = random.randint(1, N - 1)
    >>>> print privkey

> 10825183855569699615612956154973436540544411347115782353877158506162686157132
