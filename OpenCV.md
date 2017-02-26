<h1>O OpenCV</h1>
OpenCV (Open source computer vision) je knihovna vydávána pod licencí BSD a je volně k dispozici jak pro akademické účely tak pro komerční použití. Je vhodná pro použití v C++, C, Python a Javě dále podporuje operační systémy Windows, Linux, Mac OS, iOS a Android. <br />
Knihovna byla navrhnuta pro výpočetní efektivitu v oblasti počítačového vidění a zpracování obrazu se zaměřením na zpracování obrazu v reálném čase. Z důvodu optimalizace byla napsána v C/C++.
<p>

open
cv
(open source computer
vision)

OpenCV is released under a BSD license and hence it’s free for both academic and commercial use. It has C++, C, Python and Java interfaces and supports Windows, Linux, Mac OS, iOS and Android. OpenCV was designed for computational efficiency and with a strong focus on real-time applications. Written in optimized C/C++, the library can take advantage of multi-core processing. Enabled with OpenCL, it can take advantage of the hardware acceleration of the underlying heterogeneous compute platform. Adopted all around the world, OpenCV has more than 47 thousand people of user community and estimated number of downloads exceeding 9 million. Usage ranges from interactive art, to mines inspection, stitching maps on the web or through advanced robotics.
</p>

<p>
OpenCV je svobodná a otevřená multiplatformní knihovna pro manipulaci s obrazem. Je zaměřena především na počítačové vidění a zpracování obrazu v reálném čase. Původně ji vyvíjela společnost Intel. Dokáže se zrychlit spoluprací s knihovnou Integrated Performance Primitives (Intel IPP). Knihovnu je možné využít z prostředí jazyků C, C++ a s generátorem rozhraní SWIG také Python a Octave.
</p>
https://cs.wikipedia.org/wiki/OpenCV <br />
http://opencv.org/downloads.html <br />

<h1>Nápověda</h1>
<b>Praktické věci:</b> <br />
Zjištění verze opencv: pkg-config --modversion opencv <br />

<b>import the necessary packages:</b> <br />
import cv2 <br />
import numpy as np <br />
<br />

<b> Otevření obrázku: </b> <br />
cv2.imread('<i>cesta k obrázku</i>'); <br />
<br />

<b>Převedení obrázku do jiného barevného prostoru: </b> <br />
cv2.cvtColor(<i>instance obrázku</i>, cv2.COLOR_BGR2HSV) <br />
cv2.cvtColor(<i>instance obrázku</i>, cv2.COLOR_BGR2LAB) <br />
<br />

<b>Zjištění rozměru obrázku: </b> <br />
img.shape , kde img je instance obrázku <br />
<br />

np.amin('<i>instance obrázku</i>')
np.amax
