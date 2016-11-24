V práci se zabíváme přenesením klíčových slov
Navrhujeme jednoduchou metodu pro přenesení n klíčových slov k dotazovanému obrázku I (s vlnovkou) od K nejbližších sousedů v trénovací sadě. Let I<sub>i</sub> i = 1, ... K be these ...Označme si I<sub>i</sub>, i = 1,...,K tyto K nejbližší sousedí, seřezeny podle vzrůstající vzdálenosti (jako že I<sub>1</sub> je nejvíce podobný obrázek). Počet klíčových slov  associated ... přiřazen s I<sub>i</sub> je označen jako |I<sub>i</sub>|. Následně jsou kroky náše greedy labele transfer algoritmus. <br />
<ul>
<li>
1. Seřadíme klíčová sloba z I<sub>1</sub> podle jejich frequence v trénovacích datech 
</li>
<li>
2.  Z |I<sub>1</sub>| klíčových slov z I<sub>1</sub> přeneseme n nejvýše (highest ranking) klíčová slova do dotazovaného I (s vlnovkou). Když |I<sub>1</sub>| < n, pokračuj na krok 3 
</li>
<li>
3. Rank klíčová slova souseda I<sub>2</sub> přes I<sub>K</sub> podle dvou faktorů: 1) Co výskyt v trénovací sadě s klíčovým slovem přenesným v kroku 2, a 2) místní frekvence (jako je jak často se objeví jako klíčová slova od obrázku I<sub>2</sub> přes I<sub>K</sub>). Vyberte nejvyší ranking n - |I<sub>1</sub>| klíčová slova k převedení do I (s vlnovkou)
</li>
</ul>

Tento přenosový algoritmus je poněkud odlišný od jiných zdřejmých voleb. Jeden může představovat jednoduchý algoritmus kde klíčová slova jsou vybráná zároveň celá sousedství (jako je všechny sousedé jsou  zacházeny stejně), nebo kde sousedé jsou váženy podle jejich vzdálenosti od testovaného obrázku. Avšak v počáteční ohodnocení se ukázalo že tyto jednoduché postupy přináší horší výsledky v porovnání s naší two-stage přenášecím algoritmem.
In summary, v naše základní anotační metoda je složenina ze složení obrázkové vzdálenosti měřítko (JEC nebo Lasso) rpo nejbližšího sousedapořadí, kombinuje s naším štítkovým přenosem algoritmem. Je zde naděje že dosáhneme rozumných výsledků pro obrázkovou anotaci použitím některých z jednoduších metod? K odpovědi na tuto otízku, mi posousdíme naším základní metodu na třech datasetech a popíšem v následující sekci.
1) Seřadíme k-nejbližších sousedů podle vzrůstající vzdálenosti <br />
2) Seřadíme klíčová slova podle frekvence v trénovací množině<br /> 

Pokud počet klíčových slov I<sub>1</sub> >= n tak přeneseme n nejbližších klíčových slov do I<br />
Pokud bude počet klíčových slov v I<sub>1</sub><n <br />
tak: seřadíme klíčová slova od sousedů I<sub>2</sub> do I<sub>k</sub> podle <br />
 - co výskyt v trénovacíh datech <br />
 - místní frekvence <br />
``