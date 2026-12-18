---
layout: relation
title: 'compound:bv'
shortdef: 'bahuvrīhi compound'
udver: '2'
---

Bahuvrīhi compounds are exocentric compounds indicating an adjectival relationship:

~~~ sdparse
sa- devake \n with gods

compound:bv(devake, sa-)
compound:bv(gods, with)
~~~

A negative possessive relationship would also be *bahuvrīhi*:

~~~ sdparse
nip- purisehi \n without men

compound:bv(purisehi, nip-)
compound:bv(men, without)
~~~

We still mark the heads with their native UPOS (`NOUN`, `ADJ`, etc.) rather than changing them to `ADJ`.
For example, in this common expression for "1250 monks" (lit, "monk-hundreds whose thirteenth is a half"), the ordinal head *teḷasāni* remains `ADJ (NumType=Ord)`:

~~~ sdparse
aḍḍha-/NOUN teḷasāni/ADJ[NumType=Ord] bhikkhu-/NOUN satāni/NOUN[NumType=Card] \n half thirteenth monk hundreds

compound:bv(teḷasāni, aḍḍha-)
amod(satāni, teḷasāni)
compound:tp(satāni, bhikkhu-)
compound:bv(thirteenth, half)
amod(hundreds, thirteenth)
compound:tp(hundreds, monk)
~~~


<!-- Interlanguage links updated Út 10. listopadu 2026, 22:38:30 CET -->
