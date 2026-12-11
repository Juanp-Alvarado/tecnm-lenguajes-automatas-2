# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue identificar qué registros corresponden a los argumentos enteros y cuáles se utilizan para los argumentos flotantes. También fue necesario controlar la cantidad de argumentos que pueden enviarse mediante registros antes de tener que colocarlos en la pila.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Contrato C-R-E-O (Fase 2)

* **C**ontexto: Implementación de un asignador de registros para la convención de llamadas System V AMD64 en C.
* **R**ol: Diseñador de compiladores experto en optimización y convenciones de llamadas (ABI).
* **E**specificación: Implementar `registro_argumento(int indice, char tipo)` y `en_pila(int total, int flotantes)` según `api_sesion35.h`.
  * Enteros ('e') usan: `%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9` (máximo 6).
  * Flotantes ('f') usan: `%xmm0` a `%xmm7` (máximo 8).
  * Si exceden el límite, devolver `"pila"`.
  * `en_pila` calcula cuántos de los `total` argumentos quedan en la pila, conociendo cuántos de ellos son `flotantes`.
* **O**utput: Código C limpio, eficiente y compatible con `-Wall -Wextra -Werror` sin función `main`.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion35.h"
#include <stddef.h>

const char *registro_argumento(int indice, char tipo) {
    if (tipo == 'e') {
        static const char *registros_enteros[] = {
            "%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9"
        };
        if (indice >= 0 && indice < 6) {
            return registros_enteros[indice];
        }
    } else if (tipo == 'f') {
        static const char *registros_flotantes[] = {
            "%xmm0", "%xmm1", "%xmm2", "%xmm3",
            "%xmm4", "%xmm5", "%xmm6", "%xmm7"
        };
        if (indice >= 0 && indice < 8) {
            return registros_flotantes[indice];
        }
    }
    return "pila";
}

int en_pila(int total, int flotantes) {
    int enteros = total - flotantes;
    int enteros_en_pila = (enteros > 6) ? (enteros - 6) : 0;
    int flotantes_en_pila = (flotantes > 8) ? (flotantes - 8) : 0;
    return enteros_en_pila + flotantes_en_pila;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

### Salida del harness
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que la función en_pila no valida que la cantidad total de argumentos y la cantidad de argumentos flotantes sean valores válidos. Por ejemplo, si se recibe una cantidad negativa o si los argumentos flotantes son mayores que el total, la resta puede producir un resultado incorrecto.

---
**Firma digital:** Juanp-Alvarado
