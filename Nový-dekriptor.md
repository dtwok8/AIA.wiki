OpenCV poskytuje tři typi gradientních filtrů or High-pass filtrů, Sobel, Scharr a Laplacian 

http://docs.opencv.org/3.1.0/d5/d0f/tutorial_py_gradients.html

https://cs.wikipedia.org/wiki/Local_Binary_Pattern

http://www.kky.zcu.cz/uploads/courses/mpv/05/exercise05_materials.pdf

https://www.vutbr.cz/www_base/zav_prace_soubor_verejne.php?file_id=117319

https://www.vutbr.cz/www_base/zav_prace_soubor_verejne.php?file_id=88156

<H1>Histogram of orinted gradients</H1>
<b>Gradient computation</b>
První krok výpočtu v mnoho příznakových (feature)detekcí v image pre-procesingu je zajistit normalizování barvy a gamma hodnot. Jako Dalal a Triggs poukázali, avšak tento krok může být vynechán v histogram of oriented gradients descriptor výpočtu, jako následující deskriptor normalizace v podstatě dosahují stejnného výsledku. Image pre-procesing tím pádem poskytuje málou dopad na výkonost. Misto toho první krok výpočtu je spočítání hodnot gradientu. Nejběžnější metoda je uplatňování 1D centered, bod diskrétně derivace maska v jednom nebo obou horizontálních a verticálních směrech. Specificky tato metoda poviná filtrovat barvu nebo intenzitu obrázku s následujícím filtr kernelem: 
[-1, 0, 1] a [-1,0,1] <sub>T</sub>

Dalal a Trigs testovali jiné, více komplexní masky, jako je 3x3 SObel mask nebo diagonální maksy, ale tyto masky generovali výkonost více chudší v detekování lidí v obrázcích. Oni také experimentovali s Gaussian smoothing před aplikováním derivační masky, ale stejně našli že opomenutí smoothing je pro výkonost lepší v praxi. 

<b>Orientation binning</b>
Druhý krok výpočtu je vytvoření cell histogramů. Každý pixel v rámci cell částí váhově zvolený pro orientační-základ histogram kanálu základ na hodnotu nalezeno v gradientním výpočtu. Cells oni sami mou být bůď obdelník nebo paprskový tvar, a histogram kanál je rovnoměrně rozprostřený mezi 0 a 180 stupni nebo 0 až 360 stupni, v závyslosti na zda gradient je unsgined or signed. Dalal a Trigs našli unsigned gradient použití ve spojení s 9 histogram kanály výkonostně lepší v jejich lidské detekčních experientech. Jako pro volení váhy, pixel přispívají mohou buď být gradientní magnituda sami sobě, nebo nějaká funkce magnitudy. V testech graduebt magnitudu sám sobě generitavně produkoval nejlepší výslekdy. Jiné možnosti pro volení váhy by mohli být součástí odmocninou root nebo odmocninou gradientní magnitudy, nebo nějaké oříznuté verze magnitudy


The second step of calculation is creating the cell histograms. Each pixel within the cell casts a weighted vote for an orientation-based histogram channel based on the values found in the gradient computation. The cells themselves can either be rectangular or radial in shape, and the histogram channels are evenly spread over 0 to 180 degrees or 0 to 360 degrees, depending on whether the gradient is “unsigned” or “signed”. Dalal and Triggs found that unsigned gradients used in conjunction with 9 histogram channels performed best in their human detection experiments. As for the vote weight, pixel contribution can either be the gradient magnitude itself, or some function of the magnitude. In tests, the gradient magnitude itself generally produces the best results. Other options for the vote weight could include the square root or square of the gradient magnitude, or some clipped version of the magnitude.[5]
