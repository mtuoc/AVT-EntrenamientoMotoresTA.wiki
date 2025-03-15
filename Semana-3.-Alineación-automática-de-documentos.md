# 1. Introducción

Hemos visto que hay numerosos corpus paralelos disponibles para muchos pares de lenguas y especialidades. Pero si nos fijamos y exploramos a fondo las colecciones de corpus disponibles nos encontraremos que:

* Hay una gran cantidad de lenguas poco representadas y para las cuales existen muy pocos corpus. Las "grandes" lenguas están muy representadas (por ejemplo las lenguas oficiales de la ONU: inglés, francés, español, ruso, árabe y chino; o las 24 oficiales de la Unión Europea: alemán, búlgaro, checo, croata, danés, eslovaco, esloveno, español, estonio, finés, francés, griego, húngaro, inglés, irlandés, italiano, letón, lituano, maltés, neerlandés, polaco, portugués, rumano y sueco.
* No todas las especialidades están representadas de forma compensada, básicamente por temas relacionados con los derechos de autor. Si nos fijamos, hay muchísimos corpus de gran tamaño relacionados con leyes y legislación, ya que en la mayoría de países las leyes no tienen derecho de autor. En cambio, hay muy pocos corpus literarios, ya que las obras literarias contemporáneas están protegidas por derechos de autor.

Por lo tanto, en muchos casos tendremos que crear nuestros propios corpus paralelos, mediante el proceso denominado alineación automática de documentos. Este proceso consiste en alinear ciertas unidades de los documentos (normalmente segmentos, aunque a veces también se trabaje a nivel de párrafo), es decir, relacionar los segmentos (o párrafos) del texto en una lengua con sus respectivos segmentos (o párrafos) en otra lengua. Afortunadamente este proceso se puede llevar a cabo satisfactoriamente de manera totalemente automática.

Esta semana vamos a aprender a alinear documentos de manera totalmente automática. Distinguiremos dos casos: cuanto tengamos que alinear uno (o unos pocos) documento en una lengua con uno (o unos pocos) documentos en otra lengua; y el caso en el que tengamos que alinear una gran cantidad de documentos (decenas, centenares, miles o centenares de miles).

# 2. Alineación de dos documentos

En este caso podemos utilizar un programa denominado LF-Aligner, que ofrece una interfaz gráfica sencilla. Podéis aprender a utilizar este programa con el siguiente tutorial:

[Tutorial: Alineación automática de dos documentos con LF‐Aligner](https://github.com/mtuoc/tutorials/wiki/Tutorial:-Alineaci%C3%B3n-autom%C3%A1tica-de-dos-documentos-con-LF%E2%80%90Aligner)

# 3. Alineación de muchos documentos

En este caso es mejor utilizar otro programa, denominado Hunalign (de hecho, LF-Aligner utiliza Hunalign, pero ofrece una interfaz gráfica sencilla). Hunalign funciona solo en Terminal (aunque hay versiones para Windows, Linux y Mac), pero el proyecto MTUOC ofrece soluciones para que su uso sea muy sencillo. Podemos aprender a hacerlo en el siguiente tutorial:

[Tutorial: Alineación automática de documentos con hunalign y MTUOC‐autoaligner](https://github.com/mtuoc/tutorials/wiki/Tutorial:-Alineaci%C3%B3n-autom%C3%A1tica-de-documentos-con-hunalign-y-MTUOC%E2%80%90autoaligner)
