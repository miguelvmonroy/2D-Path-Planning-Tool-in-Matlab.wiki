1.1 Introducción

“El presente documento tiene como finalidad generar información sobre un solo método para
generar trayectorias de vehículos autónomos de carga media para facilitar el trabajo del ser
humano. ” En el trabajo se describe el uso de la interpolación polinómica de Lagrange en la
generación de rutas para un vehículo robot de ruedas diferenciales. Estos son acercamientos a las
trayectorias de robots móviles, que en este caso se aplicó a un vehículo tipo oruga.

1.2 Empresa u organización

El lugar donde se realiza la Residencia Profesional es el Centro de Investigación Científica y
Educación Superior de Ensenada, Baja California (CICESE). El CICESE es una institución de
referencia en el contexto científico nacional e internacional, su excelencia académica apoya el
desarrollo nacional, la formación de recursos humanos y contribuye a generar el conocimiento
que puede coadyuvar en la solución de problemas que afectan el entorno social y económico de
México.([1]).
El proyecto se está llevando a cabo en el laboratorio de control con asesoría del Doctor Ricardo
Cuesta.

1.3 Problemas a resolver

• Crear una ruta para un vehículo a partir de un polinomio de tercer orden.

• Trabajar con un orden mucho mayor en el futuro.

• Generar un polinomio de tercer orden que pueda aceptar N valores, en el eje X, Y.

• Generar una interfaz,hecha en Pascal Delphi para que pueda ser multiplataforma y en
Dev C para el primer paso donde el usuario puede diseñar la ruta para el vehículo.

-Objetivos:

Objetivo general:

El objetivo general de este trabajo es usar un polígono de orden cúbico, y así obtener rutas con
una curvatura mucho más definida para esquivar objetos estáticos o en movimiento y a su vez
poder tener información respecto a la velocidad angular y la aceleración angular. Esto se hará
con simulaciones en Matlab dentro de un plano XY que será el área de trabajo y se veran en el
fondo diferentes mapas que el usuario va poder escoger (estos mapas son de ciudades de google
maps) y a su vez el programa colorea la velocidad y la aceleración que el robot toma.

También a mediano plazo, se tiene pensado pasar este programa hecho en Matlab a lenguaje C y
aprovechar la librería Grafics.h usando el Dev-C.

Objetivos específicos:

• Generar trayectorias complejas en un espacio determinado.
• Obtención de las velocidades y aceleraciones de la curvatura.
• Visualización de velocidades y aceleraciones vía por color.
• Leer vectores muy largos y procesarlos usando el método numérico.

Justificación:

Ayudará a entender como un robot navega dentro de una trayectoria definida por el usuario, esto
con la ayuda de una interfaz de programación de aplicaciones como ejemplo Google Maps
Platform , api de geolocalización.

