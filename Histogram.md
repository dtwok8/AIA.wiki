<H1>Histogram</H1>
<p>
Obrázkový histogram zachycuje četnost jednotlivých barevných složek obrázku pomocí slopcového grafu. Zásadní je zvolit správnout šířku příslušného grafu.
</p>

<H2>RGB</H2>
<p>
RGB (Red - červená, Green - zelená, Blue - modrá) pro každou složku je možné dosáhnout jedné z 256 hodnot (0 - 255).

</p> 

<H2>HSV</H2>
<p>
HSV - Hue(odstín, barva), Saturation (Systost) and Value (Hodnota jasu, množství bílého světla), jiné označení je HSB (Brigness - jas)<br />
V některých případech se můžeme setkat i s příbuzným pojmem HSL(Lightness - světlost).<br />
Tento barevný model nejvíce odpovídá lidskému vnímání barev a zároveň se snaží zůstat výpočtově jednoduchý. 
</p>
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
<h2>LAB</h2>
RGB i cmyk jsou závislí na konkrétním zařízení,  nemohou dosáhnout celého rozsahu barev, které vidí lidské oko
Barevný model LAB je shopen obsáhnout celé viditelné spektrum a navíc je nezávislý na zařízení.
Luminance (jas  dosahuje hodnot 0 - 100, kde 0% černá a 100% bílá), A a B jsou dvě barvonosné složky. A je ve směru červeno/zeleném a B se pohybuje ve směru modro/žlutém. 
Lab se v praxi využivá například při doostrování fotografii ve photoshopu, doostřuje se pouze L složka, výhodou je že nám méně vyznikají tzv. artefakty což jsou nechtěné prvky vzniklé v obraze. 

LAB - http://www.fotoroman.cz/glossary/3_lab.htm<br />
http://fyzika.jreichl.com/main.article/view/1532-artefakty-obrazu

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
<h3>3.2 kombinování vzdálenosti</h3>
<p>
Joint Equal Contribution (JEC). Když Oštítkovaná trénovací data jsou nedostupná, nebo štítky jsou extrémně noisy, nejednoduší cestou je kombinace vzdáleností od různých descriptorů mohly by být přístupné jednotlivé individulní vzálenost k společnému součtu? (contribute equally) (po škálování individuálních distatncích vhodně - appripriately). I<sub>i</sub> je i-tý obrázek, a říká že obsahuje N rysů f<sup>1</sup><sub>i</sub> ... f<sup>N</sup><sub>i</sub>. Nadefinujeme d<sup>k</sup><sub>(i,j)</sub> jako vzdálenost mezi f<sup>k</sup><sub>i</sub> a f<sup>k</sup><sub>j</sub>. My bychom chtěli kombinovat individuální vzdálenosti d<sup>k</sup><sub><i,j></sub>, k = 1, ... ,N poskytnou obsáhlou vzálenost mezi obrázky I<sub>i</sub> a I<sub>j</sub>. Since, in JEC, každá vlastnost contributes rovností směrem k obázkové vzdálenosti, jako první potřebujeme najít odpovídajcí škálovací termín pro každou vlastnost. Tyto škálovací termíny mohou stanovovat snadno když funkce jsou normalizovány stejnou cestou (jako funkce mají jednotný tvar), ale v praxi tohle neni vždy ten případ. Můžeme získat odkady škálovacích termínů zkoušením dolní a horní meze na funkční vzdálenost na některý tréninkový set. Mi škálujeme vzdálenosti pro každou vlastnost tak, že Oni jsou v rozmezí od 0 do 1. Když mi označíme škálovací vzdálenost jako (d s vlnkou)<sup>k</sup><sub>(k,j)</sub>, my můžeme definovat detailní obrázkovou vzdálenost mezi obrázky I<sub>i</sub> a I<sub>j</sub> jako &sum;<sup>N</sup><sub>k=1</sub> (d s vlnovkou <sup>k</sup><sub>(i,j)</sub>)/N. Odkazujeme na tyhle vzdálenosti jako Joint Equal Contribution (JEC). 
</p> 
<p>
<b>L1 - Penalized Logistic Regression (Lasso[14])
</p>
RGB, HSV a LAB

<h3>Histogram Terminology</h3>
<p>
Before using that function, we need to understand some terminologies related with histograms.
</p>
<ul>
<li>
bins :The histogram above shows the number of pixels for every pixel value, from 0 to 255. In fact, we used 256 values (bins) to show the above histogram. It could be 8, 16, 32 etc. OpenCV uses histSize to refer to bins.
</li>
<li>
dims : It is the number of parameters for which we collect the data. In our case, we collect data based on intensity value. So, in our case, it is 1.
</li>
<li>
range : It is the range of intensity values we want to measure. Normally, it is [0,256], ie all intensity values.
</li>
</ul>
http://www.bogotobogo.com/python/OpenCV_Python/python_opencv3_image_histogram_calcHist.php

http://docs.opencv.org/3.0-beta/doc/py_tutorials/py_core/py_basic_ops/py_basic_ops.html

http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_colorspaces/py_colorspaces.html

https://cs.wikipedia.org/wiki/Barevn%C3%BD_histogram
https://www.quora.com/What-are-the-differences-between-RGB-HSV-and-CIE-Lab