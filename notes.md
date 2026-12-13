# Lección 2: dejar que Claude escriba el mensaje de commit

## Mi mensaje rápido

```
fix search
```

## El mensaje de Claude

```
Fix search to match notes that contain the term

`matches()` compared each note's text with `===`, so `search` only
returned a note whose whole text was exactly the term. Searching for
"milk" missed "buy milk" and "milk the almonds", which made the
command almost useless and left two of the three search tests red.

Use `String.prototype.includes` so every note containing the term is
returned. Matching stays case-sensitive, as before.
```

## Comparación

El mensaje de Claude explica mucho mejor el cambio. "fix search" solo dice *qué* zona se tocó, no qué estaba mal ni por qué. El de Claude cuenta la causa (`===` en `matches()`), un ejemplo concreto del fallo ("milk" no encontraba "buy milk"), cómo se arregló (`includes`) y una decisión que alguien podría preguntarse (sigue distinguiendo mayúsculas). Dentro de seis meses, con `git log` se entendería el porqué sin abrir el diff.
