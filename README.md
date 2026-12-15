# Solo Dios basta

**App de estudio bíblico y del Magisterio para Android y Ubuntu, con búsqueda por significado en la nube.**

Esta página presenta el proyecto. El código es privado y no se publica.

---

## El problema

Quien estudia la fe en serio trabaja con varios libros abiertos a la vez: la Biblia, el Catecismo, los documentos del Concilio, el Denzinger, los comentarios de los Padres. Encontrar qué dijo la Iglesia sobre un pasaje, o en qué documento se trata un tema, lleva tiempo y depende de recordar la palabra exacta.

## La solución

Una app que reúne todo eso, lo conecta y permite buscar por lo que uno quiere decir y no solo por las palabras exactas.

- **Lectura:** la Biblia por libro y capítulo, con sus notas de estudio y concordancia.
- **Comentarios por versículo:** desde cada versículo se abre lo que escribieron los Padres de la Iglesia sobre él.
- **Documentos de la Iglesia:** Catecismo, Código de Derecho Canónico, Doctrina Social, Denzinger, Vaticano II y documentos del episcopado latinoamericano y argentino. Las citas bíblicas dentro de esos documentos se abren con un toque.
- **Hoy:** las lecturas de la misa del día según el calendario litúrgico argentino.
- **Notas:** notas, subrayados y etiquetas por versículo o por párrafo, con copia de seguridad.
- **Búsqueda:** una pregunta en lenguaje natural ("¿es pecado faltar a misa el domingo?") devuelve pasajes de la Biblia, sus notas y el Magisterio. Una referencia exacta (Jn 3,16; CIC 460; can. 1055) se abre directamente, sin pasar por la IA.

Todo funciona **sin conexión**, salvo la búsqueda.

Es una app a medida para un lector, de uso personal, y no está en tiendas. Los textos son copias para consulta personal y no se distribuyen.

## Capturas

![Búsqueda por significado en Ubuntu](capturas/busqueda-escritorio.png)

<p align="center">
  <img src="capturas/lectura-telefono.png" width="30%" alt="Lectura en el teléfono">
  &nbsp;
  <img src="capturas/hoy-claro.png" width="30%" alt="Lecturas del día, tema claro">
  &nbsp;
  <img src="capturas/hoy-oscuro.png" width="30%" alt="Lecturas del día, tema oscuro">
</p>

Las capturas son de la interfaz real de la app. Para no publicar textos con derechos de autor, el contenido es de la Biblia Torres Amat (1825, dominio público), y los resultados de la búsqueda son un ejemplo armado con esa Biblia, no una respuesta del buscador.

## Arquitectura

```mermaid
flowchart LR
  subgraph Dispositivo
    A[App Flutter<br/>Android y Ubuntu] --- L[(SQLite local<br/>textos, notas, subrayados)]
  end
  A -- "pregunta + código de acceso" --> W[Cloudflare Worker<br/>API de búsqueda]
  W -- "por palabras" --> D[(Cloudflare D1<br/>índice FTS5)]
  W -- "por significado" --> Q[(Qdrant Cloud<br/>vectores E5)]
  W -- "resultados fusionados" --> A
```

| Pieza | Tecnología |
|---|---|
| App | Flutter / Dart: una sola base de código para Android y Ubuntu |
| Base local | SQLite con Drift |
| API de búsqueda | Cloudflare Worker (JavaScript) |
| Búsqueda por palabras | SQLite FTS5 en Cloudflare D1 |
| Búsqueda por significado | `multilingual-e5-small` en Qdrant Cloud, que vectoriza también cada pregunta |
| Fusión de resultados | Reciprocal Rank Fusion |
| Preparación del corpus | Python |

El corpus de búsqueda tiene unos **74.000 pasajes**: 35.000 de la Biblia, 28.500 notas y comentarios, 7.500 párrafos del Magisterio y 2.900 del Catecismo.

## Costo de operación: cero

Todo corre en los planes gratuitos de Cloudflare y de Qdrant Cloud. Esos planes tienen límites, y el diseño se ajusta a ellos:

- **Lecturas de base de datos:** la búsqueda por palabras ordena dentro del índice y trae solo los 1.000 mejores resultados. Una primera versión traía todas las coincidencias: una sola pregunta leía unas 100.000 filas y una corrida de pruebas agotó el cupo diario.
- **Escrituras:** reindexar todo el corpus escribe unas 400.000 filas, cuatro veces el cupo diario. Cuando solo cambian textos se aplica un delta de pocos miles de filas, y la herramienta de importación rechaza lo que pase el cupo.
- **Disponibilidad:** el clúster gratuito de Qdrant se suspende si queda inactivo. Una tarea diaria lo mantiene despierto.
- **Abuso:** hay un tope de 30 búsquedas por minuto y un código de acceso privado.

## Calidad medida, no supuesta

La búsqueda se evalúa con 124 preguntas escritas a mano sobre el Catecismo, la Doctrina Social, perícopas bíblicas conocidas y los comentarios. Cada una tiene anotados sus pasajes correctos, y cada cambio se mide con ese conjunto antes de pasar a producción.

El puntaje es MRR@10: vale 1 si el primer resultado es correcto, 0,5 si el correcto aparece segundo, y así sucesivamente.

| Motor | MRR@10 |
|---|---|
| Solo palabras | 0,48 |
| Solo significado | 0,61 |
| **Combinada (en producción)** | **0,63** |

Las cifras subestiman la calidad real: si aparece un pasaje igualmente pertinente que no estaba anotado, cuenta como fallo.

Dos decisiones que salieron de medir:

- **Se descartó un reordenador.** Un modelo de reordenamiento de Workers AI, entrenado sobre todo en inglés y chino, empeoró 42 de 80 consultas.
- **Se priorizan los pasajes que tienen todos los conceptos.** Al buscar "misericordia y cruz", los resultados traían un concepto u otro, pero no los dos. Ahora la búsqueda prioriza los pasajes que los contienen a todos. En 20 pares de conceptos, los 10 primeros resultados que contienen ambos pasaron del 86 % al 96 %. El puntaje general casi no se movió (0,634 a 0,632).

La app tiene además unos 450 tests automatizados (lector, notas, liturgia, referencias y búsqueda), y la API tiene los suyos.

## Lo que muestra este proyecto

- Una app multiplataforma completa, que funciona sin conexión, con su base local y migraciones.
- Búsqueda semántica híbrida en producción, evaluada con datos y no a ojo.
- Infraestructura en la nube diseñada para operar dentro de planes gratuitos.
- Manejo cuidadoso de derechos de autor: el código y el contenido están separados, y ningún texto de terceros se publica.

## Contacto

Si necesitás una app parecida (lectura, consulta y búsqueda sobre una biblioteca de documentos propia), escribime por [LinkedIn](https://www.linkedin.com/in/santino-giampietro/).

---

El código fuente es privado.
