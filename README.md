Este programa en Java genera una lista de estudiantes con matrícula, nombre e índice académico aleatorio.
Luego los ordena usando el algoritmo MergeSort, que puede ordenar de manera ascendente o descendente según el índice académico.

No requiere entrada manual, ya que los estudiantes y sus notas se generan aleatoriamente.

Salida ejemplo:
Antes
12345678-Estudiante #1-3.57
87654321-Estudiante #2-1.24
34567890-Estudiante #3-2.89

Despues
12345678-Estudiante #1-3.57
34567890-Estudiante #3-2.89
87654321-Estudiante #2-1.24

El MergeSort tiene complejidad O(n log n). Esto significa que para pocas notas, se ejecuta casi instantáneamente.
Pero al aumentar la cantidad de estudiantes, el tiempo de ejecución crece de forma proporcional a n log n.
