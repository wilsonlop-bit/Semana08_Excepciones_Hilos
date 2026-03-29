# Semana08 - Excepciones e Hilos

## Descripción

Proyecto en Java que simula una cuenta bancaria con varios cajeros (hilos) realizando retiros al mismo tiempo.

## Funcionalidad

* Cuenta con saldo inicial
* Métodos depositar y retirar
* Uso de hilos con Runnable
* Manejo de excepción personalizada

## Manejo de Excepciones

Se usa `SaldoInsuficienteException` cuando se intenta retirar más dinero del disponible.
Se captura en la clase Cajero para evitar que el programa falle.

## Sincronización

Con `synchronized`:

* Un hilo accede a la vez
* El saldo es correcto

Sin `synchronized`:

* Varios hilos acceden al mismo tiempo
* Puede haber errores (condición de carrera)

## Ejecución

Se crean 3 hilos (cajeros) que intentan retirar dinero y se muestra el saldo final en consola.
