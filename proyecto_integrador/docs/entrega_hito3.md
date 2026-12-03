# Entrega · Hito 3

**Equipo:**
- Juan Pablo Alvarado Martinez
- Diego Reyes Martinez
- Lesli Tamara Canul Llanes
- Pablo Uriel Desiderio Lopez
- Ricardo Hernandez Naranjo

**Repositorio:** https://github.com/Juanp-Alvarado/tecnm-lenguajes-automatas-2
**Tag:** `v0.3-hito3`
**Fecha:** ⚠️ COMPLETAR

---

## 1. Qué funciona

Hito 3: código de tres direcciones (`--tac`) con plegado de constantes y
eliminación de código muerto.

```bash
cd proyecto_integrador
make clean && make
make test-hito3
python3 tests/propias/run_propias.py
./lenguajito docs/demo_hito3/01_plegado.lj --tac
./lenguajito docs/demo_hito3/02_control.lj --tac
```

- `--tac` (`tac.c`) genera TAC para expresiones, asignaciones, `if`, `if/else`,
  `while` y `print`, con el formato de `docs/gramatica.md` §8: temporales `_t0`,
  `_t1`, … que no se reutilizan y etiquetas `L1`, `L2`, … únicas.
- **Plegado de constantes:** si los dos operandos son constantes, la operación se
  calcula en compilación (`plegar`) y no se emite instrucción. También el unario:
  `-(1 + 1)` queda como `-2`.
- **Código muerto:**
  - nunca queda un temporal asignado que nadie lea (solo se crea `_tN` cuando la
    operación realmente se hace en ejecución);
  - si la condición de un `if` se pliega a una constante, solo se emite la rama
    que corre; `while` con condición constante falsa no emite nada y con
    condición constante verdadera no emite el `ifFalso` inútil.
- `semantica_revisar` ataja la división entre cero **antes** de llegar a
  `tac_generar`: ahora `E04` detecta cualquier divisor que valga 0 en
  compilación (`0`, `-0`, `(0)`, `(2 - 2)`), no solo el literal `0`. Antes,
  `x / (2 - 2)` pasaba la semántica y el TAC emitía `_t0 = x / 0`.
- `--tac` solo corre si la semántica no reportó errores.

## 2. Qué no funciona (y por qué)

- [ ] **Shadowing en el TAC:** la especificación pide que las variables
  conserven su nombre, así que en `int x = 1; { int x = 2; print(x); } print(x);`
  las dos `x` salen igual en el TAC. `--run` imprime bien (`2` y `1`) porque el
  intérprete usa el AST, pero un backend que lea solo el TAC no podría
  distinguirlas. Se decidirá en el Hito 4 (por ejemplo, renombrar solo las
  variables sombreadas).
- [ ] `--asm` es del Hito 4; por eso `make test` (todas) marca 19/20 y
  `make test-hito3` sí queda 15/15.

## 3. Pruebas

Salida de `make test-hito3`:

```text
python3 tests/run.py --hito3

Hito 3: 15/15 pruebas superadas
```

Pruebas propias: `python3 tests/propias/run_propias.py` → **20/20**. El runner
ahora acepta archivos `.tac`: compara el TAC línea por línea y además exige que
no quede ninguna operación entre constantes ni un temporal sin uso.

| Archivo | Qué cubre |
| :--- | :--- |
| `13_div_cero_expresion` | `E04` con divisor `(2 - 2)` |
| `14_div_cero_negativo` | `E04` con divisor `-0` |
| `15_tac_if_else` | `else` vacío, `if` sin `else` e `if/else` anidado: etiquetas y saltos exactos |
| `16_tac_while_anidado` | `while` dentro de `while`, temporales y etiquetas únicos |
| `17_tac_codigo_muerto` | plegado + ramas con condición constante eliminadas |

Los casos 15–17 tienen además `.out` para comprobar que el programa se comporta igual.

## 4. Reparto de trabajo

| Integrante | Archivos / etapas | Commits principales |
| :--- | :--- | :--- |
| Juan Pablo Alvarado Martinez (`Juanp-Alvarado`) | ⚠️ COMPLETAR | |
| Lesli Tamara Canul Llanes (`LeslieTamara14`) | ⚠️ COMPLETAR | |
| Pablo Uriel Desiderio Lopez (`pablouriellopez68-sketch`) | Código intermedio (TAC): casos borde de `tac.c` (código muerto en `if`/`while`), `E04` con divisores constantes en `semantica.c`; pruebas `.tac` en `run_propias.py` y casos 13–17; demo de `--tac` | ⚠️ COMPLETAR con el hash |
| Diego Reyes Martinez (`ReyesDiego963`) | ⚠️ COMPLETAR | |
| Ricardo Hernandez Naranjo (`henari2806-ai`) | ⚠️ COMPLETAR | |

## 5. Bitácora C-R-E-O (IA)

| Contexto | Rol | Especificación | Output | ¿Qué aceptaron, corrigieron o rechazaron? |
| :--- | :--- | :--- | :--- | :--- |
| Cierre del Hito 3: revisar casos borde de `tac.c` y `semantica.c` | Revisor de compiladores en C11 (Claude) | Probar `if`/`while` anidados y con `else` vacío, `E04` antes del TAC y temporales sin uso; preparar dos programas para la demo | Encontró que `x / (2 - 2)` y `x / -0` pasaban la semántica y producían `_t0 = x / 0`, que había `ifFalso 1`/`ifFalso 0` con condiciones constantes, y que el shadowing se pierde en el TAC | ⚠️ COMPLETAR: qué se aceptó (E04 con divisor plegado, eliminación de ramas constantes, pruebas `.tac`) y qué se decidió sobre el shadowing |

## 6. Demo

- [ ] Preparada para 3 minutos: `--tac` de `docs/demo_hito3/01_plegado.lj`
  (antes/después del plegado) y de `docs/demo_hito3/02_control.lj` (`while` +
  `if/else` + `print`). Guion línea por línea en `docs/demo_hito3/README.md`.
- [ ] Cualquier integrante puede explicar cualquier parte.
