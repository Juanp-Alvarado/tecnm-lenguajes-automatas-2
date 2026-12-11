# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue identificar qué instrucción de salto corresponde a cada operador de comparación. También fue necesario distinguir entre las comparaciones con signo y sin signo, porque utilizan diferentes instrucciones en ensamblador.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto]
Traducción de operadores relacionales a saltos x86 (AT&T) y simulación de su evaluación lógica.

[Rol]
Programador experto en C y compiladores.

[Especificación]
Implementa en `ia_sesion36_c.c` las funciones declaradas en `api_sesion36.h`:
- const char *salto_para(const char *operador, int con_signo);
- int evaluar_salto(const char *operador, long a, long b);

Reglas:
- salto_para: Operadores: <, <=, >, >=, ==, !=. Con signo (1) -> jl, jle, jg, jge. Sin signo (0) -> jb, jbe, ja, jae. ==, != -> je, jne. No soportado/NULL -> "nop".
- evaluar_salto: Retorna 1 si "a <op> b" es verdadero usando tipos con signo, de lo contrario 0.
- Sin función `main()`, compila con -Wall -Wextra -Werror.

[Output]
Código limpio de C listo para compilar.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {
    if (operador == NULL) {
        return "nop";
    }
    
    if (strcmp(operador, "==") == 0) {
        return "je";
    }
    if (strcmp(operador, "!=") == 0) {
        return "jne";
    }
    
    if (con_signo) {
        if (strcmp(operador, "<") == 0) return "jl";
        if (strcmp(operador, "<=") == 0) return "jle";
        if (strcmp(operador, ">") == 0) return "jg";
        if (strcmp(operador, ">=") == 0) return "jge";
    } else {
        if (strcmp(operador, "<") == 0) return "jb";
        if (strcmp(operador, "<=") == 0) return "jbe";
        if (strcmp(operador, ">") == 0) return "ja";
        if (strcmp(operador, ">=") == 0) return "jae";
    }
    
    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    if (operador == NULL) {
        return 0;
    }
    
    if (strcmp(operador, "<") == 0) return a < b;
    if (strcmp(operador, "<=") == 0) return a <= b;
    if (strcmp(operador, ">") == 0) return a > b;
    if (strcmp(operador, ">=") == 0) return a >= b;
    if (strcmp(operador, "==") == 0) return a == b;
    if (strcmp(operador, "!=") == 0) return a != b;
    
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

### Salida del harness
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que existía una diferencia entre las dos funciones. La función salto_para sí contempla las comparaciones con signo y sin signo, pero evaluar_salto solamente realiza comparaciones con signo porque utiliza variables de tipo long.

---
**Firma digital:** Juanp-Alvarado
