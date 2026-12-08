# Reporte Técnico: Sistemas Conversacionales tipo ELIZA y Bases de Conocimiento en Prolog

## 1. Resumen ejecutivo

Este reporte documenta dos sistemas desarrollados en **Prolog**, bajo el paradigma de programación lógica y con un diálogo guiado por patrones al estilo **ELIZA**:

1. **ELIZA: Sistema experto médico y árbol familiar** (`eliza_medico_familia_v4.pl`). Combina un motor conversacional basado en patrones (`template/3`, `match/2` y `replace0/5`) con un módulo de orientación médica sobre **Esclerosis Múltiple** y **Gonorrea**, y un módulo de genealogía centrado en el árbol familiar de **Rodrigo** (filiación, hermandad, parentesco político y primos).
2. **ELIZA: Akinator de Star Wars** (`eliza_akinator_star_wars_v2.pl`). Convierte una jerarquía de personajes de *Star Wars* en hechos de Prolog e integra un juego de deducción tipo Akinator dentro del ciclo conversacional de ELIZA, con filtrado estricto y corte (`!`) al confirmar atributos.

---

## 2. Arquitectura general del motor conversacional

Ambos programas comparten un mismo núcleo de interacción: lectura de la entrada con `readln/1`, emparejamiento de listas de átomos y, según el caso, sustitución de palabras o ejecución de banderas (*flags*) que disparan predicados.

```text
Entrada del usuario (readln/1)
          │
          ▼
   template/3 + match/2      → Identifica la intención y captura argumentos con s(_)
          │
          ▼
      replace0/5             → Detecta banderas (flags) o sustituye variables
          │
          ▼
  Base de conocimiento       → Consulta hechos y reglas médicas, familiares o de personajes
   (findall/3 y reglas)
          │
          ▼
  escribir_respuesta/1       → Imprime la respuesta formateada en consola
```

### 2.1 Ciclo principal y salida

| Predicado | Descripción |
| :--- | :--- |
| `eliza/0` | Punto de entrada. Imprime el banner de bienvenida, las instrucciones de formato (minúsculas y sin punto final) y los comandos disponibles. Lee la primera entrada con `readln(Input)` e inicia la recursión con `eliza(Input)`. |
| `eliza/1` (salida) | Detecta las variantes de despedida (`['Adios']`, `['Adios', '.']`, `[adios]`, `[adios, '.']`), muestra el mensaje de cierre y detiene la búsqueda de alternativas con `!`. |
| `eliza/1` (bucle) | Selecciona una regla `template(Stim, Resp, IndStim)`, verifica la coincidencia con `match/2`, construye la respuesta o dispara el predicado asociado con `replace0/5`, la imprime con `escribir_respuesta/1`, lee la siguiente entrada y continúa de forma recursiva. |
| `escribir_respuesta/1` | Recorre la lista de respuesta. Si encuentra el token `'\n'` emite un salto de línea (`nl`); para cualquier otro elemento escribe el átomo o cadena seguido de un espacio. |

### 2.2 Emparejamiento y reemplazo

| Predicado | Descripción |
| :--- | :--- |
| `match/2` | Compara elemento a elemento el patrón (`Stim`) con la entrada (`Input`). Si el elemento del patrón es un átomo (`atom(S)`), exige igualdad exacta (`S == I`); si es un comodín no atómico como `s(_)`, acepta cualquier palabra en esa posición. |
| `replace0/5` | Procesa la plantilla de respuesta. Hace tres cosas: **(a)** ejecuta banderas sin argumentos (`iniciar_diagnostico/1`, `consultar_sintomas/2`, `jugar_akinator/1`, `listar_personajes/1`, `listar_epocas/1`, `listar_facciones/1`); **(b)** ejecuta banderas con índices, extrayendo con `nth0/3` las palabras de `Input` indicadas en `IndStim` (nombre de un familiar, enfermedad, síntoma, dos síntomas o personaje) para llamar a la regla correspondiente; **(c)** sustituye marcadores numéricos (`0`, `1`, ...) de la respuesta por los tokens capturados, usando `select/4` (por ejemplo, el nombre en `"hola mi nombre es X"`). |

---

## 3. Código 1: Sistema experto médico y árbol familiar (`eliza_medico_familia_v4.pl`)

### 3.1 Patrones y comandos (`template/3`)

