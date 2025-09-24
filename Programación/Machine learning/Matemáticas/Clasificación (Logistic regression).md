![[Pasted image 20241022095609.png]]
## Regresión logística
![[Pasted image 20241022100817.png]]
![[Pasted image 20241022100844.png]]
![[Pasted image 20241022100920.png

### Decision boundary
[[Decision boundary]]

### Logistic lost function = cost function
(importante en última diapo)
(Creo que se le llama cost function al sumatorio de todas las perididas individuales de cada training example=losses)
![[Pasted image 20241022121047.png]]
The squared error cost function is not suitable and introducing a new loss function.

**Logistic loss function**
Defining a New Loss Function
- A new loss function is introduced for logistic regression, defined based on the true label and the predicted probability.
- The loss function is structured to ensure that the overall cost function remains convex, allowing for reliable convergence using gradient descent.

Incentives for Accurate Predictions

- When the true label is 1, the loss function encourages predictions close to 1, minimizing the loss.
- Conversely, when the true label is 0, the loss function penalizes predictions close to 1, promoting accuracy in classification.
![[Pasted image 20241022120930.png]]

- Ejemplo - gráfico que me ha costado entender: Lo importante es que si el valor positivo es igual a 1 --> y = 1  (ejemplo real) entonces una predicción de 1 lleva a una L(loss)=0, por el contrario si la predicción es 0, es decir se aleja de y=1 entonces la péridda será = infinito.
	- ¿Porqué infinito?: por que logaritmo de 0 = infinito
![[Pasted image 20241022120952.png]]

--> Lo importante es esto !!!!!
	Lo que creo que ocurre es que se utiliza cada una de las ecuaciones dependiendo de si el valor concreto del training example para el que estás calculando la péridoda es 0 o 1.

#### Simplified loss function
![[Pasted image 20241023152523.png]]
![[Pasted image 20241023152631.png]]
- Se usa la PRIMERA!!!! 
IMPORTANTE: La primera es igual a cada Pérdida individual.

	$lossi​=−y[i]⋅log(f(w,b))−(1−y[i])⋅log(1−f(w,b))$
	

## Descenso de gradiente
![[Pasted image 20241023160901.png]]
Se parece al descenso de gradiente pero no lo es. El significado de f_wb(x) es distinto, en este caso es igual a s(z)



