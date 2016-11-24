V práci se zabíváme přenesením klíčových slov
Navrhujeme jednoduchou metodu pro přenesení n klíčových slov k dotazovanému obrázku I (s vlnovkou) od K nejbližších sousedů v trénovací sadě. Let I<sub>i</sub> i = 1, ... K be these ...Označme si I<sub>i</sub>, i = 1,...,K tyto K nejbližší sousedí, seřezeny podle vzrůstající vzdálenosti (jako že I<sub>1</sub> je nejvíce podobný obrázek). Počet klíčových slov  associated ... přiřazen s I<sub>i</sub> je označen jako |I<sub>i</sub>|. Následně jsou kroky náše greedy labele transfer algoritmus. <br />
<ul>
<li>
1. Seřadíme klíčová sloba z I<sub>1</sub> podle jejich frequence v trénovacích datech 
</li>
<li>
2.  Z |I<sub>1</sub>| klíčových slov z I<sub>1</sub> přeneseme n nejvýše 
</li>
</ul>
1) Seřadíme k-nejbližších sousedů podle vzrůstající vzdálenosti <br />
2) Seřadíme klíčová slova podle frekvence v trénovací množině<br /> 

Pokud počet klíčových slov I<sub>1</sub> >= n tak přeneseme n nejbližších klíčových slov do I<br />
Pokud bude počet klíčových slov v I<sub>1</sub><n <br />
tak: seřadíme klíčová slova od sousedů I<sub>2</sub> do I<sub>k</sub> podle <br />
 - co výskyt v trénovacíh datech <br />
 - místní frekvence <br />
``