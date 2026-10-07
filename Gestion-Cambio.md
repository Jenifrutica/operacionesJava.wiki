# Gestion del cambio

## Situacion

Una vez aprobado el documento de requisitos y con el codigo, los tests y la evidencia entregados, el cliente solicita un nuevo requerimiento:

> Incluir una quinta operacion: la potencia del numero `a` elevada a la potencia del numero `b`, realizada con un ciclo `for`.

## Analisis

| Aspecto | Detalle |
|---------|---------|
| Tipo de cambio | Nuevo requisito funcional. |
| Alcance | Agregar el metodo `potencia(int base, int exponente)` y mostrarlo en consola. |
| Impacto | Bajo. No modifica las operaciones existentes; solo se agrega un metodo y una linea de salida. |
| Riesgo | Bajo: codigo aislado y facil de probar. |

## Acuerdo con el cliente

Se informa al cliente que el cambio es viable con bajo impacto, se actualiza el documento de requisitos (queda como quinta operacion) y se acuerda incluirlo en la entrega.

## Implementacion

- Metodo `potencia(int base, int exponente)` con ciclo `for`.
- Validacion: si el exponente es negativo, se muestra `operacion no valida, el exponente no puede ser negativo.`
- Se agregan los casos de prueba de potencia a las pruebas unitarias.

## Resultado

Requerimiento aprobado e implementado; el proyecto pasa de 4 a 5 operaciones.
