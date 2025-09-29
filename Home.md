En el ecosistema de microservicios se utiliza la tolerancia a fallos y la resiliencia, pero no son lo mismo. Existe una diferencia, por lo tanto usarlos como un mismo término es incorrecto.  

---

## Tolerancia a fallos  

Capacidad de un sistema para mantener el funcionamiento correcto aun cuando se presentan fallos en uno o más componentes. Esta capacidad es muy importante en los sistemas de alta disponibilidad, de misión crítica o de vida útil crítica. Se mide por niveles.  

Es importante tener en cuenta que es la capacidad de un sistema para gestionar esos fallos sin degradación ni tiempo de inactividad. Normalmente, la tolerancia a fallos garantiza que el sistema en conjunto sea capaz de mantenerse funcional aun cuando se presentan errores en el software o en el hardware.  

---

## Resiliencia  

Se refiere más a cómo el sistema va a gestionar los fallos y su capacidad para recuperarse a su estado normal. En pocas palabras, indica cuántos fallos puede gestionar el sistema antes de que se caiga.  

Es decir, la resiliencia va más allá, ya que es la capacidad de recuperarse, degradarse de forma controlada, adaptarse y volver al estado normal.  

---

## Retos en microservicios para resiliencia y tolerancia a fallos  

### Naturaleza distribuida  
Las dependencias entre servicios pueden provocar fallas en cascada. Por lo tanto, la naturaleza distribuida del software se refiere a sistemas o aplicaciones donde la funcionalidad se divide y se ejecuta en diferentes nodos o computadoras independientes interconectadas en una red.  

### Latencia, fallos de red, partición de red  
La mayoría de microservicios están diseñados para comunicarse entre sí por medio de API. La latencia es el tiempo que tardan los datos en viajar de un punto a otro, y como usa API, es el tiempo que tarda una solicitud en viajar del cliente al servidor y devolver la respuesta.  

Los fallos de red ocurren cuando las conexiones entre servicios se interrumpen, impidiendo que un servicio obtenga la información del otro. Esto pasa mayormente por caídas de la infraestructura, problemas de configuración, saturación de tráfico o interrupciones por parte del proveedor de red.  

La partición de red es una situación más crítica en la que el sistema distribuido se divide en varios subconjuntos de nodos que no pueden comunicarse entre sí. Aunque los servicios sigan funcionando independientemente, el sistema completo actúa de manera fragmentada.  

### Puntos únicos de fallos  
Cualquier componente de un sistema cuya falla puede hacer que todo el sistema deje de funcionar. Por lo tanto, un gran objetivo es eliminar o evitar los puntos débiles para garantizar la resiliencia y la alta disponibilidad del sistema, ya que no hay un único componente central sino que cada servicio es independiente.  

### Gestión del estado  
Los servicios sin estado son más escalables y tolerantes a fallos porque cada solicitud es independiente y no depende de interacciones pasadas. Mientras que los servicios con estado conservan datos de sesión y contexto entre solicitudes, lo que da una experiencia más personalizada pero añade complejidad.  

### Consistencia  
El teorema CAP (Consistencia, Disponibilidad y Tolerancia a particiones) obliga a los arquitectos a tomar decisiones sobre los compromisos entre la consistencia y la disponibilidad durante fallos de red (particiones).  

### Detección y recuperación automática  
Los sistemas *auto-healing* (autorreparables) son fundamentales para garantizar la resiliencia y disponibilidad. Ante la inevitabilidad de los fallos en sistemas distribuidos, estos mecanismos detectan automáticamente problemas y toman medidas correctivas para restaurar la funcionalidad sin intervención humana.  

### Observabilidad  
Es fundamental para entender el estado interno de un sistema distribuido y permite ir más allá del monitoreo básico: no solo explicar qué sucedió, sino también el porqué y el cómo, mediante métricas, *logging* y *tracing* distribuido.  

---

## Estrategias y patrones para tolerancia a fallos  

- Disyuntor  
- Reintentos  
- Tiempos de espera  
- Respaldo  
- Limitadores de velocidad  

