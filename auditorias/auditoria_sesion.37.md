# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue entender cómo se conectan las diferentes etapas de un compilador. El frontend se encarga de analizar el código fuente, posteriormente se genera el código intermedio TAC y finalmente el backend lo convierte en instrucciones de ensamblador.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Prompt C-R-E-O 

```text
[Contexto] Compilador en C (x86-64).
[Rol] Ingeniero de Compiladores experto.
[Especificación]
Implementa: `int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);` 
Requisitos:
1. Escribe en `salida`: .text, .globl <nombre>, <nombre>:, prólogo (pushq %rbp, movq %rsp, %rbp), cuerpo (movq $<retorno>, %rax) y epílogo (leave, ret). Cada uno con '\n'.
2. Si `nombre` o `salida` son NULL, o si el código supera `cap` (incluido '\0'), no escribas nada y retorna -1.
3. Retorna 0 si todo es exitoso.
4. Código limpio compatible con C11 (-Wall -Wextra -Werror).
[Output] Código C para `ia_sesion37_c.c` con sus cabeceras necesarias.
```
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion37.h"
#include <stdio.h>
#include <string.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    if (nombre == NULL || salida == NULL || cap <= 0) {
        return -1;
    }

    /* Buffer temporal para medir con seguridad el tamaño requerido */
    char temp[512];
    int escrito = snprintf(temp, sizeof(temp),
                           ".text\n"
                           ".globl %s\n"
                           "%s:\n"
                           "pushq %%rbp\n"
                           "movq %%rsp, %%rbp\n"
                           "movq $%d, %%rax\n"
                           "leave\n"
                           "ret\n",
                           nombre, nombre, retorno);

    /* Si snprintf trunco o hubo un error de escritura */
    if (escrito < 0 || escrito >= (int)sizeof(temp)) {
        return -1;
    }

    /* Verificar si cabe en el buffer de salida respetando el terminador nulo */
    if (escrito >= cap) {
        return -1;
    }

    /* Copiar con seguridad el resultado final */
    memcpy(salida, temp, escrito + 1);
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que la IA utilizaba un arreglo temporal de 512 caracteres para generar el código ensamblador. Esto representa una limitación, porque si el nombre de la función es demasiado largo, el contenido puede superar ese espacio y provocar que la función regrese un error, aunque el buffer de salida tenga capacidad suficiente.

---
**Firma digital:** Juanp-Alvarado
