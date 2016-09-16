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
<b>Textura</b>
<p>
reprezentujeme texturu s Gabor a Haar Wavelets. Každý obrázek je firltrován s Gabor wavelets na třech škálách/váhách? a čtyř orientacích. Z každého z odpovídajících obrázků a historgram přes odpovídající (magnitudes? - rozsah závažnost) je postaven. Zřetězení těchto 12 histogramů je vlastností/rys vektor refer ?? to as Gabor. Druhý rys zachycuje kvantování Gabor fáze. The phase angle at each response pixel je průměrně přes 16x16 blocků v každém z 12 Gabor odpovídající obrázků. Tyto mean fáze rohů jsou quantized do 3 bitů (8 významových) a jsoou spojeny do vlastnotí vektorů  reffered to as GaborQ.
</p>
<p>
Haar Wavelet reakce jsou generovany do blokově provázaných obrázků s Haar filtry a třemi různími orientacemi (horizontální, diagonální a vertikální). Reakce na různé škály jsou získány podle předvádění provázání s vhodným podvzorkováním obrázku. Po přeškálování obrázků na 64x64 pixelů, a Haar vlastnosti je generován zřetězením Haar response magnitudes (rozsah/závažnost) (tato vlastnost odpovídá Haar) Stejně jako Gabor vlastnost/funkce, mi také bereme v úvahu quantized verzy, kde znamení Haar odpovědí jsou quantized do tří hodnot (buď 0,1 nebo -1 když je odpověď nula, pozitivní nebo negativné, respektivě). Skrz text teto quantized funkce je odkazující jako HaarQ. My užíváme L1 vzdálenost pro všechny texture rysi.
</p>
RGB, HSV a LAB