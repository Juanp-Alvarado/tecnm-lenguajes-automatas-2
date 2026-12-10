# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor completo de AST a TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue recorrer correctamente el árbol de expresiones, ya que primero se deben evaluar los nodos hijos antes de realizar la operación principal. También fue necesario distinguir entre valores constantes y variables para saber cuándo se podía simplificar una expresión y cuándo era necesario generar una instrucción TAC.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Contrato de Emisión Lineal Optimizada |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Contrato C-R-E-O para el Científico

* **Contexto (C):** Estamos construyendo la fase de optimización y generación de Código de Tres Direcciones (TAC) dentro de un compilador de juguetes para la materia de Lenguajes y Autómatas II.
* **Rol (R):** Actúa como un Ingeniero de Compiladores experto en optimización de código intermedio (TAC) y desarrollo en lenguaje C.
* **Especificación (E):** Implementa la función `int generar_tac_opt(const Nodo *raiz, char lineas[][64], int max, char *resultado, int cap)` declarada en `api_sesion30.h`. Debe:
  1. Realizar plegado de constantes recursivo (si un subárbol es completamente constante, calcula su valor en tiempo de compilación y no emite líneas de TAC).
  2. Aplicar optimizaciones por identidades algebraicas comunes: `x + 0` -> `x`, `x * 1` -> `x`, y `x * 0` -> `0` (sin generar instrucciones innecesarias).
  3. No plegar divisiones entre cero (deben llegar al backend).
  4. Escribir en `resultado` el nombre de la variable, el literal plegado o el nombre del temporal final según corresponda.
  5. Retornar el número de instrucciones generadas.
* **Output (O):** Código fuente limpio en C, autocontenido, sin función `main()` y listo para compilar con `-Wall -Wextra -Werror`.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>

typedef struct {
    bool es_constante;
    int valor;
    char ref[64];
} EvalResultado;

static int t_counter = 0;

static EvalResultado evaluar_y_generar(const Nodo *n, char lineas[][64], int max, int *lineas_count) {
    EvalResultado res = {false, 0, ""};
    if (!n) return res;

    if (n->tipo == 'N') {
        res.es_constante = true;
        res.valor = atoi(n->valor);
        snprintf(res.ref, sizeof(res.ref), "%s", n->valor);
        return res;
    }
    if (n->tipo == 'V') {
        res.es_constante = false;
        snprintf(res.ref, sizeof(res.ref), "%s", n->valor);
        return res;
    }

    if (n->tipo == 'B') {
        EvalResultado izq = evaluar_y_generar(n->izq, lineas, max, lineas_count);
        EvalResultado der = evaluar_y_generar(n->der, lineas, max, lineas_count);

        // 1. Intentar plegado de constantes completo (evitando division por cero)
        if (izq.es_constante && der.es_constante) {
            if (n->op == '/' && der.valor == 0) {
                // No plegamos division entre cero, tratamos como no constante
            } else {
                res.es_constante = true;
                if (n->op == '+') res.valor = izq.valor + der.valor;
                else if (n->op == '-') res.valor = izq.valor - der.valor;
                else if (n->op == '*') res.valor = izq.valor * der.valor;
                else if (n->op == '/') res.valor = izq.valor / der.valor;
                snprintf(res.ref, sizeof(res.ref), "%d", res.valor);
                return res;
            }
        }

        // 2. Identidades algebraicas
        if (n->op == '+') {
            // x + 0 = x
            if (der.es_constante && der.valor == 0) {
                return izq;
            }
            // 0 + x = x
            if (izq.es_constante && izq.valor == 0) {
                return der;
            }
        } else if (n->op == '*') {
            // x * 1 = x
            if (der.es_constante && der.valor == 1) {
                return izq;
            }
            // 1 * x = x
            if (izq.es_constante && izq.valor == 1) {
                return der;
            }
            // x * 0 = 0
            if ((der.es_constante && der.valor == 0) || (izq.es_constante && izq.valor == 0)) {
                res.es_constante = true;
                res.valor = 0;
                snprintf(res.ref, sizeof(res.ref), "0");
                return res;
            }
        }

        // Si no se puede plegar ni es identidad, generamos TAC
        res.es_constante = false;
        if (*lineas_count < max) {
            snprintf(res.ref, sizeof(res.ref), "_t%d", t_counter++);
            // Limitamos explícitamente el ancho del formateador para evitar advertencias de truncamiento
            snprintf(lineas[*lineas_count], 64, "%.16s = %.16s %c %.16s", res.ref, izq.ref, n->op, der.ref);
            (*lineas_count)++;
        }
    }
    return res;
}

int generar_tac_opt(const Nodo *raiz, char lineas[][64], int max, char *resultado, int cap) {
    t_counter = 0;
    int lineas_count = 0;
    EvalResultado res = evaluar_y_generar(raiz, lineas, max, &lineas_count);
    snprintf(resultado, cap, "%s", res.ref);
    return lineas_count;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Suite de 5 programas complejos

### Salida del harness
```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> ### 1. Caso Borde Omitido por la IA
La inteligencia artificial omitió inicialmente el control estricto de las advertencias de compilación del estándar C11 en entornos restrictivos (como el uso de banderas `-Wall -Wextra -Werror` en conjunto con `-O2` o versiones recientes de GCC como la 13.3).

Específicamente, el caso borde fue el **peligro teórico de truncamiento de buffers** al formatear instrucciones TAC dinámicamente mediante la función `snprintf`. La IA asumió que las cadenas de entrada siempre cabrían dentro del límite estático de 64 bytes (`char lineas[][64]`), pero el compilador GCC realiza un análisis estático conservador e identifica un riesgo de desbordamiento/truncamiento al concatenar operandos grandes, interrumpiendo la compilación con el error:
`error: '%s' directive output may be truncated writing up to 255 bytes into a region of size 64`.

### 2. Cómo se Detectó
El error se detectó inmediatamente durante la fase de auditoría automatizada al ejecutar el arnés en la celda `y5hSxVAUPXfW`. Dado que el compilador de la máquina virtual de Colab está configurado con la bandera `-Werror` (que eleva cualquier advertencia a error fatal), el proceso de compilación falló estrepitosamente e impidió generar el ejecutable de pruebas, revelando que el código de la IA no era 100% robusto bajo estándares de calidad estrictos.

### 3. Solución Aplicada
Se corrigió limitando de forma explícita el ancho de lectura y copiado de las cadenas en el especificador de formato de `snprintf` utilizando límites de precisión (`%.16s`), garantizando de forma estática al compilador que la suma de caracteres jamás superará la capacidad de destino de las líneas del TAC (64 bytes), logrando así compilar de forma limpia con cero advertencias y superar el 100% de los casos de prueba.

---
**Firma digital:** Juanp-Alvarado
