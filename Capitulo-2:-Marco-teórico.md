2.1 Polinomios

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen1.PNG)  (1)

Los polinomios vistos en (1) son expresiones matemáticas utilizadas muy frecuentemente en el
modelado y resolución de problemas científicos. En muchos casos, el polinomio representa una
forma práctica de crear ecuaciones para resolver determinados problemas, correspondiéndose la
solución a estos problemas con la ecuación del polinomio. [2]

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen2.PNG)  (2)

La serie de polinomios como se ve en (2) son funciones que tienen la forma:
donde los coeficientes ![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen0.PNG) son números reales, y n es un número entero
positivo, que es el grado n del polinomio; la variable independiente x puede tomar tanto valores
reales como complejos Xϵ₵ [2].

A continuación se muestran diferentes grados de polinomio.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen3.PNG)

Se muestra de manera visual algunos de los diferentes grados de los polinomios que pueden
existir.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen4.PNG)


Capitulo 2.2 Interpolación de un polinomio:

Una función de interpolación es aquella que pasa a través de puntos dados como datos, los
cuales se muestran comúnmente por medio de una tabla de valores o de una función, en este
caso vamos a estar usando vectores que serán almacenados en las variables X,Y.
La interpolación de los datos se puede basar mediante un polinomio. Hay diferentes tipos de
interpolaciónes, como son interpolación de Lagrange, Interpolación de Newton, Interpolación de
Lagrange mediante puntos de Chebyshev, Interpolación de Hermite, Spline cúbico, entre otras.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen5.PNG)  (3)

2.3 Polinomio cúbicos de lagrange:

El documento se basa en la interpolación cubica spline de Lagrange.

La interpolación polinómica (3) de Lagrande, llamado en honor a Joseph-Louis de Lagrange, es
una forma demostrar el polinomio que interpola un conjunto de puntos dados.

Un polinomio de orden N que pasa a través de N+1 puntos es único. Esto significa que,
independientemente de la fórmula de interpolación, todas las interpolaciónes polinomios que se
ajustan a los mismos datos son matemáticamente idénticas.

A continuación suponga que dan N+1 puntos como ![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen6.PNG) donde los ![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen7.PNG)son las abscisas de los puntos (puntos) dados en orden creciente.
El valor i =0,…,N 

Los espacios entre los puntos son arbitrarios. De acuerdo al polinomio de orden N que pasa a
través del N+1 puntos se puede escribir en una serie de potencias como donde los ![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen8.PNG)
 son
coeficientes. El ajuste de la serie de potencias a los N+1 puntos dados da un sistema de
ecuaciones lineales:

Aunque los coeficientes ![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen8.PNG)
 pueden determinarse resolviendo las ecuaciones simultáneas por
medio de un programa computacional, dicho intento no es deseable por dos razones.

Primera, se requiere un programa que resuelva un conjunto de ecuaciones lineales; y segunda, la solución de la computadora no es tan precisa; por eso hay otros métodos que pueden determinar
una interpolación polinomio sin resolver las ecuaciones lineales, en este documento se trabajará
con la interpolación de Lagrange.

En seguida se presenta la fórmula de interpolación de Lagrange de orden N :
Esta ecuación es equivalente a la serie de potencias, y a su vez a un orden N, lo cual genera
un polinomio de una magnitud difícil de poder procesar en una computadora.

Por desgracia, la fórmula de interpolación de Lagrange no es adecuada para obtener una forma
en serie de potencia, ya que es molesto desarrollar la interpolación de Lagrange en una serie de
potencia. En este trabajo nos enfocaremos al uso de una función polinómica de Lagrange de
orden cúbico.






