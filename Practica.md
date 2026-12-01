# Control escolar en Prolog

## Evidencia de ejecución

Se ejecutaron las diez consultas con SWI-Prolog. Las siete iniciales cubren las reglas del archivo adjunto. La imagen de la actividad indica la cantidad de consultas y deja sus enunciados sin especificar.

1. `materia_aprobada(ana, programacion).`

   Resultado: `true`.

2. `sin_prerrequisitos(programacion).`

   Resultado: `true`.

3. `cumple_prerrequisito(ana, inteligencia_artificial).`

   Resultado: `false`.

4. `puede_cursar(ana, Materia).`

   Resultado: `Materia = estructuras`.

5. `conflicto(programacion, inteligencia_artificial).`

   Resultado: `true`.

6. `creditos_aprobados(carlos, Total).`

   Resultado: `Total = 16`.

7. `recomendar(laura, Materia).`

   Resultado: `Materia = vision_artificial`.

## Tres consultas propias

8. `findall(Alumno-Materia, recomendar(Alumno, Materia), Pares).`

   Resultado: `Pares = [ana-estructuras, carlos-inteligencia_artificial, laura-vision_artificial]`.

9. `aprobada(Alumno, programacion, Nota), Nota >= 9.`

   Resultado: `Alumno = carlos, Nota = 9; Alumno = laura, Nota = 10`.

10. `alumno(Alumno, _), creditos_aprobados(Alumno, Total), Total >= 16.`

   Resultado: `Alumno = carlos, Total = 16; Alumno = laura, Total = 24`.

## Interpretación

**Verdadero.** La primera consulta devuelve `true` porque Ana obtuvo 8 en programación y la regla exige una calificación de al menos 6.

**Falso.** La tercera devuelve `false` porque inteligencia artificial requiere estructuras y en el historial de Ana solo figura programación aprobada.

**Solución con variable.** En la cuarta consulta, Prolog busca un valor para `Materia`. Obtiene `estructuras` porque Ana ya aprobó programación, su prerrequisito, y todavía puede inscribirse a estructuras.

## Conclusión

Un hecho registra un dato, como la calificación de Ana. Una regla combina datos y condiciones para deducir algo nuevo, como que esa calificación acredita la materia. Una consulta pide a Prolog que compruebe una afirmación o encuentre los valores que la satisfacen.

## Reproducir y capturar

Abre CMD en la carpeta que contiene inscripciones.pl y ejecuta `swipl -q -s inscripciones.pl`. Escribe cada consulta con el punto final en el indicador `?-`. Si Prolog espera después de una solución, presiona punto y coma para buscar la siguiente. Captura con Windows + Mayús + S dejando visibles la consulta y sus resultados. Para salir escribe `halt.`.
