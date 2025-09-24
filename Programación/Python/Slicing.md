Los 3 primeros planetas
```python
planets[0:3]
```


Los 3 últimos
```python
planets[3:]
```


All the planets except the first and last
```python
planets[1:-1]
```




**start : stop : step**
- `start`: El índice donde quieres que empiece la selección (en este caso, `2`).
- `stop`: El índice donde quieres que termine, pero **no incluye** el valor en el índice `stop` (en este caso, `7`).
- `step`: El incremento o paso entre cada elemento seleccionado

a         = [0 1 2 3 4 5 6 7 8 9]
```python
#acede a5 consecutive elements (start:stop:step)
c = a[2:7:1];     print("a[2:7:1] = ", c)

#acede 3 elements separated by two 
c = a[2:7:2];     print("a[2:7:2] = ", c)
```
-->
a[2:7:1] =  [2 3 4 5 6]
a[2:7:2] =  [2 4 6]