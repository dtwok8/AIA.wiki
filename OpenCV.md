<h1>O OpenCV</h1>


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