| Categoría | Comandos reconocidos |
| :--- | :--- |
| **Conversación y ayuda** | Saludos (`hola`, `buenos dias`, `hola mi nombre es ...`), estados y cortesías (`como estas`, `gracias`, `estoy preocupado`, `no entiendo`) y `ayuda`, que despliega la guía de comandos médicos y familiares. |
| **Médicos** | Listado de enfermedades (`enfermedades`, `que enfermedades conoces`); diagnóstico general (`diagnosticar`, `diagnostico`, `me siento mal`) o específico (`diagnosticar esclerosis multiple`, `diagnosticar [enfermedad]`); consultas por categoría (`sintomas`, `medicamentos`, `doctores`, `frecuencia`, `variaciones`, `prevencion`); búsqueda inversa por un síntoma (`tengo [sintoma]`, incluso de varias palabras como `vision borrosa` o `dolor al orinar`) o por dos (`tengo [s1] y [s2]`). |
| **Árbol familiar** | Consultas sobre `padres`, `hijos`, `abuelos`, `hermanos`, `tios`, `primos` y `familia` de una persona, y las preguntas `de quien es el arbol` / `arbol de quien es`, que responden que pertenece a **Rodrigo**. |
| **Regla por defecto** | `template(_, ...)` al final del conjunto: captura cualquier entrada no reconocida e invita a escribir `"ayuda"`. |

### 3.2 Base de conocimiento médica

**Normalización y formato**

| Predicado | Descripción |
| :--- | :--- |
| `normalizar_enfermedad/2` | Unifica alias (`esclerosis`, `esclerosis_multiple`, `em`, `gonorrea`, `blenorragia`) hacia un nombre interno único. |
| `nombre_bonito/2` | Devuelve el nombre legible para mostrar al usuario (`'Esclerosis Multiple'`, `'Gonorrea'`). |

**Hechos clínicos**

| Predicado | Función en el sistema |
| :--- | :--- |
| `sintoma_de/2` | Registra los síntomas característicos de cada padecimiento. |
| `medicamento_de/2` | Lista los fármacos principales y las advertencias contra la automedicación. |
| `doctor_de/2` | Indica los especialistas que intervienen en el diagnóstico y el tratamiento. |
| `frecuencia_de/2` | Describe zonas geográficas, rangos de edad y grupos con mayor incidencia. |
| `variacion_de/2` | Detalla diferencias clínicas, epidemiológicas y de tratamiento según la región. |
| `prevencion_de/2` | Contiene medidas de prevención y de reducción de riesgos o recaídas. |

### 3.3 Base de conocimiento y reglas del árbol familiar de Rodrigo

**Núcleo, géneros y alias.** Se define `arbol_de(rodrigo)`, los hechos `hombre/1` y `mujer/1`, y `alias_persona/2`, que normaliza variantes como `gudalupe`, `glady` o `fernando_hijo` hacia `fernando_jr`.

**Relaciones `padre(Progenitor, Hijo)` y ajustes genealógicos**

* **Rama materna:** **Sofía** y **José** son progenitores de **Guadalupe**, **Gladys** y **Clara**. Por ajuste explícito, **Carlos** y **Fernando** no figuran como hijos de Sofía y José ni como hermanos de Gladys y Clara.
* **Rama paterna:** **María** y **Jorge** son progenitores de **Alberto**, **Ireri** y **Erandi**.
* **Descendencia y primos:** **Guadalupe** y **Alberto** son padres de **Rodrigo**, **Jesica** y **Andrés**; **Gladys** y **Carlos** son padres de **Vinicio** y **Fernando_jr**; **Ireri** es madre de **Steven**; **Erandi** es madre de **Alejandro**.

**Matrimonios y reglas de parentesco**

| Predicado | Descripción |
| :--- | :--- |
| `casado_con/2` | Registra parejas de forma simétrica: `carlos`–`gladys`, `fernando`–`clara`, `guadalupe`–`alberto`. |
| `hijo_de(Hijo, Papa)` | Se deriva directamente de `padre/2` invirtiendo los argumentos. |
| `abuelo_de(Abuelo, Nieto)` | Se deriva encadenando dos relaciones `padre/2`. |
| `hermano_de(P1, P2)` | Exige que ambos compartan un progenitor y que `P1 \= P2`. |
| `tio_de(Tio, Sobrino)` | Tiene dos cláusulas: tío/a **consanguíneo/a** (hermano/a de un progenitor) y tío/a **político/a** (cónyuge de un hermano/a de un progenitor). Así, **Carlos** y **Fernando** son tíos de **Rodrigo**, **Jesica** y **Andrés**, y **Fernando** también es tío de **Vinicio** y **Fernando_jr** por su matrimonio con **Clara**, hermana de **Gladys**. |
| `primo_de(P1, P2)` | Relaciona a hijos de progenitores que son hermanos entre sí (`P1 \= P2`). |

