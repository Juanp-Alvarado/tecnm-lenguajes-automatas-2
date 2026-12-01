# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Plegado y simplificación de constantes  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue identificar cuándo los operandos de una operación eran números constantes y cuándo eran variables. También fue necesario considerar casos especiales, como las divisiones entre cero y los resultados que pueden superar el límite de un entero. Otro detalle fue cuidar el tamaño del arreglo de salida para evitar escribir más caracteres de los permitidos.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reducción estática en compilación |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Contrato C-R-E-O para la IA:

Contexto: Compilador de tres direcciones (TAC) con optimizador local en C.
Rol: Ingeniero de Compiladores experto en C (C11).
Especificación:
Implementa:
void plegar(char *dst, int cap, const char *res, const char *op, const char *a, const char *b);
Requisitos:
1. Pliega solo si 'a' y 'b' son enteros válidos (usa strtol o sscanf estricto).
2. Operaciones (+, -, *, /) generan: "<res> = <resultado_calculado>". No plegar si hay división entre 0 (dejar original: "<res> = <a> / <b>").
3. Identidades algebraicas con variables (x+0, 0+x, x-0, x*1, 1*x -> "<res> = x"; x*0, 0*x -> "<res> = 0").
4. Si no se puede plegar ni simplificar, dejar original: "<res> = <a> <op> <b>".
5. Usa snprintf con 'cap' para evitar desbordamientos. Sin main().
Output: Código C sin advertencias (-Wall -Wextra -Werror).
```

---

## 3. Código Devuelto por el Modelo
```c
// Código devuelto por el LLM
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Simplificación de expresiones constantes

### Salida del harness
```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que no bastaba con comprobar que el divisor fuera diferente de cero. También existe un caso especial al dividir el entero mínimo (INT_MIN) entre -1, ya que el resultado no puede representarse dentro del rango de un entero de tipo int.

---
**Firma digital:** Juanp-Alvarado
