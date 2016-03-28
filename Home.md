#Générer une clé privée

Avec la version de l'algorithme ECDSA utilisée par Bitcoin, une clé privée est simplement un nombre entier compris entre 1 et 115792089237316195423570985008687907852837564279074904382605163141518161494337

    >>>> import random
    >>>> N = 115792089237316195423570985008687907852837564279074904382605163141518161494337
    >>>> privkey = random.randint(1, N - 1)
    >>>> print privkey
