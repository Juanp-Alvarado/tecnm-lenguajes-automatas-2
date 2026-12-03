# Bitácora de Requerimientos y Auditoría IA — Sesión 10
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 1: Mini-Evaluador de Expresiones  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Integración AST y Tipado Estático  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue realizar el análisis de las expresiones respetando el orden de las operaciones. Por ejemplo, una multiplicación debe resolverse antes que una suma, mientras que los paréntesis tienen prioridad sobre las demás operaciones. También fue necesario controlar el avance del apuntador dentro de la cadena para identificar correctamente los números y operadores.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Contrato formal de Frontend Semántico |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
C (Contexto): Analizador sintáctico por descenso recursivo en C (expr, termino, primaria) para evaluar expresiones aritméticas.
R (Rol): Experto en compiladores y lenguaje C.
E (Especificación):
Gramática: expr -> termino ((+|-)...)*, termino -> primaria ((*|/)...)*, primaria -> '(' expr ')' | digito+.
Ignorar espacios mediante saltar(p) antes de consumir tokens.
Guardar códigos de error en p->error: 1 para división entre cero y 2 para errores sintácticos (retornando 0).
Compilación limpia con -Wall -Wextra -Werror y sin función main().
O (Output): Implementación lista para usar en ia_sesion10_c.c que sea compatible con la cabecera api_sesion10.h.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion10.h"
#include 
#include 
#include 

typedef struct {
    const char *actual;
    int error;
} Parser;

static void saltar(Parser *p);
static long expr(Parser *p);
static long termino(Parser *p);
static long primaria(Parser *p);

/* Ignorar espacios */
static void saltar(Parser *p) {
    while (*p->actual != '\0' &&
           isspace((unsigned char)*p->actual)) {
        p->actual++;
    }
}

/* Leer numeros y parentesis */
static long primaria(Parser *p) {
    long valor = 0;

    saltar(p);

    if (p->error != 0) {
        return 0;
    }

    if (*p->actual == '(') {
        p->actual++;

        valor = expr(p);

        if (p->error != 0) {
            return 0;
        }

        saltar(p);

        if (*p->actual != ')') {
            p->error = 2;
            return 0;
        }

        p->actual++;
        return valor;
    }

    if (!isdigit((unsigned char)*p->actual)) {
int digito = *p->actual - '0';

        if (valor > (LONG_MAX - digito) / 10) {
            p->error = 2;
            return 0;
        }

        valor = valor * 10 + digito;
        p->actual++;
    }

    return valor;
}

/* Multiplicacion y division */
static long termino(Parser *p) {
    long valor = primaria(p);

    while (p->error == 0) {
        char operador;
        long siguiente;

        saltar(p);
        operador = *p->actual;

        if (operador != '*' && operador != '/') {
            break;
        }

        p->actual++;
siguiente = primaria(p);

        if (p->error != 0) {
            return 0;
        }

        if (operador == '*') {
            valor *= siguiente;
        } else {
            if (siguiente == 0) {
                p->error = 1;
                return 0;
            }

            if (valor == LONG_MIN && siguiente == -1) {
                p->error = 2;
                return 0;
            }

            valor /= siguiente;
        }
    }

    return valor;
}

/* Suma y resta */
static long expr(Parser *p) {
    long valor = termino(p);

    while (p->error == 0) {
    char operador;
        long siguiente;

        saltar(p);
        operador = *p->actual;

        if (operador != '+' && operador != '-') {
            break;
        }

        p->actual++;
        siguiente = termino(p);

        if (p->error != 0) {
            return 0;
        }

        if (operador == '+') {
            valor += siguiente;
        } else {
            valor -= siguiente;
        }
    }

    return valor;
}
/* Funcion principal del API */
long evaluar_expresion(const char *fuente, int *error) {
    Parser p;
    long resultado;

    if (error != NULL) {
        *error = 0;
    }

    if (fuente == NULL) {
        if (error != NULL) {
            *error = 2;
        }

        return 0;
    }

    p.actual = fuente;
    p.error = 0;

    resultado = expr(&p);

    saltar(&p);

    if (p.error == 0 && *p.actual != '\0') {
        p.error = 2;
    }

    if (error != NULL) {
        *error = p.error;
    }

    if (p.error != 0) {
        return 0;
    }

    return resultado;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Precedencia, paréntesis, división entre cero y sintaxis inválida

### Salida del harness
```text

=== AUDITORIA SESION 10 - Mini-evaluador de expresiones (Hito 1) ===
Caso                               esperado:              obtenido:              resultado
[ 1] "2+3*4"                            esperado: 14           obtenido: 14           OK
[ 2] "(2+3)*4"                          esperado: 20           obtenido: 20           OK
[ 3] "10/0" -> error 1                  esperado: 1            obtenido: 1            OK
[ 4] "2+" -> error 2                    esperado: 2            obtenido: 2            OK
[ 5] "  7 "                             esperado: 7            obtenido: 7            OK
[ 6] "5-10"                             esperado: -5           obtenido: -5           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion10.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que la IA sí verificaba el tamaño de los números que se leen desde la expresión y también controlaba la división entre cero. Sin embargo, faltaba comprobar si las operaciones de suma, resta y multiplicación podían producir un resultado fuera del límite permitido por el tipo long.

---
**Firma digital:** Juanp-Alvarado
