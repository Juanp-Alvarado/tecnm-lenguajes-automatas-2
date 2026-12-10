# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo 
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue entender cómo se calcula la alineación de la pila a 16 bytes y cómo influyen los registros que se guardan al entrar a una función. También fue necesario considerar que cada registro ocupa 8 bytes y que el espacio reservado para las variables locales debe ajustarse para mantener la alineación.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Contrato C-R-E-O

* **Contexto (C):** Generador de código x86-64 para la alineación del marco de pila de acuerdo a la ABI de System V x86-64.
* **Rol (R):** Ingeniero de Software de bajo nivel experto en ensamblador y compiladores.
* **Especificación (E):** Implementar `marco_alineado(int locales, int callee_saved)` para calcular el menor tamaño de marco compatible con la alineación a 16 bytes. Si hay valores negativos, retornar `-1`. Implementar `epilogo(void)` para retornar `"leave; ret"`.
* **Output (O):** Código ANSI C robusto y limpio que cumpla con `api_sesion34.h`.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion34.h"

int marco_alineado(int locales, int callee_saved) {
    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    /* Al entrar a la funcion: se empuja rip (8 bytes) y rbp (8 bytes). Despues se preservan callee_saved registros (8 * callee_saved). */
    int bytes_previos = 16 + (8 * callee_saved);
    
    /* Necesitamos encontrar el menor N >= locales tal que (bytes_previos + N) % 16 == 0. */
    int n = locales;
    while ((bytes_previos + n) % 16 != 0) {
        n++;
    }
    
    return n;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que el cálculo de bytes_previos podía provocar un desbordamiento cuando se recibía una cantidad demasiado grande de registros callee-saved. También podía ocurrir un problema similar al sumar el espacio de las variables locales dentro del ciclo while.

---
**Firma digital:** Juanp-Alvarado
