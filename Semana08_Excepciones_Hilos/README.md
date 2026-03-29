Cuando usamos synchronized en los métodos:

Solo un hilo puede acceder al método a la vez.
Se evita que varios cajeros retiren dinero al mismo tiempo.
El saldo se mantiene correcto.

Sin synchronized:

Varios hilos acceden al mismo tiempo.
Puede haber errores (ej: saldo negativo o inconsistencias).
Se produce una condición de carrera (race condition).