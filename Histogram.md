RGB - Red, Green, Blue
HSV - Hue(odstín, barva), Saturation and Value
-nejvíce odpovídá lidskému vnímání barev
<ul>
<li>
    Hue – barevný tón, převládající. Neboli odstín – barva odražená nebo procházející objektem. Měří se jako poloha na standardním barevném kole (0° až 360°). Obecně se odstín označuje názvem barvy.
</li>
<li>
    Saturation – sytost barvy, příměs jiné barvy. Někdy též chroma, síla nebo čistota barvy, představuje množství šedi v poměru k odstínu, měří se v procentech od 0 % (šedá) do 100 % (plně sytá barva). Na barevném kole vzrůstá sytost od středu k okrajům. Např. červená s 50 % sytostí bude růžová.
</li>
<li>
    Value – hodnota jasu, množství bílého světla. Relativní světlost nebo tmavost barvy. Jas vyjadřuje kolik světla barva odráží, dalo by se také říct přidávání černé do základní barvy.
</li>
</ul>
https://cs.wikipedia.org/wiki/HSV
<h3>3.1 Funkce a vzdálenosti</h3>
<p>
Barva a textura jsou považovány za dvě nejdůležitějní nizko-úrovňové (CUES - znaky?, příznaky)pro obrázkovou reprezentaci. Z nejběžnějších barevných deskriptorů jsou základam na hrubý histogram, který je často využíván s obrázkovým srovnáním a indexovým schématem, primárně z důvodu jejich efektivnosti a snádného výpočtu. Obrázková textura je běžně zachycena s Wavelet vlastnost/rys. V části Gabor a Haar vlnkou může být zobrazena docela efektivě při vytváření rozptýlených diskriminačních obrázkových vlastností/rysů. Omezení vlivu a sklon k individuálním funkcí, a maximalizování množství obsažených informací vybereme pro prácí pár jednoduchých a snadno vypočítatelných funkcí. 
</p>
<b>Barva</b>
<p>
Vygenerujeme vlastnost z obrázků ve třech rozdílních barevných prostor: RGB, HSV a LAB. Zatímco RGB je základní barevný prostor pro obrázkové zachycení a zobrazení, oba HSV a LAB izoluje důležité vzhledové charakteristiky které nezachycuje RGB. Například HSV(barevný tón, sytost barvy, hodnota jasu) barevného prostoru zákoduje množství světelného osvětlení a barvu v hodnotě jasu kanálu, a jas kanál z LAB je plánovan zachycující lidské vnímání jasu. RGB, HSV a LAB vlastnost je 16 bin za kanál histogramů v jejích příslušném barevném prostoru. K určení odpovídající vzdálenosti, ohodnotíme pomocí 4 běžných měřítek používaných pro histogramy a rozdělení(K L-divergence, X^2 statistika, L1 vzdálenost a L2 vzdálenost) na lidsky označených trénovacích datech z Corel5K datasetu. L1 vykonost nejlepší pro RGB a HSV, zatímco KL- divergence byla nalezena pro vhodný pro LAB vzdálenosti. Skrz zbytek papíru, RGB a HSV vzdálenosti zahrnují L1 měřítko a LAB vzdálenost zahrnuje KL - divergenci.
</p>


RGB, HSV a LAB