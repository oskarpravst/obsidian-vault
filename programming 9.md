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
```java
public class TestLik {
    public static void main(String[] args) {
        Lik l = new Pravokotnik(1.0, 2.0);
        Pravokotnik p = (Pravokotnik) l;
        String s = (String) l;
    }
}

TestLik.java:5: error: incompatible types: Lik cannot be converted to String
        String s = (String) l;
                            ^
	1 error
```

```java
to je neuporabno ampak se prevede 
Pravokotnik q = new Pravokotnik(3.0, 4.0);
        Lik t = (Lik) q;
```

na izpitu:
```java
Kvadrat k = (Kvadrat) l;
Kvadrat je podtip lika
pri izvajanju pa je ClassCastExeption
```

Razred Object

nadrazred vseh razredov v javi

```java
int[] t = ...;
Object o = t;

```

object ima veliko metod, zanimajo nas:
- public String toString()
- public boolean equals(Object obj)
- public int hashCode()

Metoda toString

vrne niz, ki vsebuje 3 stvari - tip objekta, @, neka stevilo ki se zracuna na podlagi pomnilniskega naslova

```java
jshell> int[] t = {1, 2, 3};
t ==> int[3] { 1, 2, 3 }

jshell> System.out.println(t.toString());
[I@17f052a3

```

metoda ki sprejme tip Object lahko ji damo vse (razen primitivne tipe)
to smo naredili z v Cas


Metoda equals
primerja dva objekta med sabo- primerjanje ali imasta kazalca isto vrednost 

```java
a == b
a.equals(b)
```
dobili bomo isto stvar

lahko pa metodo equals redefiniramo
```java
@Override
public boolean equals(Object obj) {
	if (this == obj) {
		return true;
	}
	if (!(obj instanceof Cas)) {
		return false:
	}
	Cas drugi = (Cas) obj; // zdej lahko dostopam do atributov tipa cas
}
```


za tabele to ne velja
```java
jshell> int[] a = {1, 2, 3};
a ==> int[3] { 1, 2, 3 }

jshell> int[] b = {1, 2, 3};
b ==> int[3] { 1, 2, 3 }

jshell> a == b;
$3 ==> false

jshell> a.equals(b);
$4 ==> false
```

Metoda hashcode

 ```java
 
 Object a = new Object();
 a.toString()
 
 a.hashCode()
 
 
 ```


hashcode se izracuna na podlagi pomnilniskega naslova - z njim je povezana
```java

public int hashCode() {
	return 60 ** this.ura + this.minuta;
}

```

bolj splosna :

hash code po atributih in vtezi(prastevila)
prastevila, da je manjsa verjetnost da bi dobili isti rezultat


```java
public class TestObject {
    public static void main(String[] args) {
        Object[] objekti = {
            new Cas(10, 20),
            "Dober dan!",
            new int[]{1, 2, 3},
            new Pravokotnik(3.0, 4.0)
        };

        for (Object obj: objekti) {
            System.out.println(obj);
        }
    }
}
```

kje pa so primitivni tipi? niso del te zgodbe

-> ovojni tipi- normalni razredi 


```java
int a = 42;
Integer b = Integer.valueOf(42);
```

samodejno pretvarjanje(auto(un)boxing)

prevajalnik nam tukaj pomaga: 

```java
int a = 20;
Integer c = a; // tukaj da prevajalnik avtomatsko Integer.valueOf(...);
```

```java
int d = c; // tukaj da .intValue();

```

## Code




'''

'''

### Example



## Questions

- [ ] 

## Connections


## Sources
