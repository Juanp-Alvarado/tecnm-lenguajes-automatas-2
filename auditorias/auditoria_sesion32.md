# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Alvarado Martinez Juan Pablo  
**Matrícula:** 24531368
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
>La principal dificultad fue calcular correctamente la posición que le corresponde a cada variable temporal dentro de la pila. Como cada temporal ocupa 8 bytes, fue necesario establecer un desplazamiento negativo que cambia dependiendo del número de la variable. 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
### Contrato C-R-E-O 

- **Contexto**: Backend de un compilador en C para la materia de Lenguajes y Autómatas II que realiza asignación ingenua de registros.
- **Rol**: Experto en desarrollo de compiladores y programación robusta en C (estándar C11).
- **Especificación**: Implementar las siguientes funciones de `api_sesion32.h`:
  1. `int slot_temporal(const char *temporal)`: Recibe un string. Si tiene el formato exacto `tN` (donde `N` es un número entero de uno o más dígitos, sin caracteres adicionales), calcula su desplazamiento en la pila usando la fórmula `-8 * (N + 1)`. Si no cumple el formato, retorna `0`.
  2. `const char *registro_de_trabajo(int indice)`: Mapea índices del `0` al `3` a los registros `%rax`, `%rbx`, `%r10` y `%r11` respectivamente. Para cualquier otro índice, retorna `"ninguno"`.
- **Output**: Código fuente en C compatible con `-Wall -Wextra -Werror` listo para agregarse a `ia_sesion32_c.c`.
```

---

## 3. Código Devuelto por el Modelo
```c
%%writefile ia_sesion32_c.c
/* ia_sesion32_c.c - Fase 2: El Cientifico
 * 
 * Implementacion generada bajo el contrato C-R-E-O.
 */
#include "api_sesion32.h"
#include <stdlib.h>
#include <ctype.h>

int slot_temporal(const char *temporal) {
    if (temporal == NULL || temporal[0] != 't') {
        return 0;
    }
    
    // Debe tener al menos un dígito después de la 't'
    if (temporal[1] == '\0') {
        return 0;
    }
    
    // Validar que el resto de la cadena sean únicamente dígitos
    for (int i = 1; temporal[i] != '\0'; i++) {
        if (!isdigit((unsigned char)temporal[i])) {
            return 0;
        }
    }
    
    // Convertir el número y calcular el desplazamiento
    int n = atoi(&temporal[1]);
    return -8 * (n + 1);
}

const char *registro_de_trabajo(int indice) {
    static const char *registros[] = {"%rax", "%%rbx", "%r10", "%r11"};
    if (indice >= 0 && indice < 4) {
        return registros[indice];
    }
    return "ninguno";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

### Salida del harness
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> Durante la revisión encontré un error de compilación relacionado con el uso de NULL en la función slot_temporal. El compilador indicó que no estaba declarado porque faltaba incluir la biblioteca correspondiente.

---
**Firma digital:** Juanp-Alvarado
