# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue entender cómo se relaciona el código ensamblador con el proceso de creación de un archivo ejecutable. También fue necesario comprender cómo se obtiene el código de salida de un programa y cómo se identifican los símbolos que todavía no han sido resueltos durante el enlace.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Contrato C-R-E-O 
- **C (Contexto):** Análisis de bajo nivel y enlazado en Linux (Sesión 38).
- **R (Rol):** Programador experto en sistemas en C.
- **E (Especificación):** `codigo_salida` con máscara `0xFF` y `simbolos_sin_resolver` contando sufijos `:U` de manera segura.
- **O (Output):** Código robusto en C (`ia_sesion38_c.c`) sin `main`, listo para compilar.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion38.h"
#include <string.h>
#include <stdlib.h>

int codigo_salida(int retorno_main) {
    /* En Linux, el codigo de salida se limita a los 8 bits menos significativos */
    return retorno_main & 0xFF;
}

int simbolos_sin_resolver(const char *tabla) {
    if (tabla == NULL || *tabla == '\0') {
        return 0;
    }

    /* Reservamos memoria manualmente para evitar strdup que no es estandar estricto C11 */
    size_t longitud = strlen(tabla);
    char *duplicado = (char *)malloc(longitud + 1);
    if (duplicado == NULL) {
        return 0;
    }
    strcpy(duplicado, tabla);

    int contador = 0;
    char *token = strtok(duplicado, " \t\n\r");

    while (token != NULL) {
        size_t len = strlen(token);
        /* Verificamos si el token termina con el sufijo ':U' */
        if (len >= 2 && token[len - 2] == ':' && token[len - 1] == 'U') {
            contador++;
        }
        token = strtok(NULL, " \t\n\r");
    }

    free(duplicado);
    return contador;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

### Salida del harness
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion38.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que la función simbolos_sin_resolver utilizaba malloc para duplicar toda la cadena y posteriormente strtok para dividirla en diferentes elementos. Aunque la memoria se liberaba correctamente al terminar, una reserva fallida provocaba que la función regresara 0, lo cual podía confundirse con una tabla que realmente no contiene símbolos sin resolver.

---
**Firma digital:** Juanp-Alvarado
