# Bitácora de Requerimientos y Auditoría IA — Sesión 27
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Indexación de Arreglos en TAC  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Cálculo de desplazamientos base + offset  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar el código manualmente, tuve que entender cómo se calcula la posición de un elemento dentro de un arreglo. En un arreglo de una dimensión se multiplica el índice por el tamaño del elemento, mientras que en uno de dos dimensiones primero se calcula la posición de la fila y después se suma la columna.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Aplanado de direcciones unidimensionales |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Al realizar el código manualmente, tuve que entender cómo se calcula la posición de un elemento dentro de un arreglo. En un arreglo de una dimensión se multiplica el índice por el tamaño del elemento, mientras que en uno de dos dimensiones primero se calcula la posición de la fila y después se suma la columna.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion27.h"
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int emitir_acceso(char lineas[][64], int max, const char *base, const char *indice, int ancho, int *temporales) {
    if (base == NULL) {
        return 0;
    }
    
    int t_offset = (*temporales)++;
    int t_dest = (*temporales)++;
    
    if (t_offset >= max || t_dest >= max) {
        return 0; 
    }
    
    // Genera: _t<offset> = indice * ancho
    snprintf(lineas[0], 64, "_t%d = %s * %d", t_offset, indice, ancho);
    // Genera: _t<dest> = base[_t<offset>]
    snprintf(lineas[1], 64, "_t%d = %s[_t%d]", t_dest, base, t_offset);
    
    return 2; // Retorna el número de instrucciones TAC generadas
}

int emitir_acceso_2d(char lineas[][64], int max, const char *base, const char *i, const char *j, int filas, int ancho, int *temporales) {
    if (base == NULL) {
        return 0;
    }
    
    int t_mult = (*temporales)++;
    int t_sum = (*temporales)++;
    int t_offset = (*temporales)++;
    int t_dest = (*temporales)++;
    
    if (t_mult >= max || t_sum >= max || t_offset >= max || t_dest >= max) {
        return 0;
    }
    
    // 1. _t0 = i * filas
    snprintf(lineas[0], 64, "_t%d = %s * %d", t_mult, i, filas);
    // 2. _t1 = _t0 + j
    snprintf(lineas[1], 64, "_t%d = _t%d + %s", t_sum, t_mult, j);
    // 3. _t2 = _t1 * ancho
    snprintf(lineas[2], 64, "_t%d = _t%d * %d", t_offset, t_sum, ancho);
    // 4. _t3 = base[_t2]
    snprintf(lineas[3], 64, "_t%d = %s[_t%d]", t_dest, base, t_offset);
    
    return 4; // Retorna el número de instrucciones TAC generadas
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Arreglos multidimensionales en TAC

### Salida del harness
```text
=== AUDITORIA SESION 27 - Desplazamientos para arreglos 1D y 2D ===
Caso                               esperado:              obtenido:              resultado
[ 1] 1D: i * 4                          esperado: _t0 = i * 4  obtenido: _t0 = i * 4  OK
[ 2] 1D: A[_t0]                         esperado: _t1 = A[_t0] obtenido: _t1 = A[_t0] OK
[ 3] 2D: i * 3                          esperado: _t0 = i * 3  obtenido: _t0 = i * 3  OK
[ 4] 2D: offset por ancho
     esperado: _t2 = _t1 * 4
     obtenido: _t2 = _t1 * 4
     -> OK
[ 5] 2D: M[_t2]                         esperado: _t3 = M[_t2] obtenido: _t3 = M[_t2] OK
[ 6] base NULL (sin acceso)             esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion27.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> En el caso de arreglos de dos dimensiones, es importante revisar que el parámetro utilizado para multiplicar el índice de fila corresponda a la cantidad de columnas de la matriz, ya que eso determina el desplazamiento correcto.

---
**Firma digital:** Juanp-Alvarado
