Vectors, as you will use them in this course, are ordered arrays of numbers. In notation, vectors are denoted with lower case bold letters such as 𝐱x. The elements of a vector are all the same type. A vector does not, for example, contain both characters and numbers. The number of elements in the array is often referred to as the _dimension_ though mathematicians may prefer _rank_. The vector shown has a dimension of 𝑛n. The elements of a vector can be referenced with an index. In math settings, indexes typically run from 1 to n. In computer science and these labs, indexing will typically run from 0 to n-1. In notation, elements of a vector, when referenced individually will indicate the index in a subscript, for example, the 0𝑡ℎ0th element, of the vector 𝐱  is 𝑥0x0. Note, the x is not bold in this case.![[Screenshot 2024-10-13 at 13.35.27.png]]
## NumPy Arrays
[[Numpy (np)]]
NumPy's basic data structure is an indexable, n-dimensional _array_ containing elements of the same type (`dtype`). Right away, you may notice we have overloaded the term 'dimension'. Above, it was the number of elements in the vector, here, dimension refers to the number of indexes of an array. A one-dimensional or 1-D array has one index. In Course 1, we will represent vectors as NumPy 1-D arrays. 

- 1-D array, shape (n,): n elements indexed [0] through [n-1]

Dimensiones:

Matriz : array 2-D
Vector :  array 1-D de 

### Creación de vectores
- Rutinas de NumPy que asignan memoria y rellenan arrays con valores"
	- `np.zeros(4)` y `np.zeros((4,))` crean un array de 4 elementos, todos ellos ceros.
	- `np.random.random_sample(4)` crea un array de 4 elementos, todos aleatorios entre 0 y 1.
	- En todos los casos, el a![[Screenshot 2024-10-13 at 13.21.09.png]]rray resultante tiene una **forma** `(4,)`, que es la manera en que NumPy indica un vector con 4 elementos.
	
	- Especificando valores manualmente
		- ![[Screenshot 2024-10-13 at 13.28.36.png]]




## Vector dot product



[[Regresión lineal multivariable]]