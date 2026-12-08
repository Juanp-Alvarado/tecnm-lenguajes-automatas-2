# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368 
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue relacionar las operaciones del código intermedio TAC con las instrucciones que se utilizan en ensamblador. También fue necesario interpretar correctamente la estructura de cada instrucción, separando el identificador temporal, los operandos y el operador.



---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Prompt C-R-E-O 

**Contexto:** Traductor de TAC a x86-64 en un compilador didáctico.
**Rol:** Experto en C (C11) de bajo nivel.
**Especificación:** Implementar bajo el contrato de `api_sesion31.h`:
1. `const char *mnemonico(char op)`: Retorna `"addq"` para `'+'`, `"subq"` para `'-'`, `"imulq"` para `'*'`, o `"nop"` para otro operador.
2. `long ejecutar_tac(const char *tac)`: Analiza `"tN = A op B"` (donde `A`, `B` son `long` y `op` es operador) y devuelve el resultado de la operación. Retorna `0` si es inválido.
**Output:** Solo el código limpio en C para `ia_sesion31_c.c` sin `main()`.

```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion31.h"
#include <stdio.h>
#include <string.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+':
            return "addq";
        case '-':
            return "subq";
        case '*':
            return "imulq";
        default:
            return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    if (tac == NULL) {
        return 0;
    }

    int temp_id = 0;
    long operando_a = 0;
    long operando_b = 0;
    char op = '\0';

    /* El formato esperado es "t%d = %ld %c %ld" */
    int leidos = sscanf(tac, "t%d = %ld %c %ld", &temp_id, &operando_a, &op, &operando_b);

    if (leidos != 4) {
        return 0;
    }

    switch (op) {
        case '+':
            return operando_a + operando_b;
        case '-':
            return operando_a - operando_b;
        case '*':
            return operando_a * operando_b;
        default:
            return 0;
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

### Salida del harness
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que el código original no comprobaba si existían caracteres adicionales después de la instrucción TAC. Por ejemplo, podía recibir una operación válida seguida de texto que no formaba parte de la expresión.

---
**Firma digital:** Juanp-Alvarado
