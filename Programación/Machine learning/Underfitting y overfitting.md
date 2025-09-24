Existen 2 tipos de problemas:
![[Pasted image 20241023164238.png]]

### Solucionar overfitting
- ![[Pasted image 20241023165551.png]]
- ![[Pasted image 20241023165635.png]]
- ![[Pasted image 20241023165651.png]]



#### Regularización
1. Regresión lineal

- Regularizar cost function
![[Pasted image 20241023172421.png]]
	- Un valor de lamda muy pequeño --> overfitting
	- Un valor de lamda muy grande --> underfitting (disminuye los valores de w en exceso, pudiendo incluso llegar a reducirlos a 0)



- Regularizar descenso de gradiente
![[Pasted image 20241023172650.png]]
En este caso tan solo añades el lamda.. a cada iteración de descenso de gradiente  de w (de b no obv)


2. Regularizar regresión logistica
![[Pasted image 20241023172838.png]]
- Coste y gradiente