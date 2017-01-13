<h1>O OpenCV</h1>
OpenCV (Open source computer vision) je knihovna vydáváná pod licencí BSD, a je volně k dispozici pro akademické účely a komerční použití. Je vhodná jak pro C++, C Python a Java rozhraní a podporuje operační systémy Windows, Linux, Mac OS, iOS a Android, OpenCV Byla navrhnuta pro výpočetní efektivitu se silným zaměřením na real-timové aplikace. Napsáno v optimalizaci pro C/C++ (takže asi kvůli optimalizaci byla napsána v C/C++).


<p>

open
cv
(open source computer
vision)

OpenCV is released under a BSD license and hence it’s free for both academic and commercial use. It has C++, C, Python and Java interfaces and supports Windows, Linux, Mac OS, iOS and Android. OpenCV was designed for computational efficiency and with a strong focus on real-time applications. Written in optimized C/C++, the library can take advantage of multi-core processing. Enabled with OpenCL, it can take advantage of the hardware acceleration of the underlying heterogeneous compute platform. Adopted all around the world, OpenCV has more than 47 thousand people of user community and estimated number of downloads exceeding 9 million. Usage ranges from interactive art, to mines inspection, stitching maps on the web or through advanced robotics.

</p>
http://opencv.org/downloads.html

<h1>Nápověda</h1>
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
