# Jeux de tests

Tests exécutés dans AlgoBox 1.1.1 sur la version finale de `src/analyse_notes.algo`.

| Test | Saisie | Moyenne | Min | Max | Médiane | Écart type | Réussite (%) |
|---|---|---|---|---|---|---|---|
| Nombre impair de notes | 5 notes : 12, 8, 15, 10, 17 | 12.4 | 8 | 17 | 12 | 3.2619013 | 80 |
| Nombre pair de notes | 4 notes : 9, 14, 11, 6 | 10 | 6 | 14 | 10 | 2.9154759 | 50 |
| Saisies invalides | n : 0, 2.5, puis 3 ; notes : 25, 12, -4, 8, 16 | 12 | 8 | 16 | 12 | 3.2659863 | 66.666667 |
| Une seule note | 1 note : 13 | 13 | 13 | 13 | 13 | 0 | 100 |

Dans le troisième test, les valeurs 0, 2.5, 25 et -4 sont refusées et redemandées. Les notes retenues sont 12, 8 et 16.
