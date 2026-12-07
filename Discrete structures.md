---
created: 2026-10-05
tags:
  - note
  - journal
type: "[[Courses]]"
course: "[[Discrete structures]]"
code:
university: FRI
semester: "1"
year: 1
professor: "[[Gašper Fijavž]]"
status: active
---

# Discrete structures

## Overview


## Questions

- [ ] 

Open questions from this course's lectures:

```query
path:Uni [course:"Discrete structures"] task-todo:/\[ \]\s+\S/
```

## Concepts

## Lectures

![[Lectures.base#Course]]

## Exam

1st colloquium (*1. kolokvij*): **2026-12-09**. Recent papers have 4 problems × 25 points in 90 min, with 1 A4 formula sheet and no electronic devices. **Scope** (confirmed at vaje on 2026-12-04): everything up to and including that day's vaje (vaje 9: partial orders, Hasse diagrams, functions). Past papers never had partial orders or functions, so there are no past problems for them; practise them on vaje 9 and zbirka. Relations appear in 4 of the last 6 papers.

### Topics

- Propositional logic: laws, tautology/contradiction, an unknown expression $X$ — [[2026-10-05 - Propositional Logic - 1]], vaje 1–2
- Connectives and complete sets: normal forms, preserving constants, Post's closed classes — [[2026-10-12 - Normal Forms and Complete Sets of Connectives - 2]], vaje 3 (also [[2026-10-29 - Functionally Complete Systems and Closed Classes - 4]] in Digital Circuits)
- Valid arguments (*sklepi*): proof with inference rules, conditional proof (PS), proof by contradiction (RA), counterexample — [[2026-10-19 - Valid Arguments and Inference Rules - 3]], vaje 4
- Predicate logic: equivalent formulas, laws of quantifiers, interpretation as a counterexample, prenex form — [[2026-10-26 - Predicate Formulas, Scope of Quantifiers and Laws of Predicate Logic - 4]], [[2026-11-02 - Prenex Normal Form, Sets and Russell's Paradox - 5]], vaje 5
- Sets: identities and inclusions, equations and systems with an unknown $X$ — [[2026-11-02 - Prenex Normal Form, Sets and Russell's Paradox - 5]], [[2026-11-09 - Set Equations, Cartesian Product and Relations - 6]], vaje 6–7
- Relations: properties, graph, powers $R^n$, equivalence relations and classes — [[2026-11-09 - Set Equations, Cartesian Product and Relations - 6]], [[2026-11-16 - Graph of a Relation, Operations, Closures and Equivalence Relations - 7]], vaje 8
- Partial orders, Hasse diagrams, functions (injective, surjective) — [[2026-11-23 - Partial Orders, Functions and Cardinality of Sets - 8]], vaje 9

### Typical problems

Based on the 1st colloquia 2019–2025 (6 papers, 24 problems). Each paper has 4 problems from these 5 types:

1. **Connectives** (4/6: 2021, 2022, 2023, 2025): a new 2-, 3- or 4-place connective. Which constants does it preserve, express $1$, $p \Rightarrow q$, $p \land q$, … with it, which sets are complete. Or an unknown expression $X(p, q)$ that makes a given expression a tautology/contradiction (2021, 2022).
2. **Valid argument** (5/6: 2019, 2020, 2022, 2023, 2025): the same premises with 2–3 conclusions. Prove the valid ones (often with PS/RA) and find all counterexamples for the others.
3. **Predicate logic** (4/6: 2019, 2020, 2022, 2023): prove two formulas are equivalent with the laws, and give an interpretation (often on $\mathbb{N}$) where two formulas differ or a formula is false.
4. **Sets** (5/6: 2019, 2020, 2021, 2023, 2025): a system of set equations with $X$ (conditions for solvability, all solutions) or a set identity/inclusion with $+$ and $\setminus$ (counterexample, then the extra condition under which it holds).
5. **Relations** (4/6: 2019, 2020, 2021, 2025): properties of a relation given by a rule, equivalence classes ($[0]_R$, how many classes), or powers of a relation from its graph ($R^4$, $R^{2025}$).

Older papers (2009–2018) follow the same pattern.

### Past exams

- 1st colloquia 2019–2025 (no solutions): [[Sources/discrete_structures/stariKolokviji/dsuni-kolokvij-2526-1.pdf|2025/26]], [[Sources/discrete_structures/stariKolokviji/dsuni-kolokvij-2324-1.pdf|2023/24]], [[Sources/discrete_structures/stariKolokviji/dsuni-kolokvij-2223-1.pdf|2022/23]], [[Sources/discrete_structures/stariKolokviji/dsuni-kolokvij-2122-1.pdf|2021/22]], [[Sources/discrete_structures/stariKolokviji/dsuni-k1-2021.pdf|2020/21]], [[Sources/discrete_structures/stariKolokviji/dsuni-k1-1920.pdf|2019/20]]
- 1st colloquia 2009–2018 in one file (no solutions): [[Sources/discrete_structures/stariKolokviji/k1.pdf|k1]]
- 1st colloquia 2004–2008 **with solutions**: [[Sources/discrete_structures/stariKolokviji/stari_kolokviji_1.pdf|stari kolokviji 1]]
- This year's exercise sheets: [[Sources/discrete_structures/stariKolokviji/av01_dsuni_2627.pdf|av01]] … [[Sources/discrete_structures/stariKolokviji/av09_dsuni_2627.pdf|av09]] (av01–02 propositional logic, av03 complete sets, av04 arguments, av05 predicate logic, av06–07 sets, av08 relations, av09 partial orders and functions)
- Solved problems (use these to check yourself): [[Sources/discrete_structures/dszbirka.pdf#page=9|zbirka DS]] (problems: propositional logic p. 9, predicate logic p. 15, sets p. 17, relations p. 21, functions p. 25; solutions from [[Sources/discrete_structures/dszbirka.pdf#page=45|p. 45]])

### Study plan — 1st colloquium

Mock exams are kept unseen until the end: **2023/24** and **2025/26**.

About 3 h a day. **Core** is the daily minimum, **Extra** only when there is time left. "K1 2022/23 #1" means 1st colloquium 2022/23, problem 1. For each day: first reread the notes and redo 1–2 problems you already solved at vaje (so you have a worked solution to follow), then do the past colloquium problems without looking.

- [ ] Fri 12-04 — Connectives and complete sets
	- Core: notes L1–L2; redo vaje 2–3 (laws, complete sets, preserving constants); K1 2022/23 #1, #2; K1 2021/22 #1, #2
	- Extra: k1 2017 #2, k1 2018 #2; zbirka ch. 1 (complete sets)
- [ ] Sat 12-05 — Valid arguments
	- Core: notes L3; redo vaje 4 (PS, RA, counterexamples); K1 2019/20 #1; K1 2020/21 #1; K1 2022/23 #3
	- Extra: k1 2016 #1, k1 2017 #1, k1 2018 #1; 2004 #1 (with solution); start the formula sheet (laws, inference rules, closed classes)
- [ ] Sun 12-06 — Predicate logic and sets
	- Core: notes L4–L6; redo vaje 5 and vaje 7 (set equations); K1 2019/20 #2; K1 2022/23 #4; K1 2019/20 #3; K1 2021/22 #3
	- Extra: K1 2020/21 #2, #3; k1 2017 #3; k1 2014 #4; zbirka ch. 2–3
- [ ] Mon 12-07 — Evening 20:00–24:00 (rescheduled: Sunday's sets and predicate problems were not finished; the mock moves to Tuesday)
	- 20:00–20:50 Sets: redo the system from the whiteboard ($(X \cup A) \cap B = (X \cap B) \cup A$, $A \cup X = B \cap X$) from memory, with the rule for which side may be split; K1 2019/20 #3; K1 2021/22 #3; always finish with a check (*preizkus*)
	- 20:50–21:20 Predicate logic: K1 2022/23 #4 (equivalence with the laws, counterexample on $\mathbb{N}$)
	- 21:20–21:30 Break
	- 21:30–22:00 Notes L6–L8 (relations, equivalence relations, partial orders, functions): definitions and properties only
	- 22:00–23:00 Relations: vaje 8 #3 (equivalence classes); vaje 9 #2 (Hasse diagram) and #3 (injective/surjective); K1 2019/20 #4; K1 2020/21 #4
	- 23:00–23:45 Formula sheet (A4): laws, inference rules, closed classes, which side of an inclusion may be split, properties of relations
	- 23:45 Stop, sleep
- [ ] Tue 12-08 — **Mock 1: 2023/24** in the morning and **Mock 2: 2025/26** in the afternoon (90 min each, without looking at the papers beforehand)
	- Core: in the evening fix the mistakes from both mocks; one more vaje 9 problem (Hasse diagram or injective/surjective) from memory; finish the formula sheet (add partial order and function definitions); sleep
- [ ] Wed 12-09 — Colloquium

## Readings

- A. Franc, D. Franetič: [Rešene naloge iz diskretnih struktur, 2026](http://matematika.fri.uni-lj.si/ds/dszbirka.pdf). (Alfa verzija zbirke nalog iz Diskretnih struktur. To gradivo ni recenzirano in verjetno so se v rešitve nalog prikradle napake. Če mislite, da je kakšna rešitev napačna, ste vabljeni, da se oglasite na govorilnih urah ali po e-pošti.)
- V. Batagelj, S. Klavžar: DS1 - Logika in množice, Naloge, DMFA Ljubljana, 1997 (z rešitvami, poglavja 2, 3, 5, 6, 7, 8, izjavni in predikatni račun, množice, relacije, funkcije).
- V. Batagelj, S. Klavžar: DS2 - Algebra in teorija grafov, Naloge, DMFA Ljubljana, 2000 (z rešitvami, poglavja o permutacijah (3) in teoriji grafov (6,7,8)).

**Comprehensive monograph (several copies available in local library, unfortunately not open access)**

- James Hein. Discrete Structures, Logic and computability, Jones and Bartlett. ([study guide](http://samples.jbpub.com/9780763772062/Revised_SSG.pdf)) [JH_GUIDE]

**Half-open access.**

- Gordon J. Pace. [Mathematics of Discrete Structures for Computer Science](http://link.springer.com/book/10.1007/978-3-642-29840-0), Springer, 2012. [GP_MDSCS]

**Wikibook.**

- [Discrete Mathematics, Wikibook](https://en.wikibooks.org/wiki/Discrete_Mathematics). [WBOOK]  
    

**Further online readings.**

- Vladlen Koltun. [Discrete Structures, Lecture Notes](http://web.stanford.edu/class/cs103x/cs103x-notes.pdf), Stanford, 2008. [VK_DSLN]
- Rafael Pass, Wei-Lung, Dustin Tseng. [A Course in Discrete Structures](http://www.cs.cornell.edu/~rafael/discmath.pdf), Cornell. [RP_CDS]

## Assignments

- [ ]

## Projects

## People


## Related

## Notes
