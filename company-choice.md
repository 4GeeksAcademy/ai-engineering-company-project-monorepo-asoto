# Elección de empresa — Milestone 0

**Empresa elegida: TrackFlow**

## Por qué TrackFlow

Lo que terminó de convencerme fue el informe del domingo. Cada director pierde entre 3 y 4 horas armando su parte a mano para que el lunes a las 10 Thomas lea datos que ya llegan dos días viejos. Ahí no falta información: falta quien la recoja.

En la operación pasa lo mismo. Con 8 transportistas no hay tasa de entrega a tiempo, incidencias por ruta ni coste por kilo. Dos almacenes mueven cientos de pedidos al día, pero uno usa software comercial y el otro una hoja de cálculo avanzada, así que saber el stock real de un SKU implica llamar a alguien. Las devoluciones rondan entre el 18% y el 25% y nadie tiene claro qué vuelve más ni por qué. Son datos que ya se generan cada día y se están perdiendo.

Me atrae ese tipo de problema: no inventar métricas bonitas, sino capturar bien las que ya existen y ponerlas donde sirvan. Además, al ser un negocio físico, el impacto es real: si el dashboard marca 12 unidades y en el estante hay 9, el fallo no es visual, es un pedido que no sale.

También me interesa el choque entre Zaragoza y Los Ángeles. Tienen volúmenes, transportistas, horarios, costes y monedas distintas. Si un KPI no se define bien por país, comparar no sirve de nada, y esa comparación es justamente lo que pide el CEO.

## Departamentos que me interesan

### Tecnología (Andrés Kim, 7 personas en Zaragoza)

Es el cuello de botella de todo lo demás y el punto más frágil: bases de datos en dos proveedores cloud, un ERP de principios de los 2010, scripts de Python punto a punto sin documentar y cero telemetría centralizada. Si falla un endpoint en Los Ángeles, se enteran por el WhatsApp de alguien de operaciones. Sacar un cambio a producción toma una o dos semanas.

Me interesa porque el pipeline de datos que alimenta todos los dashboards es lo que hace viable el resto. Sin ingesta, normalización y un lugar donde vivan los datos, cualquier dashboard encima es solo otro parche sobre el mosaico. El reto duro aquí es unificar dos almacenes dispares, un ERP antiguo y 8 APIs de transportistas con formatos y estados distintos, además de decidir qué hacer cuando los datos llegan tarde, mal o incompletos.

### Dirección Ejecutiva (Thomas, CEO)

Lo pongo segundo porque es donde se valida si el pipeline sirve en la práctica. Piden un dashboard global en tiempo real de ambas operaciones (volumen de envíos, entregas a tiempo, costes, devoluciones, CSAT), comparativas por país, alertas por umbral y un informe semanal automático los lunes a las 7:00.

Me gusta porque obliga a resolver lo que casi siempre se pasa por alto: las definiciones. Antes de mostrar un número hay que acordar qué cuenta como "entrega a tiempo" si el transportista intentó entregar y no había nadie, o si el coste por envío incluye la devolución.

Al final, Tecnología y Dirección Ejecutiva son dos caras del mismo trabajo: uno construye la tubería y el otro abre el grifo. Me interesa tocar ambos lados para no quedarme con un pipeline impecable que nadie consulta ni con un dashboard bonito alimentado a mano.

## El reto que quiero construir

**El informe ejecutivo semanal automático de los lunes a las 7:00, montado sobre un pipeline unificado para ambos países.**

Lo elijo porque tiene una prueba de fuego clara: si el domingo por la noche ningún director abre un Excel, funcionó. Además, para que salga bien hay que resolver casi todo lo demás antes: ingesta de ambos almacenes, métricas de los 8 transportistas, histórico de devoluciones, CSAT y un modelo de datos donde "envío", "devolución" y "coste" signifiquen lo mismo en Zaragoza y en Los Ángeles. El informe es solo la punta visible.

## Mi idea de Agente de IA

La idea es un agente que asuma el trabajo pesado del domingo por la noche y sirva de consulta durante la semana.

### Qué hace

El domingo consulta el pipeline y arma el informe semanal. En vez de limitarse a listar números, compara con semanas anteriores y con el otro país, detecta anomalías y resume en lenguaje natural qué cambió y dónde, dejando todo listo antes del lunes a las 7:00 con el dashboard actualizado.

Entre semana queda disponible para responder preguntas directas sobre esos datos —por ejemplo, por qué subió el coste por envío en Zaragoza, cómo van las devoluciones de un cliente por mes o qué transportista rinde peor en el trimestre— sin depender de que alguien arme una consulta ad hoc.

### Qué necesita y qué produce

Para funcionar bien necesita:
- Envíos por país, almacén y cliente (estado, fecha prometida vs. real) y rendimiento por transportista (puntualidad, incidencias, coste por envío y por kilo).
- Devoluciones (volumen, % sobre pedidos, motivo e inspección) e inventario con discrepancias entre almacenes.
- CSAT y volumen de consultas de Experiencia del Cliente.
- Histórico de al menos 2–3 meses para tener contexto comparativo, umbrales acordados con dirección y metadatos de frescura y completitud.

Con eso genera:
1. El informe del lunes: resumen breve, tabla comparativa por país y las 3 o 4 desviaciones principales con su cifra, variación y origen.
2. Datos consistentes para las tarjetas y series del dashboard ejecutivo.
3. Alertas en tiempo real cuando se cruza un umbral (por ejemplo, si la puntualidad de un transportista cae un miércoles, no esperar al lunes).
4. Avisos de calidad de datos cuando algo falla (como si Los Ángeles no reporta desde el viernes y el dato está incompleto).
5. Respuestas entre semana respaldadas siempre por el pipeline, indicando tabla y periodo.

### Lo que no debe hacer

No inventa cifras. Si falta un dato para calcular un KPI, marca el hueco y lo avisa: prefiero un informe con un vacío visible que un número falso.

Tampoco sentencia causas. Puede señalar que el coste por envío en Zaragoza subió un 8% y que en ese mismo lapso cambió el reparto entre transportistas, pero lo deja como hipótesis para que lo evalúe quien conoce la operación.

### Por dónde empezaría

El agente es la parte más agradecida; el verdadero trabajo está en el pipeline y en fijar las reglas de negocio de cada KPI. Empezaría por una sola métrica bien cerrada de punta a punta —probablemente entregas a tiempo por transportista y país— con su ingesta, definición escrita y visualización. Una vez validado ese flujo completo, replicar el patrón para el resto es mucho más seguro que intentar resolver doce métricas a la vez.
