
- **Básicos
	![[Pasted image 20241002103325.png]]

 - **Terminología**
	![[Pasted image 20241002103631.png]]

Con tu training set entrenas al algoritmo generando un modelo (=función).
Con tu modelo = función = hipótesis puedes generar una predicción = y- hat a partir de un valor x.
y-hat = predicción


Función lineal
	![[Pasted image 20241003170410.png]]

### Función de Coste
![[Pasted image 20241002105318.png]]

- Función de la función de coste: La función de coste es una representación del error (la distancia entre el valor predicho y-hat y el valor y para cada caso de x, ) entre los puntos del training set y la recta elegida según los valores de w y n determinados.
- En ella los valores de w y n más acertados para que la función (fw,n(x)) sea la más representativa , es decir la función que linear que se encuentre más cercana a todos los puntos correspondientes a los training examples, serán los que hagan que J sea mínima.
- Para un valor de w y b elegidos se calcula la función de coste  iterando por cada training example (i). Osea que la función de coste se tiene que ejecutar (m) veces.

- I**ntuición: En la función de coste hallamos los valores de w y n para los que J es 0 o el mínimo valor posible. Los valores de n y m que hagan que J sea el menor serán los más adecuados para la función f(x).** 
	- **Objetivo**: *elegir los valores de w y n para **minimizar J
	 ![[Pasted image 20241002110036.png]]
	 
- Visualización:
	![[Pasted image 20241002110431.png]]




## Entrenar al modelo de regresión lineal

### Descenso de gradiente

[[Pasted image 20241002152847.png]]

### Descenso de gradiente intuición
[[Pasted image 20241002153447.png]]
**- Learning rate**
		Cuando eliges el learning rate correcto, tu nueva w (es decir, la w que has calculado con la función de gradiente) pasa a ser = a la w anterior. ¿Por qué?
		Cuando nos situamos en el punto mínimo de la función de coste J, la pendiente en ese punto es 0, por lo que la derivada en ese punto es 0. 
		



#### En resumen
Tiees una serie de datos recogidos en el training set. Estos datos se representan como puntos en un gráfico con ejes x e y. 
Tu objetivo es hallar un modelo que se ajuste a estos datos para así poder predecir nuevos outputs (f_wb) a partir de imputs(x) que no están previamente presentes en el training set. 
En el caso de la regresión lineal contamos con datos que siguen una tendencia lineal, y que por lo tanto se ajustan a un modelo de regresión lineal es decir: a una recta --> f_wb = x * w + b . Donde w = pendiente(pesos) y b es = al eje de ordenadas.

Para encontrar la la recta que represente nuestros datos, es decir para encontrar la ecuación f_wb = x * w + b hemos de hallar los valores de w y b. Para hacerlo contamos con dos herramientas, la función de coste y la función de gradiente.
- La función de coste J nos informa del error entre la predicción (f_wb) y el punto y real para cada ejemplo del trainig set.
- El descenso de gradiente nos permite encontrar los datos de w y b correctos, es decir, los datos que hacen que el coste = 0. 
	- Esta ecuación utiliza J.