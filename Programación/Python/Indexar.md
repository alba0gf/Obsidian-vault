Extraer un elemento de una lista haciendo referencia a su posición (índice).

```Python 
amigos = ['alba', 'guille', 'miguel', 'lucy', 'blanca']
amigos[0]
```
-> 'alba'

- alba(0), guille(1), miguel(2)... Python indexa desde 0.



- **NumPy empieza indexando en 0**. 
Cuando quieres indexar un número conviene olvidar los números presentes en tu lista, simplemente pensar en el índice de cada elemento de la lista. EMPIEZA A CONTAR DESDE 0!!!!!!!!!
```python
a = np.arange(10)      ### --> esto genera vector [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# acceder al 2:
print(a[2])    
```


- **Índices negativos cuentan desde el final**.
```python
a = np.arange(10)      ### --> esto genera vector [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# acceder al penúltimo (nº8):
print(a[-2])    
```