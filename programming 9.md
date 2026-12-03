---
type: "[[Lectures]]"
course:
date:
week:
---

# programming 9

## Main Idea


## Notes

tabela tipa Student(), ki vsebuje kazalce tipa Student() - na nek nacin dobim tabelo z podatki razlicnih tipov

Hierarhija likov
vsi kazalci morajo biti skupnega nadtipa(Lik)


Abstraktna metoda
abstrakten razred - ne moremo izdelovati njegovih objektov

metod ploscina in obseg nam ni treba redefinirati, ker se podedujeta od razreda Pravokotnik

dedovanje na izpitu nas muci

to ne dela
```java
private static Pravokotnik pravokotnikZNajvecjoSirino(Lik[] liki) {
        Pravokotnik najPravokotnik = null;

        for (Lik lik: liki) {
            if (lik.vrsta() == "pravokotnik") {
                double.sirina = lik.vrniSirino();
                if (sirina > najPravokotnik.vrniSirino()) {
                    najPravokotnik = lik;
                }
            }
        }
    }
```

```java
String a = ...;
String b = ...;

...

if (a == b) {
	...
}



```

iztovetnost in enakost ni isto!!!

```java
lik.vrsta().equals("pravokotnik")
```

nize pregledamo z metodo equals


instanceof
kazalec instance of Razred
ni vazno tip kazalca, ampak kam kaze


Izrecna pretvorba tipa

potrebujemo ko imamo kazalec nekega nadtipa(Lik), za katerega vemo da kaze na objekt podtipa (Pravokotnik). 

pravilo: prevajalnik pusti pretvorbe, ce je ciljni tip enak izvornemu tipu, ali nadtip ali podtip

## Code




'''

'''

### Example



## Questions

- [ ] 

## Connections


## Sources
