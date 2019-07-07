En este proyecto se utilizo el programa "Matlab", que es un sistema de cómputo numérico que
ofrece un entorno de desarrollo integrado con un lenguaje de programación propio.
Mathlab está disponible para las plataformas Unix,Windows, Mac osc y Linux.

Se analizo literatura y pensamientos críticos para llegar a una solución mas viable que pudiera
tomar n valores dentro de un polinomio cubico.
Este proyecto fue desatollado en el laboratorio de Control en Física Aplicada,
Aquí un ejemplo: se tienen 10 puntos, de los cuales podemos tomar los siguientes
segmentos.

1. Del punto 1 hasta el punto 4.

2. Del punto 4 hasta el punto 7.

3. Del punto 7 hasta el punto 10.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen9.PNG)

Observe que se utilizan siempre 4 puntos (Figura 2), en el polinomio de
orden cúbico. El motivo de segmentar una interpolación es poder utilizar el polinomio de orden
3, debido a que hay 10 índices en nuestra variable.

Al estar trabajando únicamente con 4 índices la función del polinómico de Lagrange hace que
estemos trabajando en paquetes de cuatro números reales, haciendo posible que nos enfoquemos
en tomar paquetes de cuatro existiendo la posibilidad de n paquetes que se ajusten a los 4
paquetes. Fórmula del polinomio cubico (4).

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen10.PNG)  (4)

Este análisis nos ayudará a concebir que es posible que se manejen más índices, mientras se
respete que la interpolación debe tomar 4 puntos, considerando esto, si el usuario pretende poner
30 índices no será posible visualizar las 10 secciones, ya que le faltará llegar a 31 índices.

El usuario debe de ingresar los valores deseados respetando lo que se habló sobre los 4 índices,
para que pueda evitar problemas, como se ve en las figuras 3 y 4.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen11.PNG)

Entonces el usuario está forzado a poner 4 índices; esto da la posibilidad de plasmarlo en una
variable ![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen12.PNG), y esto ayudará a
obtener un valor en otra variable denotada como ![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen13.PNG) cuya fórmula se muestra a
continuación.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen14.PNG)  (5)

Recordemos que el Operador módulo da como resultado el residuo de una división, y gracias a
esto, se verá reflejado en su salida el 13 que será la variable n.
Sabemos que el 3 es el residuo y la variable M es el divisor (siempre se le sumará 2), con esto
podremos obtener un valor al cual se le estará restando 3 en el ciclo del **For**
donde tendremos un incremento del 1 al 3. Esto se ve en la formula 6.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen15.PNG) (6)

La finalidad del incremento 1 al 3 es utilizarlo en los índices que sabemos que se emplean solo 4,
esto posibilitará el tomar valores dentro de esa sección y se le van a ir sumando. como ejemplo:

1 ,1+1=2 ,2+1=3 ,3+1=4 , 4+1=5 ...

Se muestra como el incremento se puede utilizar para ir aumentando los valores deseados
dentro del ciclo del **For**.

En esta sección se muestran los resultados obtenidos al hacer de cada coordenadas X,Y.

Recordemos que por separado cada conjunto de coordenadas X,Y tiene sus vectores, y esos vectores son
ingresados por el usuario (como el ejemplo que hemos estado usando de 31 puntos, esos 31
puntos se ven reflejados en cada gráfica de cada coordenada X,Y).

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen17.PNG)

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen18.PNG)

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen19.PNG)

A continuación se presenta el código 1 que contiene la función de ingreso de datos.
Como ejemplo: cuantos puntos quiere asignar en su ruta se ve en la parte de [X,Y] =ginput(31), en
esa sección el usuario puede poner mas puntos y así generara una trayectoria de mayor longitud.

De igual manera también se gráfica el eje X, Y, que serán llamada de la función
mi_interpolación(X,numero_deseado) o mi_interpolación(Y,numero_deseado).
Ese numero_deseado es controlado por el usuario, ya que puede tener la opción de tener una mala
calidad o una buena calidad en la ruta.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen20.PNG)

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen21.PNG)

Aquí plantearemos la ecuación de la curvatura que sera la variable K.
La Fórmula de la
curvatura es ![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen22.PNG), de la cual obtenemos una **Kmax**, que es el valor máximo obtenido
en la curvatura. Recordemos que la curvatura tiene la primer derivada y la segunda derivada de
los las coordenadas (X,Y).
La primer derivada es la aceleración y la segunda derivada es la velocidad;
esos valores se verán reflejados en dx ( la derivada de x ) y ddx (la segunda derivada).

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen23.PNG)

A continuación se presenta el Código 8 correspondiente a la primer derivada, la cual usaremos
para calcular la aceleración.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen24.PNG)

En el Código 9 se ve la doble derivada, que es la velocidad obtenida del polinomio cubico de
interpolación de Lagrange. Este dato nos va servir para usarlo en la Fórmula de la
curvatura.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen25.PNG)

A continuación se presenta el código 10, que corresponde a la función de mi_interpolación.
Este código trata de como generar una gráfica con varios vectores, (estos vectores serán X,Y) y
estaremos ingresando datos a un ciclo **for**, el cual tendrá un polinomio cubico con una interpolación
polinómica de Lagrange. Esta sección hace interesante al polinomio cubico, por que se podrá
introducir n valores que serán agregados por el usuario, respetando que al seleccionar sean 4
valores.

![](https://raw.githubusercontent.com/miguelvmonroy/trayectorias-en-mathlab/master/images/imagen26.PNG)

