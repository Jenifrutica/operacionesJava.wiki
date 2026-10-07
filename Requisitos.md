# Requisitos

## Descripcion

Aplicacion de consola en Java que recibe **dos valores enteros** (`a` y `b`) y calcula las operaciones aritmeticas basicas.

## Alcance

| # | Requisito |
|---|-----------|
| 1 | Recibir dos valores enteros por consola. |
| 2 | Calcular suma, resta, multiplicacion y division. |
| 3 | Cada operacion en su propio metodo (minimo 4 metodos). |
| 4 | Aceptar solo numeros enteros; si la entrada no es entera, mostrar mensaje de error y volver a pedirla. |
| 5 | Manejar la division por cero con un mensaje de error. |
| 6 | Leer valores y mostrar resultados en la consola. |
| 7 | Incluir la potencia `a^b` implementada con un ciclo `for`. |

## Metodos implementados

- `sumar(int a, int b)`
- `restar(int a, int b)`
- `multiplicar(int a, int b)`
- `dividir(int a, int b)`
- `potencia(int base, int exponente)`
- `leerEntero(Scanner lector, String mensaje)` (validacion de entrada)

## Manejo de errores

- **Entrada no entera**: `Error: "..." no es un numero entero valido. Escriba un valor como 5, -3 o 42.`
- **Division por cero**: `operacion no valida, el divisor no puede ser cero.`
- **Exponente negativo**: `operacion no valida, el exponente no puede ser negativo.`
