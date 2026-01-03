# Ideas o puntos a considerar para la implementacion

## HashMap

Pensarlo inicialmente como una lista unica a la cual van todas las palabras,
luego diferenciar por primera letra.

Si quiero insertar, tengo que chequear que la palabra no este definida.

H = \[\]
H.insert('queso') // H => \[<'queso', 1>\]
H.insert('queso') // H => \[<'queso', 2>\]
H.insert('quien') // H => \[<'quien', 1>, <'queso', 2>\]

Para esto hay que iterar la lista y leer cada nodo, hasta llegar al que
queremos incrementar. Si llegamos al final (nullptr), tenemos que insertar un
nuevo par. El mismo se inserta al principio y actualiza la 'cabeza' de la lista.

### Muchas Listas

Para hacer una implementacion mas eficiente, podemos tener 26 listas.
Cada lista corresponde a una letra del alfabeto, sin incluir la ñ.
Si guardamos las palabras en la lista que corresponde a su primer letra,
podemos buscarlas mas eficientemente.

H = \[
    \[\], //a
    ...
    \[\] //z
  \]
H.insert('hola')
H.insert('queso')
H.insert('quien')
H.insert('queso')
H.insert('pala')

H => \[
    \[\], //a
    ...
    \[<'hola', 1>\], //h
    ...
    \[<'pala', 1>\], //p
    \[<'quien', 1>, <'queso', 2>\], //q
    ...
    \[\] //z
  \]

## Concurrencia

El insert en listas es atomico.

Conflictos posibles: insert (incrementar), valor, maximo en HashMap