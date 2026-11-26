# Reporte: Actividad RAG con AnythingLLM (Caso K-17)

## 1. Resumen

Se configuró un sistema **RAG (Retrieval-Augmented Generation)** en **AnythingLLM v1.19.0**, usando un modelo local (**llama3.2:latest**, servido con Ollama). Se cargó un conjunto de documentos del caso "vitrina K-17" en un espacio de trabajo y se hizo una consulta para que el modelo analizara la evidencia y determinara quién realizó un intercambio en la vitrina.

---

## 2. Imagen 1: Carga de documentos

La primera captura muestra el panel de documentos del espacio de trabajo, con **25 documentos** cargados y marcados como **"Pinned"** (anclados).

### Documentos visibles
![alt text](P1.png)

---

## 3. Imagen 2: Consulta al modelo

La segunda captura muestra la interfaz de chat en el espacio de trabajo **"Actividad 1"**, hilo **"hola"**, con el modelo **llama3.2:latest**.

### Proceso

1. El usuario escribió **"hola"** como mensaje.
2. El modelo mostró **"Thought for 6m 58s"**, es decir, un tiempo de razonamiento muy largo (casi 7 minutos), probablemente por el gran volumen de contexto de los 25 documentos anclados y por ejecutarse en hardware local.
3. Respondió con un análisis del caso K-17 para determinar **quién realizó el intercambio**.

### Evidencia citada por el modelo

![alt text](PR1.png)

### Conclusión del modelo

El modelo indicó que **parece probable que Bruno Vega fuera el responsable**, aunque aclaró que no hay confirmación definitiva y que otros factores (como una posible coartada) deberían considerarse.

---

## 4. Análisis crítico

### Problemas detectados en la respuesta

- **Consulta mal planteada:** el mensaje fue solo "hola", pero el modelo respondió con un análisis del caso. Esto sugiere que los documentos anclados saturaron el contexto y el modelo siguió la instrucción de la actividad en lugar del saludo.
- **Razonamiento inconsistente:** si Bruno Vega estuvo en la sala de control a las 18:20 y 18:30, y el cambio de masa ocurrió a las 18:27, su presencia en la sala de control **podría ser una coartada**, no una prueba en su contra. El modelo lo interpretó al revés.
- **Incoherencia con la credencial B02:** el modelo dice que Bruno la devolvió a las 18:34, pero que fue retirada del lector a las 18:37. Estos datos no cuadran sin revisar el documento original, lo que apunta a una posible mala lectura.
- **Conclusión poco firme:** el modelo señala a una persona sin evidencia concluyente, algo riesgoso en tareas de este tipo.

### Limitaciones del modelo

`llama3.2` es un modelo pequeño. Con muchos documentos y datos temporales cruzados, tiende a mezclar horas, personas y documentos.

---

## 5. Recomendaciones

1. **Reformular la consulta** con una pregunta explícita, por ejemplo: *"¿Quién realizó el intercambio en la vitrina K-17? Responde solo con base en los documentos y cita el documento y la hora de cada dato."*
2. **Reducir los documentos anclados** y dejar anclados solo los esenciales; el resto puede consultarse por búsqueda semántica.
3. **Excluir distractores** (documentos archivados u obsoletos) o indicar en el prompt que se ignoren las versiones antiguas.
4. **Ajustar el prompt del sistema** para exigir citas textuales y que el modelo diga "no hay evidencia" cuando no pueda confirmar algo.
5. **Probar un modelo más grande** (por ejemplo 8B o más) para mejorar el razonamiento temporal.
6. **Verificar manualmente** las horas y los nombres contra los documentos A05, A07, A08 y A12 antes de aceptar la conclusión.

---

## 6. Conclusión

Se montó correctamente un flujo RAG local: carga de 25 documentos del caso K-17, anclaje de los mismos y consulta a un modelo local. La respuesta del modelo fue útil como punto de partida, pero contiene errores de razonamiento y posibles referencias inventadas, por lo que sus conclusiones deben validarse contra las fuentes originales.