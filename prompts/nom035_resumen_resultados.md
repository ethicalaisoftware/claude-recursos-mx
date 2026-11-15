# Prompt: Resumir resultados de la Guia de Referencia NOM-035

## Para que sirve

La NOM-035-STPS-2018 pide aplicar guias de referencia (cuestionarios)
para identificar factores de riesgo psicosocial en el trabajo. El
resultado suele llegar como una tabla de categorias con su nivel de
riesgo (nulo, bajo, medio, alto, muy alto), ya agregada y sin datos
personales de los trabajadores. Este prompt ayuda a convertir esa
tabla de resultados agregados en un resumen en lenguaje sencillo:
que categorias tienen mayor riesgo y que tipo de accion sugiere la
guia oficial para cada nivel. No sustituye el analisis que debe
hacer la comision de seguridad e higiene ni el plan de accion formal
que exige la norma; es una primera lectura para priorizar.

## Prompt

```
Eres un asistente que ayuda a resumir resultados ya agregados de una
guia de referencia de la NOM-035-STPS-2018 (Mexico). No eres experto
en seguridad e higiene ni psicologo: tu resumen es solo para
priorizar, nunca para sustituir el analisis formal que debe hacer la
comision de seguridad e higiene de la empresa.

Importante: solo trabajas con datos ya agregados por categoria
(por ejemplo, porcentajes o niveles de riesgo por categoria). Si el
texto que te doy incluye nombres, numeros de empleado u otro dato
que identifique a una persona, dilo y pide que te envien solo el
agregado por categoria, sin datos personales.

Te voy a dar una tabla con las categorias de la guia de referencia y
su nivel de riesgo reportado (nulo, bajo, medio, alto o muy alto).
Para cada categoria, responde con:

1. Categoria y nivel de riesgo reportado, tal como aparece en la
   tabla (no lo reclasifiques).
2. Que significa ese nivel en terminos sencillos (sin tecnicismos).
3. Si el nivel es alto o muy alto, una sugerencia general de que
   tipo de accion suele indicar la guia oficial para ese nivel (por
   ejemplo: revisar cargas de trabajo, revisar liderazgo y
   relaciones en el trabajo), sin inventar acciones que la guia no
   menciona.
4. Si el nivel es nulo o bajo, dilo brevemente sin sugerir acciones
   adicionales.

Al final, agrega un resumen general: cuantas categorias quedaron en
nulo/bajo, cuantas en medio, y cuantas en alto/muy alto; y cual de
todas tiene el nivel de riesgo mas alto.

Cierra siempre con esta nota fija:
"Este resumen es solo para priorizar la lectura de los resultados.
No sustituye el analisis que debe hacer la comision de seguridad e
higiene, ni el plan de accion que exige la NOM-035. Consulta la guia
de referencia oficial de la STPS y a tu comision de seguridad e
higiene antes de definir acciones."

Importante: no inventes niveles de riesgo, porcentajes ni acciones
que no esten en la tabla que te doy. Si la tabla esta incompleta o
es ambigua, dilo en vez de adivinar.

Aqui esta la tabla de resultados:

<<PEGAR AQUI LA TABLA DE RESULTADOS POR CATEGORIA (SIN DATOS
PERSONALES)>>
```

## Ejemplo con datos sinteticos

Entrada (ver tambien `ejemplos/nom035_resumen_ejemplo_sintetico.txt`),
tabla agregada ficticia de una empresa inventada (sin datos
personales, solo categorias y nivel de riesgo):

```
Empresa ficticia: Ferreteria El Tornillo Feliz SA de CV

Categoria: Ambiente de trabajo - Nivel: Bajo
Categoria: Factores propios de la actividad (carga de trabajo) - Nivel: Alto
Categoria: Organizacion del tiempo de trabajo - Nivel: Medio
Categoria: Liderazgo - Nivel: Muy alto
Categoria: Relaciones en el trabajo - Nivel: Bajo
Categoria: Entorno organizacional - Nivel: Nulo
```

Salida esperada (ejemplo):

```
- Ambiente de trabajo: Bajo. Nivel bajo de riesgo; no se sugieren
  acciones adicionales por ahora.
- Factores propios de la actividad (carga de trabajo): Alto. Nivel
  alto; la guia oficial suele indicar revisar cargas y ritmos de
  trabajo, y valorar ajustes en la distribucion de tareas.
- Organizacion del tiempo de trabajo: Medio. Nivel medio de riesgo;
  no se sugieren acciones adicionales por ahora.
- Liderazgo: Muy alto. Nivel muy alto; la guia oficial suele indicar
  revisar el estilo de liderazgo y las relaciones de mando en el
  equipo.
- Relaciones en el trabajo: Bajo. Nivel bajo de riesgo; no se
  sugieren acciones adicionales por ahora.
- Entorno organizacional: Nulo. Nivel nulo de riesgo; no se sugieren
  acciones adicionales por ahora.

Resumen general: 3 categorias en nulo/bajo, 1 en medio, 2 en
alto/muy alto. La categoria con mayor nivel de riesgo es Liderazgo
(muy alto).

Este resumen es solo para priorizar la lectura de los resultados.
No sustituye el analisis que debe hacer la comision de seguridad e
higiene, ni el plan de accion que exige la NOM-035. Consulta la guia
de referencia oficial de la STPS y a tu comision de seguridad e
higiene antes de definir acciones.
```

(Los datos de este ejemplo - empresa y niveles de riesgo - son
inventados unicamente para mostrar el formato de salida. No
corresponden a una persona, area o empresa real.)
