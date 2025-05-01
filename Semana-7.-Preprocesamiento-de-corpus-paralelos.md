Ahora ya disponemos de un corpus paralelo para nuestro par de lenguas y especialidad. Idealmente tiene que tener unos 5 millones de segmentos o más. Pero si váis a trabajar en un ordenador de consumo normal, tampoco conviene que sea demasiado grande, ya que cada proceso tardará muchísimo en realizarse.

Ahora nos interesa preprocesar nuestro corpus para dejarlo preparado para el entrenamiento. Todo se explica en el [Tutorial: preprocesamiento de corpus paralelos](https://github.com/mtuoc/tutorials/wiki/Tutorial:-preprocesamiento-de-corpus-paralelos). Hay una parte teórica inicial que es importante seguir para entender el proceso. 

El objetivo es tener vuestro corpus dividido en train, val y eval y preprocesar train y val con sentencepiece.