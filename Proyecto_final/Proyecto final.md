# Sistemas Conversacionales tipo ELIZA y Bases de Conocimiento en Prolog

1. **ELIZA — Sistema Experto Médico y Árbol Familiar (`eliza_medico_familia_v4.pl`)**: Combina un motor conversacional basado en patrones (`template/3`, `match/2` y `replace0/5`) con un módulo de orientación médica sobre **Esclerosis Múltiple** y **Gonorrea**, y un módulo de genealogía centrado en el árbol familiar de **Rodrigo** (incluyendo relaciones de filiación, hermandad, parentesco político y primos).
2. **ELIZA — Akinator de Star Wars (`eliza_akinator_star_wars_v2.pl`)**: Adapta una estructura jerárquica de personajes de *Star Wars* a hechos en Prolog e integra un juego interactivo de deducción tipo Akinator dentro del ciclo conversacional de ELIZA, aplicando filtrado estricto y corte inmediato (`!`) al confirmar atributos.

---

## 2. Arquitectura General del Motor Conversacional ELIZA

Ambos programas comparten un núcleo de interacción conversacional basado en lectura de entradas con `readln/1`, emparejamiento de listas de átomos y sustitución o ejecución de banderas (`flags`):

```text
Entrada del usuario (readln/1)
          │
          ▼
   template/3 + match/2      ---> Identifica la intención y captura argumentos con s(_)
          │
          ▼
      replace0/5             ---> Detecta banderas (flags) o sustituye variables
          │
          ▼
  Base de Conocimiento       ---> Consulta hechos/reglas médicas, familiares o de personajes
   (findall/3 y reglas)
          │
          ▼
  escribir_respuesta/1       ---> Imprime la respuesta formateada en consola
```

### 2.1 Ciclo principal y salida (`eliza/0`, `eliza/1` y `escribir_respuesta/1`)
* **`eliza/0`**: Imprime el banner de bienvenida, las instrucciones de formato (minúsculas y sin punto al final) y los comandos disponibles, lee la primera entrada con `readln(Input)` e inicia la recursión con `eliza(Input)`.
* **`eliza/1` (condición de salida)**: Detecta variantes de despedida (`['Adios']`, `['Adios', '.']`, `[adios]`, `[adios, '.']`), muestra el mensaje de cierre y corta la búsqueda de alternativas con `!`.
* **`eliza/1` (bucle conversacional)**:
  1. Selecciona una regla `template(Stim, Resp, IndStim)`.
  2. Verifica la coincidencia entre el patrón `Stim` y la entrada `Input` mediante `match/2`.
  3. Construye la respuesta o dispara el predicado asociado mediante `replace0/5`.
  4. Imprime la respuesta con `escribir_respuesta/1`, lee la siguiente entrada y continúa recursivamente.
* **`escribir_respuesta/1`**: Recorre la lista resultante; al encontrar el token `'\n'` emite un salto de línea (`nl`), y para cualquier otro elemento escribe el átomo o cadena seguido de un espacio.

### 2.2 Emparejamiento y reemplazo (`match/2` y `replace0/5`)
* **`match/2`**: Compara elemento a elemento el patrón (`Stim`) y la entrada (`Input`). Si el elemento del patrón es un átomo (`atom(S)`), exige igualdad exacta (`S == I`); si es un comodín no atómico (como `s(_)`), acepta cualquier palabra en esa posición.
* **`replace0/5`**:
  * **Banderas sin argumentos variables**: Ejecutan directamente predicados como `iniciar_diagnostico/1`, `consultar_sintomas/2`, `jugar_akinator/1`, `listar_personajes/1`, `listar_epocas/1` o `listar_facciones/1`.
  * **Banderas con índices (`nth0/3`)**: Extraen una o más palabras de `Input` según las posiciones indicadas en `IndStim` (por ejemplo, el nombre de un familiar, una enfermedad, un síntoma, dos síntomas o un personaje) y llaman a la regla correspondiente.
  * **Reemplazo posicional (`select/4`)**: Sustituye marcadores numéricos (`0`, `1`, ...) en la plantilla de respuesta por los tokens extraídos de la entrada del usuario (por ejemplo, el nombre en `"hola mi nombre es X"`).

---

## 3. Código 1: Sistema Experto Médico y Árbol Familiar (`eliza_medico_familia_v4.pl`)

