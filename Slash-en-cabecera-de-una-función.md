Al parecer, el símbolo de slash o barra inclinada `/` se utiliza en la signaturas de las funciones de Python para separar parámetros [solamente posicionales](https://peps.python.org/pep-0436/#functions-with-positional-only-parameters) de los que no. Así por ejemplo una función:

```
def f(a, b, /, c):
    pass
```

arrojará un error `TypeError` cuando nombremos los parámetros a o b al llamarla como aquí: `f(a=1, b=2)`.