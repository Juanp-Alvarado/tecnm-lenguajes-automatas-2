# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo
**Matrícula:** 24531368
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue integrar las diferentes partes del compilador para que pudieran trabajar juntas. Fue necesario manejar una tabla de variables, reconocer los nombres, leer los valores y realizar las operaciones antes de devolver un resultado.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
C (Contexto): Intérprete minimalista en C para procesar expresiones y asignaciones.
R (Rol): Programador experto en compiladores y optimización en C.
E (Especificación): Implementar ejecutar_programa que procese asignaciones y return con expresiones simples (máximo 16 variables), retornando el valor del return o 0 si no hay o es inválido.
O (Output): Código C limpio, compacto, sin main y compatible con -Wall -Wextra -Werror.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion40.h"
#include <string.h>
#include <ctype.h>

static const char *saltar(const char *p) {
    while (*p == ' ' || *p == '\t' || *p == '\n' || *p == '\r') p++;
    return p;
}

static int es_letra(char c) { return isalpha((unsigned char)c) || c == '_'; }
static int es_alnum(char c) { return isalnum((unsigned char)c) || c == '_'; }

static const char *leer_nombre(const char *p, char *d, int cap) {
    int len = 0;
    while (es_alnum(*p)) {
        if (len < cap - 1) d[len++] = *p;
        p++;
    }
    d[len] = '\0';
    return p;
}

static long buscar(const Variable *vars, int n, const char *nombre) {
    for (int i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) return vars[i].valor;
    }
    return 0;
}

static const char *leer_atomo(const char *p, const Variable *vars, int n, long *val) {
    p = saltar(p);
    int sig = 1;
    if (*p == '+' || *p == '-') {
        if (*p == '-') sig = -1;
        p++;
        p = saltar(p);
    }
    if (*p >= '0' && *p <= '9') {
        long v = 0;
        while (*p >= '0' && *p <= '9') v = v * 10 + (*p++ - '0');
        *val = sig * v;
        return p;
    }
    if (es_letra(*p)) {
        char nom[16];
        p = leer_nombre(p, nom, 16);
        *val = sig * buscar(vars, n, nom);
        return p;
    }
    *val = 0;
    return p;
}

static long evaluar(const char *p, const Variable *vars, int n, const char **fin) {
    long a = 0, b = 0;
    p = leer_atomo(p, vars, n, &a);
    p = saltar(p);
    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p++;
        p = leer_atomo(p, vars, n, &b);
        if (op == '+') a += b;
        else if (op == '-') a -= b;
        else a *= b;
    }
    *fin = p;
    return a;
}

long ejecutar_programa(const char *fuente) {
    if (!fuente) return 0;
    Variable tabla[16];
    int n_vars = 0;
    const char *p = fuente;
    while (*p) {
        p = saltar(p);
        if (!*p) break;
        if (es_letra(*p)) {
            char tok[16];
            const char *prox = saltar(leer_nombre(p, tok, 16));
            if (strcmp(tok, "return") == 0) {
                const char *fin;
                return evaluar(prox, tabla, n_vars, &fin);
            } else if (*prox == '=') {
                const char *fin;
                long val = evaluar(prox + 1, tabla, n_vars, &fin);
                int idx = -1;
                for (int i = 0; i < n_vars; i++) {
                    if (strcmp(tabla[i].nombre, tok) == 0) { idx = i; break; }
                }
                if (idx != -1) {
                    tabla[idx].valor = val;
                } else if (n_vars < 16) {
                    strcpy(tabla[n_vars].nombre, tok);
                    tabla[n_vars++].valor = val;
                }
                p = fin;
            } else {
                p = prox;
            }
        } else {
            p++;
        }
        p = saltar(p);
        if (*p == ';') p++;
    }
    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Seis programas representativos (la batería de 10 va en el proyecto)

### Salida del harness
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que la función leer_nombre podía truncar los nombres de las variables cuando superaban los 15 caracteres, sin avisar que había ocurrido ese problema. Esto podía provocar que dos variables diferentes terminaran siendo interpretadas como si fueran la misma.

---
**Firma digital:** Juanp-Alvarado