### 3.1 Patrones y comandos (`template/3`)
* **Conversación y ayuda**: Atiende saludos (`hola`, `buenos dias`, `hola mi nombre es ...`), estados o agradecimientos (`como estas`, `gracias`, `estoy preocupado`, `no entiendo`) y el comando `ayuda`, que despliega la guía de comandos médicos y familiares.
* **Comandos médicos**: Cubre el listado de enfermedades (`enfermedades`, `que enfermedades conoces`), diagnóstico general (`diagnosticar`, `diagnostico`, `me siento mal`) y específico (`diagnosticar esclerosis multiple`, `diagnosticar [enfermedad]`), consultas por categoría (`sintomas`, `medicamentos`, `doctores`, `frecuencia`, `variaciones`, `prevencion`) y búsqueda inversa por 1 síntoma (`tengo [sintoma]`, incluyendo frases de varias palabras como `vision borrosa` o `dolor al orinar`) o 2 síntomas (`tengo [s1] y [s2]`).
* **Comandos del árbol familiar**: Reconoce consultas sobre `padres`, `hijos`, `abuelos`, `hermanos`, `tios`, `primos` y `familia` de una persona, además de preguntas sobre a quién pertenece el árbol (`de quien es el arbol` / `arbol de quien es`), respondiendo que corresponde a **Rodrigo**.
* **Regla por defecto**: `template(_, ...)` al final captura entradas no reconocidas e invita a usar `"ayuda"`.

### 3.2 Base de conocimiento médica
* **Normalización y formato**: `normalizar_enfermedad/2` unifica alias (`esclerosis`, `esclerosis_multiple`, `em`, `gonorrea`, `blenorragia`) y `nombre_bonito/2` provee el nombre legible (`'Esclerosis Multiple'` y `'Gonorrea'`).
* **Hechos clínicos**:

| Predicado | Función en el sistema |
| :--- | :--- |
| `sintoma_de/2` | Registra los síntomas característicos de cada padecimiento. |
| `medicamento_de/2` | Lista los fármacos principales y advertencias contra la automedicación. |
| `doctor_de/2` | Indica los especialistas médicos que intervienen en el diagnóstico y tratamiento. |
| `frecuencia_de/2` | Describe las zonas geográficas, rangos de edad y grupos con mayor incidencia. |
| `variacion_de/2` | Detalla diferencias clínicas, epidemiológicas y de tratamiento según la región. |
| `prevencion_de/2` | Contiene medidas de prevención y reducción de riesgos o recaídas. |

### 3.3 Base de conocimiento y reglas del árbol familiar de Rodrigo
* **Núcleo, géneros y alias**: Define `arbol_de(rodrigo)`, los hechos `hombre/1` y `mujer/1`, y `alias_persona/2` para normalizar variantes como `gudalupe`, `glady` o `fernando_hijo` hacia `fernando_jr`.
* **Relaciones `padre(Progenitor, Hijo)` y ajustes genealógicos**:
  * **Rama materna**: **Sofía** y **José** son progenitores de **Guadalupe**, **Gladys** y **Clara**. Por ajuste explícito, **Carlos** y **Fernando** no figuran como hijos de Sofía y José ni como hermanos de Gladys y Clara.
  * **Rama paterna**: **María** y **Jorge** son progenitores de **Alberto**, **Ireri** y **Erandi**.
  * **Descendencia y primos**: **Guadalupe** y **Alberto** son padres de **Rodrigo**, **Jesica** y **Andrés**; **Gladys** y **Carlos** son padres de **Vinicio** y **Fernando_jr**; **Ireri** es madre de **Steven**; y **Erandi** es madre de **Alejandro**.
* **Matrimonios y reglas de parentesco**:
  * Se registran parejas simétricas con `casado_con/2` (`carlos`–`gladys`, `fernando`–`clara`, `guadalupe`–`alberto`).
  * `hijo_de(Hijo, Papa)` y `abuelo_de(Abuelo, Nieto)` se derivan directamente de `padre/2`.
  * `hermano_de(P1, P2)` exige compartir progenitor con `P1 \= P2`.
  * `tio_de(Tio, Sobrino)` incluye dos cláusulas: tío/a consanguíneo/a (hermano/a de un progenitor) y tío/a político/a (cónyuge de un hermano/a de un progenitor). Con ello, **Carlos** y **Fernando** son tíos de **Rodrigo**, **Jesica** y **Andrés**, y **Fernando** también es tío de **Vinicio** y **Fernando_jr** (por su matrimonio con **Clara**, hermana de **Gladys**).
  * `primo_de(P1, P2)` relaciona a hijos de progenitores que son hermanos entre sí (`P1 \= P2`).

### 3.4 Consultas, diagnóstico y limpieza de duplicados
* Los predicados `consultar_sintomas/2`, `consultar_medicamentos/2`, `consultar_doctores/2`, `consultar_frecuencia/2`, `consultar_variaciones/2` y `consultar_prevencion/2` recuperan hechos con `findall/3`, aplican `formatear_lineas/2` y componen la respuesta.
* `buscar_un_sintoma/2`, `buscar_dos_sintomas/3` y `contar_coincidencias/3` evalúan coincidencias sintomáticas.
* `iniciar_diagnostico/1` (6 preguntas) y `diagnosticar_especifico/2` (3 preguntas por enfermedad) leen respuestas `si`/`no` con `hacer_pregunta/2`, acumulan puntajes y generan recomendaciones en `dar_veredicto/3`.
* En el módulo familiar, `quitar_repetidos/2` elimina duplicados antes de mostrar resultados en `consultar_padres/2`, `consultar_hijos/2`, `consultar_abuelos/2`, `consultar_hermanos/2`, `consultar_tios/2`, `consultar_primos/2` y `consultar_familia/2`.

