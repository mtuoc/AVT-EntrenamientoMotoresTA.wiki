# 1. Introducción

Muy frecuentemente podemos recopilar corpus paralelos para nuestro par de lenguas y especialidad, pero estos no son de tamaño suficiente para llevar a cabo un entrenamiento de un motor neuronal. Por otro lado existen corpus paralelos de gran tamaño para muchos pares de lenguas, pero que son de temática general, como por ejemplo:

* CCMatrix o NLLB
* ParaCrawl

Esta semana aprenderemos a seleccionar de manera automàtica los segmentos de un gran corpus paralelo "más parecidos" a los de nuestro corpus especializad. De esta manera seleccionaremos un subcorpus que será muy similar al corpus de especialidad, de manera que habremos aumentado el tamaño de nuestro corpus de especialidad, de cara a entrenar motores de traducción automática neuronal.

# 2. MTUOC-corpus-combination

La acción que hemos descrito se puede realizar con el programa MTUOC-corpus-combination, que se puede obtener del repositorio [https://github.com/mtuoc/MTUOC-corpus-combination](https://github.com/mtuoc/MTUOC-corpus-combination). En si [wiki](https://github.com/aoliverg/MTUOC-corpus-combination/wiki/Instrucciones-de-uso) se explica cómo utilizar este programa.

