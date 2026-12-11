# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo 
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue calcular correctamente cuántos bloques de memoria se necesitan dependiendo del tamaño de los objetos. También tuve que considerar que el resultado de una multiplicación puede ser demasiado grande para guardarse en una variable de tipo int.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Contrato C-R-E-O 

**C:** Backend de compilador en C. Auditar memoria por arenas y fugas.
**R:** Programador experto en C estricto (`-Wall -Wextra -Werror`).
**E:** Implementar en `api_sesion39.h`:
  1. `int bloques_arena(int obj, int tam, int bloq)`: Retorna bloques necesarios de tamaño `bloq` para alojar `obj` de tamaño `tam`. Redondeo hacia arriba. Si `obj <= 0`, retorna 0.
  2. `int fugas_en_log(const char *log)`: Analiza tokens de un string separados por espacios. `m` (reserva), `f` (libera). Retorna remanentes sin liberar. Si hay `f` de más o tokens inválidos, retorna -1.
**O:** Solo código C limpio sin `main()`.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion39.h"
#include <string.h>
#include <stdlib.h>

int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos <= 0 || tamano <= 0 || bloque <= 0) return 0;
    long long total = (long long)objetos * tamano;
    return (total + bloque - 1) / bloque;
}

int fugas_en_log(const char *log) {
    if (!log) return -1;
    
    size_t len = strlen(log);
    char *dup = (char *)malloc(len + 1);
    if (!dup) return -1;
    memcpy(dup, log, len + 1);
    
    int activas = 0, ok = 1;
    char *tok = strtok(dup, " ");
    while (tok) {
        if (strcmp(tok, "m") == 0) {
            activas++;
        } else if (strcmp(tok, "f") == 0) {
            if (--activas < 0) { ok = 0; break; }
        } else {
            ok = 0;
            break;
        }
        tok = strtok(NULL, " ");
    }
    free(dup);
    return ok ? activas : -1;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

### Salida del harness
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que la función bloques_arena podía calcular correctamente el espacio utilizando long long, pero no comprobaba si la cantidad final de bloques excedía el límite de un entero. Esto podía provocar que un resultado demasiado grande se convirtiera incorrectamente al tipo int. 

---
**Firma digital:** Juanp-Alvarado