---

## 4. Código 2: ELIZA Akinator de Star Wars (`eliza_akinator_star_wars_v2.pl`)

Este código integra la interfaz conversacional de ELIZA con un motor de deducción por eliminación sobre un catálogo de 24 personajes de *Star Wars*.

### 4.1 Comandos conversacionales y consultas de catálogo
* Además de saludos, `ayuda` y `adios`, reconoce comandos para iniciar el juego (`jugar`, `jugar akinator`, `iniciar`, `empezar`, `adivina`, `quiero jugar`, `otra vez`) mediante `[flagJugar]`.
* Permite inspeccionar la base de conocimiento con `personajes` (`listar_personajes/1`), `epocas` (`listar_epocas/1`), `facciones` (`listar_facciones/1`) y `quien es [personaje]` / `info de [personaje]` (`info_personaje/2`).

### 4.2 Base de conocimiento de personajes
Cada personaje se representa como un hecho de seis argumentos:
`personaje(Nombre, Epoca, Faccion, Genero, Especie, Rasgo).`

Abarca tres eras (`antigua_republica_legends`, `guerras_clon` y `guerra_civil_galactica`), siete facciones (`orden_jedi`, `imperio_sith`, `republica_galactica`, `confederacion_separatista`, `alianza_rebelde`, `imperio_galactico` y `cazarrecompensas_inframundo`), géneros (`mujer`, `hombre`), especies (`humano`, `togruta`, `trandoshano`, `droide`, `twi_lek`, `wookiee`) y el rasgo descriptivo asociado en la jerarquía original.

### 4.3 Filtrado estricto y corte inmediato al responder `si`
Para evitar preguntas redundantes o incompatibles con respuestas previas, el motor de `jugar_akinator/1` aplica varias reglas de control:
* **Filtrado explícito por `si` y `no`**: Los predicados `filtrar_epoca/4`, `filtrar_faccion/4`, `filtrar_genero/4`, `filtrar_especie/4` y `filtrar_rasgo/4` conservan **únicamente** los candidatos que cumplen el atributo cuando la respuesta es `si`, y descartan los que lo cumplen cuando la respuesta es `no`. Esto evita que candidatos de otras eras permanezcan activos tras confirmar una época.
* **Corte (`!`) al confirmar una categoría**: En `preguntar_epoca_lista/3`, `preguntar_faccion_lista/3`, `preguntar_especie_lista/3` y `preguntar_rasgo_lista/3`, si el usuario responde `si` a una opción, se corta con `!` y se avanza de inmediato a la siguiente etapa sin consultar el resto de opciones de esa misma categoría.
* **Omisión automática cuando ya no hay alternativa**: Si entre los candidatos restantes no existe ya otra opción distinta dentro de la lista (o si queda `1` o `0` candidatos), el sistema omite preguntas innecesarias y pasa a la siguiente etapa.
* **Etapas y resolución final (`resolver_final/2`)**: Filtra secuencialmente por **época**, **facción**, **género**, **especie** y **rasgo**. Al llegar a un único candidato, muestra su ficha completa y pregunta si acertó antes de devolver el control al bucle principal de ELIZA.

---

## 5. Cuadro Comparativo de Ambos Sistemas

| Aspecto | `eliza_medico_familia_v4.pl` | `eliza_akinator_star_wars_v2.pl` |
| :--- | :--- | :--- |
| **Dominio** | Orientación médica (Esclerosis Múltiple y Gonorrea) y árbol genealógico de Rodrigo | Juego interactivo de adivinanza tipo Akinator sobre personajes de *Star Wars* |
| **Representación del conocimiento** | Hechos clínicos (`sintoma_de/2`, `medicamento_de/2`, etc.) y relaciones familiares (`padre/2`, `casado_con/2`) + reglas deductivas | Hechos tabulares `personaje/6` filtrados dinámicamente sobre listas de candidatos |
| **Flujo de interacción** | Consultas directas por comandos y cuestionarios diagnósticos de `si`/`no` | Diálogo por comandos de ELIZA + embudo de preguntas de `si`/`no` con corte al confirmar `si` |
| **Mecanismos clave en Prolog** | `findall/3`, `nth0/3`, `select/4`, `quitar_repetidos/2`, recursión y reglas de parentesco consanguíneo y político | `findall/3`, `readln/1`, `atomic_list_concat/3`, filtrado estricto (`si`/`no`) y corte (`!`) por categoría |