Estos ayudan a mantener la disponibilidad y fiabilidad de los microservicios incluso si se presentan fallos, ya que se anticipan a los fallos y cómo enfrentarlos.  

---

## Alta disponibilidad vs. tolerancia a fallos  

La alta disponibilidad y la tolerancia a fallos son dos conceptos cruciales en la infraestructura de TI que garantizan la operatividad y accesibilidad de los sistemas. Si bien comparten el objetivo de minimizar el tiempo de inactividad, abordan este objetivo de forma diferente.  

### Alta Disponibilidad  
Se refiere a la capacidad de un sistema de seguir sus operaciones con un mínimo riesgo a algún fallo. Su objetivo principal es que el tiempo de inactividad sea mínimo.  

La alta disponibilidad a menudo se mide como un porcentaje del tiempo de actividad, siendo el estándar de oro un tiempo de actividad del 99,999 % (cinco nueves), lo que se traduce en aproximadamente cinco minutos de tiempo de inactividad al año.  

---

## Patrones de resiliencia en microservicios  

Son estrategias o buenas prácticas de diseño que se aplican para que un sistema de microservicios pueda seguir funcionando a pesar de errores o fallos en alguno de sus componentes.  

### ¿Por qué son importantes los patrones de resiliencia?  
Los patrones de resiliencia ayudan a gestionar fallos como problemas de red, fallos de hardware o errores de software, garantizando la estabilidad y eficacia de un sistema. Estos pueden conducir a:  

- Reducción del tiempo de inactividad  
- Aislamiento de fallas  
- Mejor rendimiento  
- Mayor satisfacción del usuario  

---

## Patrones comunes de resiliencia  

### Circuit Breaker Pattern  
Previene fallos en cascada al detectar cuando un servicio no responde o experimenta altas tasas de fallo.  

Ejemplo con analogía:  
El patrón de disyuntor (*Circuit Breaker*) funciona como el interruptor eléctrico de una casa: si hay un problema, corta el paso para proteger todo el sistema. En microservicios, sirve para evitar que un servicio con fallos arrastre a los demás.  

**Funciona con 3 estados:**  
- **Estado cerrado**: permite el paso de todas las solicitudes.  
- **Estado abierto**: se bloquean todas las solicitudes y devuelve una respuesta de respaldo.  
- **Estado semiabierto**: se permite un número limitado de solicitudes.  

![.](> <img alt="Image" width="769" height="514" src="https://private-user-images.githubusercontent.com/150471781/494950873-15d06317-743a-4be6-83ee-b4cdb842b206.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTkxMTI5OTMsIm5iZiI6MTc1OTExMjY5MywicGF0aCI6Ii8xNTA0NzE3ODEvNDk0OTUwODczLTE1ZDA2MzE3LTc0M2EtNGJlNi04M2VlLWI0Y2RiODQyYjIwNi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwOTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDkyOVQwMjI0NTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iNjFhMmY0ODllZjVlZmI5NmYzMWJkMmMzZWY1MTc2ZjBkM2M4MTg4YjYyNDIyYjhjODE3N2EzNDJmZDk4NWI2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.9u9VNXw-Qj5n1R2RRG4Nd1pWgvKYVCtVduE2LM_zmXA">)

Mientras todo va bien está en cerrado. Si ve muchos errores o fallos pasa a abierto. Después de un tiempo, si mejora, reabre a semiabierto y de ahí evalúa: si hay fallos vuelve a abierto; si no, pasa a cerrado.  

---

### Retry Pattern (Patrón de reintento)  
Sirve para gestionar fallos temporales. Muchas veces un error no significa que el servicio o que el sistema esté caído para siempre; puede ser algo momentáneo. En vez de fallar de inmediato, el sistema vuelve a intentarlo.  

**Funciona:**  
1. Detecta el fallo  
2. Espera un tiempo  
3. Reintenta varias veces  

![alt](url)
---