### 3.4 Consultas, diagnóstico y limpieza de duplicados

**Consultas médicas**

| Predicado | Descripción |
| :--- | :--- |
| `consultar_sintomas/2`, `consultar_medicamentos/2`, `consultar_doctores/2`, `consultar_frecuencia/2`, `consultar_variaciones/2`, `consultar_prevencion/2` | Recuperan con `findall/3` todos los hechos de su categoría para la enfermedad indicada, les dan formato con `formatear_lineas/2` y componen la respuesta. |
| `buscar_un_sintoma/2` | Búsqueda inversa: dado un síntoma, indica a qué enfermedades se asocia. |
| `buscar_dos_sintomas/3` | Igual que el anterior pero con dos síntomas. |
| `contar_coincidencias/3` | Cuenta cuántos de los síntomas dados coinciden con una enfermedad, para ordenar las posibilidades. |

**Diagnóstico guiado**

| Predicado | Descripción |
| :--- | :--- |
| `iniciar_diagnostico/1` | Cuestionario general de 6 preguntas. |
| `diagnosticar_especifico/2` | Cuestionario de 3 preguntas para una enfermedad concreta. |
| `hacer_pregunta/2` | Imprime una pregunta, lee la respuesta `si`/`no` y la traduce a puntaje. |
| `dar_veredicto/3` | A partir del puntaje acumulado, genera la recomendación final. |

**Consultas familiares**

Los predicados `consultar_padres/2`, `consultar_hijos/2`, `consultar_abuelos/2`, `consultar_hermanos/2`, `consultar_tios/2`, `consultar_primos/2` y `consultar_familia/2` reúnen resultados con `findall/3` y aplican `quitar_repetidos/2`, que elimina duplicados antes de mostrarlos (por ejemplo, cuando una persona es tío por dos vías).

---

## 4. Código 2: ELIZA Akinator de Star Wars (`eliza_akinator_star_wars_v2.pl`)

Este código integra la interfaz conversacional de ELIZA con un motor de deducción por eliminación sobre un catálogo de **24 personajes** de *Star Wars*.

### 4.1 Comandos conversacionales y consultas de catálogo

| Comando | Efecto |
| :--- | :--- |
| `hola`, `ayuda`, `adios` | Saludo, guía de comandos y cierre. |
| `jugar`, `jugar akinator`, `iniciar`, `empezar`, `adivina`, `quiero jugar`, `otra vez` | Inician el juego mediante la bandera `[flagJugar]` (`jugar_akinator/1`). |
| `personajes` | Lista los personajes del catálogo (`listar_personajes/1`). |
| `epocas` | Lista las eras disponibles (`listar_epocas/1`). |
| `facciones` | Lista las facciones (`listar_facciones/1`). |
| `quien es [personaje]` / `info de [personaje]` | Muestra la ficha de un personaje (`info_personaje/2`). |

### 4.2 Base de conocimiento de personajes

Cada personaje es un hecho de seis argumentos:

```prolog
personaje(Nombre, Epoca, Faccion, Genero, Especie, Rasgo).
```

| Atributo | Valores |
| :--- | :--- |
| **Época** | `antigua_republica_legends`, `guerras_clon`, `guerra_civil_galactica` |
| **Facción** | `orden_jedi`, `imperio_sith`, `republica_galactica`, `confederacion_separatista`, `alianza_rebelde`, `imperio_galactico`, `cazarrecompensas_inframundo` |
| **Género** | `mujer`, `hombre` |
| **Especie** | `humano`, `togruta`, `trandoshano`, `droide`, `twi_lek`, `wookiee` |
| **Rasgo** | Descriptor asociado al personaje en la jerarquía original. |

### 4.3 Filtrado estricto y corte inmediato al responder `si`

Para evitar preguntas redundantes o incompatibles con respuestas previas, `jugar_akinator/1` aplica las siguientes reglas de control:

