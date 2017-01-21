<p>
Pro přenesení klíčových slov používáme metodu, kdy přeneseme n klíčových slov k dotazovanému obrázku I(s vlnovkou) od K nejbližších sousedů v trénovací sadě. Mějme I<sub>i</sub>, i = 1, ..., K ,tyto K nejbližší sousedy seřadíme podle vzrůstající vzdálenosti (tzn. že I<sub>1</sub> je nejvíce podobný obrázek). Počet klíčových slov k danému I<sub>i</sub> je označen jako |I<sub>i</sub>|$. Dále jsou popsány jednotlivé kroky alogoritmu na přenesení klíčových slov.
</p>

<ul>
 <li>Seřadíme klíčová slova z I<sub>1</sub> podle jejich frekvence v trénovacích datech.</li>
 <li> Z |I<sub>1</sub>| klíčových slov z I<sub>1</sub> přeneseme n nejvýše umístěná klíčová slova do dotazovaného I(s vlnovkou). Když |I<sub>1</sub>| < n pokračujte na krok 3. </li>
 <li>Seřaď klíčová slova sousedů od I<sub>2</sub> do I<sub>K</sub> podle dvou faktorů
  <ul>
	<li>Co výskyt v trénovacích datech s klíčovými slovy přenesených v kroku 2 a </li>
	<li> místní frekvence (tj. jak často se vyskytují jako klíčová slova u obrázků I<sub>2</sub> až I<sub>K</sub>). Vyber nejvyšší rankink n-|I<sub>1</sub>| klíčových slov převedených do I(s vlnovkou). </li>
  </ul>
 </li>
</ul>
<p>
Tento algoritmus pro přenos klíčových slov je poněkud odlišný od algoritmů které se běžně používají. Jeden z běžně užívaných funguje na principu, že klíčová slova jsou vybrána od všech sousedů (se všemi sousedy je zacházeno stejně bez ohledu na to jak jsou danému obrázku podobní), jiný užívaný algoritmus k sousedům přistupuje váženě (každý soused má jinou váhu)a to na základě jejich vzdálenosti od testovaného obrázku. Při testování se ovšem ukázalo, že tyto přímé přístupy přináší horší výsledky v porovnání s námi použitým dvoufaktorovým algoritmem pro přenos klíčových slov. 
V souhrnu námi použitá metoda je složenina ze svou složeniny obrázkové vzdálenosti měřítku (JEC nebo Lasso) pro nejbližší ranking, kombinuje se s výše popsaným algoritmem na přenášení klíčových slov.
</p>


In summary, v naše základní anotační metoda je složenina ze složení obrázkové vzdálenosti měřítko (JEC nebo Lasso) rpo nejbližšího sousedapořadí, kombinuje s naším štítkovým přenosem algoritmem. Je zde naděje že dosáhneme rozumných výsledků pro obrázkovou anotaci použitím některých z jednoduších metod? K odpovědi na tuto otízku, mi posousdíme naším základní metodu na třech datasetech a popíšem v následující sekci.
1) Seřadíme k-nejbližších sousedů podle vzrůstající vzdálenosti <br />
2) Seřadíme klíčová slova podle frekvence v trénovací množině<br /> 

Pokud počet klíčových slov I<sub>1</sub> >= n tak přeneseme n nejbližších klíčových slov do I<br />
Pokud bude počet klíčových slov v I<sub>1</sub><n <br />
tak: seřadíme klíčová slova od sousedů I<sub>2</sub> do I<sub>k</sub> podle <br />
 - co výskyt v trénovacíh datech <br />
 - místní frekvence <br />
