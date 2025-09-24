Numpy (np)

- **np.array()**: se utiliza para crear estructuras de datos de una o más dimensiones ej: vectores, matrices, tensores.
	- Esto permite reducir el espacio respecto a las listas numéricas convencionales.
- **shape**: es un método de un objeto que te otorfa las dimensiones de un objeto estructurado en más de una dimension (también puede ser de 1 d supongo). Vamos que de una matriz te va a dar el número de filas y el de columnas.

```Python
import numpy as np

x_train = np.array([[1, 2], [3, 4], [5, 6]])

print(x_train)
```
--> ![[Screenshot 2024-10-11 at 12.37.40.png]]


``` python
print(x_train.shape) # número de filas y de columnas
```
--> (3, 2).  

```Python
print(x_train.shape[0])  # Número de filas (ejemplos)
```
--> 3

``` python
print(x_train.shape[1])  # Número de columnas (características)
```
--> 2


--> (3, 2).  # la matriz tiene 3 filas y 2 columnas




Ej: Definición de training set en ml.  
```python 
	x_train = np.array([1.0, 2.0])        
	y_train = np.array([300.0, 500.0])           
```
x_train.shape..... (Kaggle)