### Bulkhead Pattern - Patrón de mamparo  
Se usa para mejorar la resiliencia del sistema y la tolerancia a fallas. Consiste en dividir los recursos de un sistema en compartimientos separados, de manera que si uno falla o se sobrecarga, los demás sigan funcionando.  

**Analogía del barco 🚢**  
En un barco, los mamparos son paredes internas estancas.  
Si entra agua en un compartimento, solo se inunda esa parte, no todo el barco.  
Eso evita que se hunda completo.  

**En sistemas:**  
- Cada servicio o grupo de servicios usa sus propios recursos aislados.  
- Si un servicio se sobrecarga o falla, solo afecta a su compartimento, no a toda la aplicación.  

![alt](url)

**Aislamiento de recursos:**  
- Cada cliente tiene un canal independiente hacia su propia instancia de servicio.  
- Client 1 → Service instance (aislado).  
- Client 2 → otra instancia.  
- Client 3 → otra instancia.  

**Evitar fallos en cascada:**  
- Si Client 1 y su instancia fallan, ese problema queda contenido ahí.  
- Client 2 y Client 3 siguen funcionando sin problema.  

---

### Timeouts/Time Limits - Tiempos de espera/Límites de tiempo  
Evitan que las aplicaciones se cuelguen indefinidamente. Establecen un tiempo de espera, es decir, la duración máxima que tendrá un servicio para recibir una respuesta antes de considerarlo una falla.  

Esto ayuda a mitigar el impacto de la latencia y la congestión de red.  

![alt](url)

---

## Herramientas  

### En el caso de Java  

**Resilience4j:**  
Soporta patrones como *Circuit Breaker, Retry, Bulkhead, Rate Limiter, Timeouts*.  
Muy usado actualmente en proyectos de microservicios con Spring Boot.  
Ejemplo típico: envolver una llamada HTTP con un circuit breaker y reintentos configurables.  

**Hystrix (Netflix OSS):**  
Fue uno de los pioneros en implementar el circuit breaker y fallbacks.  
Hoy está en desuso, pero sirve como referencia histórica para entender la evolución de la resiliencia en microservicios.  

---

## Métricas e indicadores de resiliencia  

- **Tasa de errores**: mide la frecuencia con la que un microservicio devuelve una respuesta fallida. Mide la estabilidad y confiabilidad de un servicio. Se calcula dividiendo el número de solicitudes fallidas entre el número total de solicitudes en un periodo de tiempo determinado y se expresa en porcentajes.  

- **Latencia / Tiempo de respuesta**: mide el tiempo que tarda un microservicio en responder una solicitud. Evalúa el rendimiento y la experiencia del usuario. Se calculan los promedios y percentiles para entender el rendimiento en los casos más lentos.  

- **Disponibilidad (SLA)**: métrica más importante para garantizar que un servicio esté operativo y accesible cuando los usuarios lo necesiten. Se calcula:  
  \[(Tiempo total – Tiempo de inactividad) / Tiempo total * 100\]  

- **Tiempo medio de recuperación (MTTR)**: el *Mean Time to Recovery* mide el tiempo promedio que se tarda en restaurar un servicio a su estado funcional después de un fallo. Mide la eficiencia de los procesos de recuperación del sistema. Se calcula desde que se detecta el fallo hasta que el servicio vuelve a funcionar.  

- **Impacto y propagación de degradación**: mide el alcance y la gravedad de un fallo, así mismo su propagación a través de la arquitectura. Evalúa la capacidad de aislamiento de un sistema mediante herramientas de trazado distribuido.  

---

## Ejemplos de microservicios  

- **Netflix**:  
Creó Hystrix para usar circuit breakers y fallbacks, evitando fallas en cascada y devolviendo respuestas predeterminadas cuando un servicio falla.  

- **Amazon**:  
Usa *retries* con *backoff*, *rate limiters* y monitoreo avanzado para proteger servicios críticos como pagos e inventario.  

- **Uber**:  
Aplica circuit breakers, fallbacks y Kubernetes con auto-healing para mantener servicios como mapas y tarifas siempre disponibles.  
