```python

model = tf.keras.Sequential([
tf.keras.Input(shape=(1,)),
tf.keras.layers.Dense(units=1) ])

model.compile(optimizer='sgd', loss='mean_squared_error') 

xs = np.array([-1.0, 0.0, 1.0, 2.0, 3.0, 4.0], dtype=float) 
ys = np.array([-3.0, -1.0, 1.0, 3.0, 5.0, 7.0], dtype=float) 


model.fit(xs, ys, epochs=500) 

model.predict(np.array([10.0]))
```



API in tensor flow : keras --> for defining neural networks
- Seq
- Input: expected shape of your input. (in this case only 1 value or single number)
- Layers: one dense = one later , unit1 = 1 neuron
	- Dense: layer of connected neurons
```python

model = tf.keras.Sequential([
tf.keras.Input(shape=(1,)),
tf.keras.layers.Dense(units=1) ])
```


- Loss function
- Optimizer --> Utiliza stochastic gradient descent. It readjustes the weights pero su objetivo directo no es evitar el overfitting si no disminuir el coste.
```Python
model.compile(optimizer='sgd', loss='mean_squared_error') 
```




Model.fit: Does the Training. Epochs = times training loop through all the examples, es decir, una iteraciónn completa a través del conjunto de entrenamiento: 
1 training loop = guess, meassure with cost function accuracy repite

Cada epoch se realiza en un número determinado de pasos (Steps), dependiendo del tamaño del Batch
Batch: Agrupa los training examples. Ej Tienes 100 training examples. Determinas un Batch = 5. Entonces recorreso un Epoch (una vuelta completa al training example) en 20 steps. :D
model.fit(xs, ys, epochs=500) model.predict(np.array([10.0]))


- ¿Elegir muchos o pocos epochs?
Seleccionar más epochs permite al modelo aprender patrones complejos.
Demasiados epochs riesgo de overfitting.
``` python
model.fit(xs, ys, epochs=500) model.predict(np.array([10.0]))
```


 