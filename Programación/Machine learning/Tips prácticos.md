
## Feature scaling

En un modelo de r l multivariable tienes diferentes features (x1,x2,x3..). Has de escoger los parámetros (en este caso w1,w2, w3..).
Trucos:
- Si x1 valor muy alto, probablemente w1 valor bajo. (Y viceversa)
- Si los features se encuentran en rangos muy distintos averiguar la w correcta para alcanzar coste 0 puede requerir muchos intentos.
	- Solución: modificar la escala
	 ![[Pasted image 20241015152550.png]]


#### Procedimientos:
- Lo normal
![[Pasted image 20241015152827.png]]

- Mean normalización: ![[Pasted image 20241015153142.png]]
- Z-score normalization
![[Pasted image 20241015153339.png]]


#### ¿Cuándo reescalar?
![[Pasted image 20241015155128.png]]
Ante la duda... reescala. Si no el descenso de gradiente te irá a 1 / h




## ¿Gradient descent funcionando correctamente?
![[Pasted image 20241015160002.png]]
- Tienes la opción del test automático. (no muy fiable, mejor mirar gráfico)

- ## Elige learning rate
![[Pasted image 20241015160419.png]]
- Si el coste no va en todas las iteraciones para abajo puede deberse a dos razones:
		-Learning rate demasiado alto
		-Error en código: ej signo positivo en lugar de negativo.
	- Solución¿?comprobación: probar con una learning rate muy. muy pequeña. Si en este caso J no decrece en cada una de las iteraciones --> error en el código.
	- si learning rate demasiado pequeño costará muchas iteraciones J=0. muy lento

- #### Estrategia profe
![[Pasted image 20241015160844.png]]
 Empieza primero con 0.001, observa curva de aprendizaje. Si J desciende muy lento pues prueba con 0.003 (x3) y así sucesivamente.