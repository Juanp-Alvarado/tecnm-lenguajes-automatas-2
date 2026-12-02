# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> La principal dificultad fue identificar en qué momento una instrucción deja de ser alcanzable. Por ejemplo, después de un GOTO o un RETURN, las instrucciones siguientes ya no se ejecutan de manera normal. También fue necesario encontrar una forma de reconocer las etiquetas para saber dónde termina el bloque de código muerto. Otro detalle importante fue controlar el movimiento de las instrucciones dentro del mismo arreglo sin perder información ni acceder a posiciones incorrectas.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Análisis de flujo tras retornos y gotos |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Contrato C-R-E-O 


**Contexto:** Estoy desarrollando un optimizador de código intermedio (Tres Direcciones / TAC) para un compilador en C.

**Rol:** Actúa como un programador experto en sistemas, compiladores y lenguaje C.

**Especificación:**
Implementa la función `eliminar_muerto` con la siguiente firma:
`int eliminar_muerto(char lineas[][64], int n);` 

Reglas de optimización (Dead Code Elimination):
1. El arreglo `lineas` contiene `n` instrucciones. Debes compactarlo in-place (modificando el mismo arreglo) y retornar el nuevo tamaño final.
2. Al encontrar un salto incondicional `GOTO <etiqueta>` o un retorno `RETURN`, estas instrucciones se conservan, pero todo el código que les sigue se considera inalcanzable (código muerto) y debe eliminarse (descartarse).
3. La eliminación de código inalcanzable se detiene únicamente cuando se encuentra una etiqueta (cualquier línea que termina con `:`). Las etiquetas son siempre alcanzables y se conservan.
4. Mantén intacto el orden original de las líneas sobrevivientes.
5. Si `n <= 0`, retorna `0` inmediatamente de forma segura.
6. Evita warnings para compilar con `-Wall -Wextra -Werror`.

**Output:** Devuelve únicamente el código en C correspondiente a la implementación, listo para ser guardado en `ia_sesion29_c.c`, incluyendo `#include "api_sesion29.h"` y las librerías estándar necesarias, sin una función `main`.
```
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion29.h"
#include <string.h>

int eliminar_muerto(char lineas[][64], int n) {
    if (n <= 0 || lineas == NULL) {
        return 0;
    }

    int write_idx = 0;
    int dead_code = 0;

    for (int i = 0; i < n; i++) {
        // Si estamos en zona inalcanzable, solo salimos si encontramos una etiqueta
        if (dead_code) {
            int len = strlen(lineas[i]);
            if (len > 0 && lineas[i][len - 1] == ':') {
                dead_code = 0; // Salimos de la zona de codigo muerto
            }
        }

        // Si no es codigo muerto (o si acabamos de reactivarlo por encontrar una etiqueta)
        if (!dead_code) {
            if (write_idx != i) {
                strcpy(lineas[write_idx], lineas[i]);
            }
            
            // Si la instruccion guardada es un GOTO o RETURN, lo que sigue es inalcanzable
            if (strncmp(lineas[write_idx], "GOTO ", 5) == 0 || strcmp(lineas[write_idx], "RETURN") == 0) {
                dead_code = 1;
            }
            write_idx++;
        }
    }

    return write_idx;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Eliminación de bloques inalcanzables

### Salida del harness
```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión identifiqué que utilizar directamente strlen para revisar las instrucciones podía ser un problema si alguna cadena no tenía un terminador nulo dentro de sus 64 caracteres. También era necesario tener cuidado al mover las instrucciones dentro del mismo arreglo.

---
**Firma digital:** Juanp-Alvarado
