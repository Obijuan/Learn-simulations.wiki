# Introducción

En esta página voy a ir escribiendo notas y experimentos sobre las simulaciones físicas y de robots  
Es es un tema que utilicé en mi tesis para simular robots modulares, y llevarlos a la práctica. Obtuve unos resultados muy interesantes. Por aquel entonces utilicé el motor físico ODE y lenguaje C. Escribí un tutorial para organizar todo este conocimiento aprendido:

* [Tutorial: ODE y Robots modulares](http://www.iearobotics.com/wiki/index.php?title=Tutorial:_ODE_y_robots_modulares): Simulación de robots ápodos modulares con ODE

En su momento reharé este tutorial, pero en lenguaje python y utilizando herramientas más modernas. Lo primero es familiarizarme con estas nuevas herramientas. Los progresos los iré poniendo en este log, que en el futuro cristalizará en un tutorial

# 2025-04-04

Como simulador físico voy a probar el [pybullet](https://pybullet.org/wordpress/index.php/forum-2/)  
Este es el simulador empleado en la asignatura de modelado y simulación, impartida por mi compañero Roberto Calvo. En este repositorio tiene unos ejemplos muy buenos para comenzar:

* [Ejemplos para Pybullet](https://gitlab.eif.urjc.es/roberto.calvo/msr/-/tree/main/pybullet?ref_type=heads)  

si bien pybullet tiene integrado ya una GUI donde se renderizan las simulaciones en 3D, voy a realizar el renderizado, inicialmente, utilizando [Fury](https://github.com/fury-gl/fury?tab=readme-ov-file): Free Unified Rendering in Python. Es un módulo python para renderizar imágnes científicas

## Tutorial de Fury

La página con los tutoriales está caida hoy (qué mala suerte...). Pero todos los ejemplos están su repositorio de github. Así que los voy a ir poniendo en marcha desde ahí

Los tutoriales se generan dinámicamente a partir de la info del repo. En este archivo se pueden ver las secciones del tutorial y los nombres de los diferentes ejemplos: https://github.com/fury-gl/fury/blob/master/docs/examples/_valid_examples.toml

Lo primero es preparar el entorno. En el repositorio de este Log se ha creado un entorno virtual de python y se han instalado los paquetes:

```bash
pip install numpy
pip install fury
```

Estoy usando VSCODE 1.99.0:

![](https://github.com/Obijuan/Learn-simulations/blob/main/Log/Images/2024-04-04-n01-vscode-version.png)  


### Ejemplo 01: Cubo rojo unitario

El ejemplo "hola mundo" mínimo, que renderiza un cubo rojo unitario (1x1x1) en la pantalla es el siguiente:

```python
import numpy as np
import fury

# --------- Constantes
ORIGEN = np.zeros([1, 3])

# -- Crear un cubo en el origen. Por defecto es un cubo de 1x1x1
# -- y el color es rojo
cubo = fury.actor.cube(ORIGEN)

# -- Creamos una escena nueva vacia
# -- y añadimos el cubo
scene = fury.window.Scene()
scene.add(cubo)

# -- Mostrar la ventana principal
# -- Por defecto tiene un tamaño de 300x300
fury.window.show(scene)
```

Si lo tenemos todo instalado correcta se ejecuta muy fácilmente pinchando en el botón de play de la parte superior derecha. En la parte inferior derecha observamos que estamos trabajando en el entorno virtual de python

![](https://github.com/Obijuan/Learn-simulations/blob/main/Log/Images/2024-04-04-n02-vscode-Ej01.png)  

Al ejecutar el programa se nos abre una ventana pequeña, de 300x300 con el cubo rojo:

![](https://github.com/Obijuan/Learn-simulations/blob/main/Log/Images/2024-04-04-n03-vscode-Ej01-cubo.png)  

Por la posición inicial de la cámara, este cubo se muestra en 2D. Pero utilizando el ratón y los controles de Blender podemos rotar la vista, desplazarla y hacer zoom

* Rueda del ratón: zoom dentro/fuera
* Botón izquierdo + arrastrar: rotar la cámara
* Botón central + arrastrar: Mover la cámara

![](https://github.com/Obijuan/Learn-simulations/blob/main/Log/Images/2024-04-04-n04-vscode-Ej01-cubo-rot.png)   

🚧 DEBUG 🚧  



