## Introduction : Présentation générale de la classe et des objectifs.
La class Fraction permet d'effectuer différent calcul entre deux fractions. Les opérateurs ont été surchargés pour faciliter l'écriture de tests dans le bloc "__main__". Il y a aussi différents tests qui permettent de vérifier différentes règles qui concerne les fractions comme le dénominateur doit être différent de 0, etc. Cette version est la première donc il se peut qu'elle ne soit pas parfaite.
## Historique des modifications : Liste des changements depuis la dernière version.
Première soumission donc pas de nouveau changement par rapport à une ancienne version, hormis la version initiale donnée.
## Lien vers la spécification :
https://github.com/Saint-Patic/DEV2/blob/main/specs.txt
## Lien vers l'implémentation : URL vers le fichier Python de la classe.
https://github.com/Saint-Patic/DEV2/blob/main/fraction.py
## Code de test : Code du bloc if __name__ == "__main__".
```python
if __name__ == "__main__":
    fract1 = Fraction(5, 4)
    fract2 = Fraction(1, 2)
    exposant = 3

    # ------------------ Textual representations ------------------

    print(fract1)
    print(fract2)
    print(fract1.as_mixed_number())
    print(fract2.as_mixed_number(),"\n")

    # ------------------ Operators overloading ------------------

    print(f"Addition : {fract1.numerator}/{fract1.denominator} + {fract2.numerator}/{fract2.denominator} = {fract1 + fract2}")
    print(f"Soustraction : {fract1.numerator}/{fract1.denominator} - {fract2.numerator}/{fract2.denominator} = {fract1 - fract2}")
    print(f"Multiplication : {fract1.numerator}/{fract1.denominator} * {fract2.numerator}/{fract2.denominator} = {fract1 * fract2}")
    print(f"Division : {fract1.numerator}/{fract1.denominator} / {fract2.numerator}/{fract2.denominator} = {fract1 / fract2}")
    print(f"Soustraction : ({fract1.numerator}/{fract1.denominator})^{exposant} = {fract1 ** exposant}")
    print(f"Egalité : {fract1.numerator}/{fract1.denominator} == {fract2.numerator}/{fract2.denominator} = {fract1 == fract2}")
    print(f"Décimale de {fract1.numerator}/{fract1.denominator} = {fract1.__float__()}")
    print(f"Décimale de {fract2.numerator}/{fract2.denominator} = {fract2.__float__()}","\n")

    # ------------------ Properties checking ------------------

    print(f"Check if {fract1.numerator}/{fract1.denominator} value is 0 : ", fract1.is_zero())
    print(f"Check if {fract1.numerator}/{fract1.denominator} is integer : ", fract1.is_integer())
    print(f"Check if the absolute value of {fract1.numerator}/{fract1.denominator} is < 1 : ", fract1.is_proper())
    print(f"Check if {fract1.numerator}/{fract1.denominator} numerator is 1 in its reduced form : ", fract1.is_unit())
    print(f"Check if {fract1.numerator}/{fract1.denominator} and {fract2.numerator}/{fract2.denominator} differ by a unit fraction : ", fract1.is_adjacent_to(fract2))
```

## Vidéo de démonstration : URL vers la vidéo.
https://youtu.be/M1N-8ZT5AZo
