# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo
**Matrícula:** 24531368
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue entender cuándo una variable ya no cabe en los registros disponibles y necesita guardarse temporalmente en memoria. También fue necesario calcular cuántas variables deben derramarse y determinar cuál registro puede liberarse.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
**C-R-E-O** 


[Contexto] Asignación de registros y derramamiento de memoria (Register Spilling) en un compilador de C.
[Rol] Experto en Compiladores y optimización en C.
[Especificación]
Implementa en C respetando "api_sesion33.h":
1. `int ranuras_derrame(int vivas, int registros);` -> Devuelve cuántos valores no cupieron en los registros (vivas - registros). Si caben todos o hay más registros que vivos, retorna 0 (nunca negativo).
2. `int victima_desalojo(const int *proximos, int n);` -> Devuelve el índice del valor con el próximo uso más lejano (el número más grande en el arreglo). Ante empate, devuelve el índice menor. Si `proximos == NULL` o `n <= 0`, retorna -1.
[Output]
Código limpio de las funciones en C sin función main() y compatible con GCC -Wall -Wextra -Werror.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion33.h"
#include <stddef.h>

int ranuras_derrame(int vivas, int registros) {
    if (vivas <= registros) {
        return 0;
    }
    return vivas - registros;
}

int victima_desalojo(const int *proximos, int n) {
    if (proximos == NULL || n <= 0) {
        return -1;
    }

    int indice_max = 0;
    int valor_max = proximos[0];

    for (int i = 1; i < n; i++) {
        if (proximos[i] > valor_max) {
            valor_max = proximos[i];
            indice_max = i;
        }
    }

    return indice_max;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que la función ranuras_derrame no validaba si los valores de variables vivas y registros disponibles eran negativos. Esto podría provocar resultados incorrectos al recibir cantidades que no representan una situación válida.

---
**Firma digital:** Juanp-Alvarado