* **Filtrado por `si` y `no`.** Los predicados `filtrar_epoca/4`, `filtrar_faccion/4`, `filtrar_genero/4`, `filtrar_especie/4` y `filtrar_rasgo/4` conservan **únicamente** los candidatos que cumplen el atributo cuando la respuesta es `si`, y descartan los que lo cumplen cuando la respuesta es `no`. Así, tras confirmar una época no permanecen candidatos de otras eras.
* **Corte (`!`) al confirmar una categoría.** En `preguntar_epoca_lista/3`, `preguntar_faccion_lista/3`, `preguntar_especie_lista/3` y `preguntar_rasgo_lista/3`, un `si` corta la búsqueda con `!` y se avanza de inmediato a la siguiente etapa, sin preguntar por el resto de opciones de esa categoría.
* **Omisión automática.** Si entre los candidatos restantes ya no hay otra opción distinta en la lista (o queda 1 o 0 candidatos), se omiten las preguntas innecesarias y se pasa a la siguiente etapa.
* **Resolución final (`resolver_final/2`).** Filtra de forma secuencial por **época → facción → género → especie → rasgo**. Al quedar un único candidato, muestra su ficha completa y pregunta si se acertó antes de devolver el control al bucle principal de ELIZA.

---

## 5. Glosario de predicados estándar de Prolog utilizados

| Predicado | Qué hace | Uso en este proyecto |
| :--- | :--- | :--- |
| `readln/1` | Lee una línea de la entrada y la devuelve como lista de palabras. | Captura lo que escribe el usuario en cada turno. |
| `findall/3` | Reúne en una lista todas las soluciones de una consulta: `findall(Plantilla, Meta, Lista)`. | Obtiene síntomas, familiares o candidatos filtrados. |
| `nth0/3` | Obtiene el elemento de una lista en una posición (base 0). | Extrae de `Input` las palabras que forman el argumento (nombre, síntoma, personaje). |
| `select/4` | Reemplaza un elemento de una lista por otro, devolviendo la nueva lista. | Sustituye los marcadores `0`, `1`, ... en las respuestas. |
| `atomic_list_concat/3` | Une los elementos de una lista con un separador en un solo átomo, o los separa. | Arma nombres de varias palabras (por ejemplo, `vision borrosa`) y textos de salida. |
| `atom/1` | Verifica si un término es un átomo. | En `match/2`, distingue palabras fijas de comodines. |
| `==` y `\=` | Igualdad estricta y desigualdad (no unificación). | Comparar tokens y evitar que una persona sea su propio hermano o primo. |
| `nl/0` | Imprime un salto de línea. | Formato de salida en `escribir_respuesta/1`. |
| `write/1` | Imprime un término. | Escritura de cada token de respuesta. |
| `!` (corte) | Descarta los puntos de elección pendientes: ya no se prueban otras cláusulas ni alternativas. | Terminar la conversación y avanzar de etapa en el Akinator. |

---

## 6. Cuadro comparativo de ambos sistemas

| Aspecto | `eliza_medico_familia_v4.pl` | `eliza_akinator_star_wars_v2.pl` |
| :--- | :--- | :--- |
| **Dominio** | Orientación médica (Esclerosis Múltiple y Gonorrea) y árbol genealógico de Rodrigo | Juego de adivinanza tipo Akinator sobre personajes de *Star Wars* |
| **Representación del conocimiento** | Hechos clínicos (`sintoma_de/2`, `medicamento_de/2`, etc.) y relaciones familiares (`padre/2`, `casado_con/2`) con reglas deductivas | Hechos tabulares `personaje/6` filtrados dinámicamente sobre listas de candidatos |
| **Flujo de interacción** | Consultas directas por comandos y cuestionarios diagnósticos `si`/`no` | Comandos de ELIZA más un embudo de preguntas `si`/`no` con corte al confirmar `si` |
| **Mecanismos clave en Prolog** | `findall/3`, `nth0/3`, `select/4`, `quitar_repetidos/2`, recursión y reglas de parentesco consanguíneo y político | `findall/3`, `readln/1`, `atomic_list_concat/3`, filtrado estricto (`si`/`no`) y corte (`!`) por categoría |

> **Nota:** el sistema médico es de carácter orientativo y no sustituye la valoración de un profesional de la salud.
