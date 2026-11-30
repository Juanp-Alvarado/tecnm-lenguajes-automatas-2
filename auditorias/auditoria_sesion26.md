# Bitácora de Requerimientos y Auditoría IA — Sesión 26
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** TAC para Llamadas a Funciones  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones param, call y return  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Al realizar las instrucciones manualmente, tuve que cuidar el orden en que se generan los parámetros antes de realizar la llamada a la función. También fue necesario contar correctamente los argumentos para que la instrucción CALL tuviera el número esperado. Otra dificultad fue manejar las funciones que no reciben parámetros o que no devuelven un resultado, además de revisar que hubiera suficiente espacio en el arreglo para guardar todas las instrucciones.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de paso de argumentos TAC |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Contrato C-R-E-O

**Contexto (C):** Generador de código intermedio (TAC) en C para llamadas a funciones y retornos.

**Rol (R):** Programador experto en C (estricto con `-Wall -Wextra -Werror`).

**Especificación (E):**
Implementa las siguientes funciones de `api_sesion26.h`:
1. `int emitir_llamada(char lineas[][64], int max, int *n, const char *funcion, const char *a1, const char *a2, const char *resultado);` 
   - Si `a1` o `a2` no son NULL, guarda secuencialmente `"PARAM %s"` en `lineas[*n]` e incrementa `*n` (sin exceder `max`).
   - Genera el `CALL`. Si `resultado` no es NULL: `"%s = CALL %s, %d"`. Si es NULL: `"CALL %s, %d"` (donde `%d` es el número de parámetros reales, de 0 a 2).
   - Guarda el `CALL` en `lineas[*n]` e incrementa `*n`. Retorna `1` si tiene éxito o `0` si se excede `max`.

2. `void emitir_return(char *dst, int cap, const char *valor);`
   - Usa `snprintf` para escribir de forma segura en `dst` (máximo `cap` caracteres).
   - Si `valor` no es NULL: `"RETURN %s"`. Si es NULL: `"RETURN"`.

**Output (O):** Código puro en C listo para compilar, sin `main()`, incluyendo `<stdio.h>` y `<string.h>`.
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion26_c.c
/* ia_sesion26_c.c - Fase 2: El Cientifico
 * 
 * Implementación óptima basada en el contrato C-R-E-O.
 */
#include "api_sesion26.h"
#include <stdio.h>
#include <string.h>

int emitir_llamada(char lineas[][64], int max, int *n, const char *funcion, const char *a1, const char *a2, const char *resultado) {
    int params = 0;

    // Emitir primer parámetro si no es NULL
    if (a1 != NULL) {
        if (*n >= max) return 0;
        snprintf(lineas[*n], 64, "PARAM %s", a1);
        (*n)++;
        params++;
    }

    // Emitir segundo parámetro si no es NULL
    if (a2 != NULL) {
        if (*n >= max) return 0;
        snprintf(lineas[*n], 64, "PARAM %s", a2);
        (*n)++;
        params++;
    }

    // Emitir la instrucción CALL
    if (*n >= max) return 0;
    if (resultado != NULL) {
        snprintf(lineas[*n], 64, "%s = CALL %s, %d", resultado, funcion, params);
    } else {
        snprintf(lineas[*n], 64, "CALL %s, %d", funcion, params);
    }
    (*n)++;

    return 1;
}

void emitir_return(char *dst, int cap, const char *valor) {
    if (valor != NULL) {
        snprintf(dst, cap, "RETURN %s", valor);
    } else {
        snprintf(dst, cap, "RETURN");
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Llamadas anidadas f(g(x))

### Salida del harness
```text
=== AUDITORIA SESION 26 - Llamadas, parametros y retorno ===
Caso                               esperado:              obtenido:              resultado
[ 1] PARAM x                            esperado: PARAM x      obtenido: PARAM x      OK
[ 2] PARAM y                            esperado: PARAM y      obtenido: PARAM y      OK
[ 3] CALL con dos argumentos
     esperado: _t0 = CALL f, 2
     obtenido: _t0 = CALL f, 2
     -> OK
[ 4] llamada anidada f(g(x))
     esperado: _t1 = CALL f, 1
     obtenido: _t1 = CALL f, 1
     -> OK
[ 5] CALL sin argumentos
     esperado: _t0 = CALL p, 0
     obtenido: _t0 = CALL p, 0
     -> OK
[ 6] RETURN con valor                   esperado: RETURN _t0   obtenido: RETURN _t0   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion26.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Identifiqué que la función podía comenzar a escribir parámetros y después quedarse sin espacio para la instrucción CALL. Esto podía dejar el arreglo con instrucciones incompletas. Para solucionar el problema, se calcula primero la cantidad de líneas necesarias y se revisa la capacidad antes de escribir.

---
**Firma digital:** Juanp-Alvarado
