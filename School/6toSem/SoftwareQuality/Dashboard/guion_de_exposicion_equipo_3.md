# Guion de Exposición: Proyecto Integrador Final – Calidad de Software
**Equipo 3 | Sección D04 | Ciclo 2026B**  
**Proyectos:** A. Mis Trapitos | B. NutriMaker

---

## Bloque 1: Introducción y Contexto (Kelly)

### Diapositiva 1: Portada
> "Buenos días. Somos el Equipo 3 de la sección 04, ciclo 2026B. Hoy les presentamos nuestro Dashboard Ejecutivo de Calidad de Software, enfocado en el seguimiento de avance y entrega de valor de nuestros dos proyectos: **Trapitos** y **NutriMaker**. El equipo está conformado por Kelly Arellano, Juan Pablo García, Sandra Elizabeth Barajas, Laura Albarrán y Eric Aguilar."

### Diapositiva 2: Contexto Ágil
> "En ambos proyectos trabajamos bajo Scrum, asignando los Story Points por consenso según la dificultad. En **Trapitos**, ejecutamos 7 sprints de dos semanas con Elizabeth como Product Owner, Kelly como Scrum Master y el equipo desarrollando en Python 3.12, Tkinter, SQLite y pytest, con datos actualizados al 26 de noviembre sobre su versión estable 8.0. En **NutriMaker**, trabajamos 5 sprints de dos semanas con Eric como Product Owner y Laura como Scrum Master, utilizando Java, Maven, MySQL, JUnit 5, Mockito, TestFX y JaCoCo, con corte al 25 de noviembre en su versión 1.0. En ambos casos usamos GitHub Actions para integración continua y Grafana para visualizar nuestras métricas diarias."

---

## Bloque 2: Proyecto A – Mis Trapitos (Juan)

### Diapositiva 3: Contexto y Objetivos
> "Pasando al Proyecto A, **Mis Trapitos 8.0** —desarrollado por Kelly, Elizabeth y Juan— es un sistema de punto de venta de escritorio diseñado para una tienda de ropa, construido en Python 3.12, Tkinter y SQLite con soporte en red local. Está dirigido a la propietaria, administradores y empleados para sustituir registros manuales, reducir errores de inventario y agilizar las ventas. Su alcance abarca desde productos, variantes e inventario hasta ventas, devoluciones, promociones y terminales conectadas por LAN. Nuestro objetivo general fue optimizar la administración de la tienda garantizando la integridad de los datos mediante tres objetivos específicos: modularizar la aplicación en capas, fortalecer la seguridad de contraseñas y precisión monetaria con pruebas automatizadas, y validar la operación en LAN consolidando las métricas en Grafana."

### Diapositiva 4: Análisis de Riesgos
> "Identificamos seis riesgos principales en Mis Trapitos. En nivel **Alto** tuvimos cinco: primero, el crecimiento del alcance en un 71 %, pasando de 79 a 135 Story Points, mitigado priorizando el Product Backlog; segundo, el arrastre de 33 SP pendientes del Sprint 5, que resolvimos reorganizando tareas y revisando avances diarios; tercero, problemas de sincronización en red local (#56), mitigados centralizando el inventario con transacciones; cuarto, el almacenamiento de contraseñas sin sal (#87), solucionado implementando PBKDF2; y quinto, errores de precisión monetaria por usar tipo REAL (#88), corregido migrando los importes a centavos enteros. Finalmente, en nivel **Medio**, la dependencia de usuarios externos para medir el CSAT se mitigó programando encuestas y recordatorios directos."

### Diapositiva 5: Diagrama de Gantt
> "En nuestro cronograma de 7 sprints vemos la distribución de responsabilidades: en los Sprints 1 y 2 nos concentramos en el análisis de requisitos, el Product Backlog y la documentación de arquitectura SAD y SDD. El Sprint 3 se dedicó a la modularización del código e imports; el Sprint 4 a la separación de pantallas y componentes reutilizables de la interfaz; el Sprint 5 al diseño y ejecución de pruebas unitarias, integración y corrección de bugs. En el Sprint 6 realizamos las pruebas en LAN y la validación con el cliente, cerrando en el Sprint 7 con la seguridad de contraseñas, importes en centavos, pago de deuda técnica y el dashboard de métricas."

---

## Bloque 3: Proyecto A – Calidad y Pruebas (Elizabeth)

### Diapositiva 6: Diagrama de Casos de Uso
> "Como muestra el diagrama de casos de uso, el sistema central de Mis Trapitos 8.0 interactúa con cuatro actores. El vendedor y la dueña o administradora operan bajo roles definidos para gestionar productos e inventario, registrar ventas, procesar devoluciones, administrar promociones, gestionar clientes y proveedores, y consultar reportes. De forma exclusiva, la dueña administra empleados y permisos, mientras que las terminales conectadas por red local consultan el stock y envían las ventas al servidor central."

### Diapositiva 7: Matriz de Requerimientos
> "Nuestra matriz de trazabilidad cubre desde el requerimiento funcional RF-01 hasta el RF-26, más el requerimiento no funcional RNF-01 enfocado en la actualización de stock en tiempo real por red local. Cada bloque funcional —productos, inventario, ventas, promociones, clientes, proveedores y reportes— está vinculado directamente a sus casos de prueba unitarios, de integración y de sistema, como `UTS_PRO_01`, `ITS_INV_03` o `STS_LAN_02`, dejando documentadas únicamente dos validaciones manuales pendientes."

### Diapositiva 8: Reporte de Pruebas
> "En el reporte de pruebas del release contamos con 97 casos planeados en total. Se ejecutaron 94, representando el **96.9 %** de avance, con **94 pruebas pasadas, 0 fallidas, 0 bloqueadas** y únicamente 3 pendientes sin ejecutar. Si observamos su distribución por funcionalidad, la mayor cobertura se concentra en Ventas con 39 pruebas y Productos con 21, seguidos de Contactos con 13, Reportes con 10, Interfaz con 8, 5 pruebas manuales y 1 de migraciones."

---

## Bloque 4: Proyecto B – NutriMaker (Eric)

### Diapositiva 9: Contexto y Objetivos
> "Ahora pasamos al Proyecto B, **NutriMaker**, desarrollado por Laura Albarrán y un servidor, Eric Nova, actualmente en su Sprint 5. Es una aplicación de escritorio en Java 23 y JavaFX que asiste a los nutriólogos generando automáticamente menús semanales personalizados a partir de los datos del paciente y parámetros calóricos, respaldados en MySQL y exportables a PDF con iText 7. Nuestro objetivo general fue entregar una herramienta rápida y confiable mediante tres objetivos específicos: proteger el acceso con hash BCrypt, automatizar la generación y exportación de dietas, y respaldar el sistema con 40 casos de prueba en cuatro niveles."

### Diapositiva 10: Análisis de Riesgos
> "De los 11 riesgos identificados en NutriMaker, destacamos los seis prioritarios. En nivel **Alto** abordamos cuatro: primero, la posible duplicación de IDs por concurrencia, mitigada cambiando el cálculo manual por `AUTO_INCREMENT`; segundo, la falta de cifrado en tránsito hacia la base de datos, documentando el alcance local y preparación para SSL; tercero, la protección de datos sensibles de pacientes mediante datos ficticios en pruebas y restricción de acceso; y cuarto, la indisponibilidad del servicio MySQL, mitigada con guías de instalación y mensajes claros de error. En nivel **Medio**, resolvimos desfases de zona horaria centralizando la conversión de fechas y estabilizamos las pruebas de interfaz en CI usando pantalla virtual fija y esperas explícitas."

### Diapositiva 11: Diagrama de Gantt
> "En nuestro roadmap de GitHub Projects observamos el flujo real de trabajo: en los primeros sprints ejecutamos la épica de migración de REST API a JDBC con MySQL, junto con la actualización de los documentos SAD y SDD y la función de editar dietas. Posteriormente, en la segunda mitad del proyecto concentramos la implementación de los 40 casos de prueba —unitarias, integración, sistema y aceptación—, cerrando en la recta final con la resolución de los defectos detectados y las tarjetas de deuda técnica."

---

## Bloque 5: Proyecto B – Calidad y Pruebas (Laura)

### Diapositiva 12: Diagrama de Casos de Uso
> "En el diagrama de casos de uso de NutriMaker, el actor principal es el **Nutriólogo**. El sistema le permite registrarse (RF-02) e iniciar sesión (RF-01), así como crear dietas (RF-04), caso de uso que incluye obligatoriamente ingresar los datos del paciente (RF-05). Asimismo, desde la consulta de dietas almacenadas (RF-03), se extienden las opciones para modificar la dieta (RF-06), eliminarla (RF-07) o exportarla a PDF (RF-08)."

### Diapositiva 13: Matriz de Requerimientos
> "Nuestra matriz de trazabilidad abarca los ocho requerimientos funcionales del sistema, del RF-01 al RF-08, todos ya implementados en sus respectivos controladores como `LoginController`, `CreateDietController` o `PDFBuilder`. Cada requerimiento está verificado mediante casos de prueba trazables en los cuatro niveles: unitarias (UTS), integración (ITS), sistema (STS) y aceptación (ATS), asegurando cobertura completa de extremo a extremo."

### Diapositiva 14: Reporte de Pruebas
> "En los resultados de calidad de NutriMaker, ejecutamos los **40 casos de prueba** planeados logrando un **100 % de aprobación**, con 40 pasadas, 0 fallidas y 0 bloqueadas. Como muestra la gráfica de distribución, los casos cubren de manera equilibrada todos los módulos funcionales, destacando login, pacientes y dietas almacenadas con 5 casos cada uno, seguidos de registro, exportación, crear y eliminar dieta con 4 casos, y modificar dieta con 3."

---

## Bloque 6: KPIs Comparativos (Kelly, Laura y Eric)

### Diapositiva 15: Tasa de Defectos / Defect Density (Meta: < 0.25 bugs/SP)
* **Kelly (Trapitos):**
  > "En densidad de defectos, Trapitos cerró con una acumulada de **0.07 bugs por Story Point** y **0.00 en el Sprint 6**. De los 7 bugs hallados en 99 SP medidos —6 de ellos detectados en el Sprint 5 al correr la suite completa—, todos fueron cerrados sin registrar defectos nuevos en el Sprint 6."
* **Laura (NutriMaker):**
  > "NutriMaker también cerró el Sprint 5 en **0.00 bugs/SP**, con un promedio global de **0.09**. Los 7 bugs surgieron en el Sprint 4 con una tasa de 0.23 —dentro de la meta— y fueron corregidos en su totalidad."

### Diapositiva 16: Cobertura de Pruebas (Meta: ≥ 80 %)
* **Kelly (Trapitos):**
  > "En cobertura de código, Trapitos alcanzó el **87.81 %** en verde tras pasar las 223 pruebas en la última corrida del CI, subiendo desde el 76.9 % del Sprint 5 gracias a la tarea de deuda técnica #91."
* **Laura (NutriMaker):**
  > "NutriMaker se mantuvo estable en **74.7 %** en alerta amarilla —con las 40 pruebas aprobadas—, rozando la meta del 80 %."

### Diapositiva 17: CSAT (Meta: ≥ 85 %)
* **Kelly (Trapitos):**
  > "En satisfacción del cliente, Trapitos mostró una mejora constante desde el 75 % en el Sprint 3 hasta alcanzar el **100 %** en los Sprints 5, 6 y 7 con muestras de 3 a 4 usuarios."
* **Laura (NutriMaker):**
  > "NutriMaker obtuvo un **67 %** con una muestra de 6 usuarios, ubicándose en alerta roja/amarilla; esto refleja que, aunque el sistema opera sin fallos, la experiencia de usuario requiere mejoras."

### Diapositiva 18: Velocidad Media (Meta: 90–150 % del promedio)
* **Kelly (Trapitos):**
  > "La velocidad media de Trapitos fue de **22.5 SP por sprint**, con un comportamiento irregular que tuvo un pico de 67 SP en el Sprint 5 por el registro de pruebas y bugs, cerrando el Sprint 6 en **7 SP**, es decir, el 27 % del promedio."
* **Eric (NutriMaker):**
  > "En NutriMaker promediamos **24 SP por sprint** con un crecimiento constante hasta llegar a **44 SP** en el Sprint 5 —232 % sobre el promedio previo—, impulsado por el cierre de pruebas, bugs y deuda técnica."

### Diapositiva 19: Predictibilidad (Meta: ≥ 90 %)
* **Kelly (Trapitos):**
  > "En predictibilidad, Trapitos acumuló **74.07 %**; aunque la mayoría de sprints estuvieron entre 78 % y 100 %, el Sprint 5 bajó a 51 % al cerrarse tarde los bugs detectados por las pruebas."
* **Eric (NutriMaker):**
  > "NutriMaker logró un **83.2 %** global; tras arrancar en 27 % en el Sprint 1, mantuvo el **100 % en verde** del Sprint 2 al 4 y cerró el Sprint 5 en **89 %**, a solo un punto de la meta."

### Diapositiva 20: Lead Time (Meta: < 7 días)
* **Kelly (Trapitos):**
  > "En Lead Time, Trapitos promedió **12.72 días** en amarillo y cerró el Sprint 6 en **19.4 días**; aunque el tiempo activo de trabajo es de apenas 5.2 días, las tarjetas esperaban más de una semana en el backlog antes de iniciarse."
* **Eric (NutriMaker):**
  > "NutriMaker registró **18.76 días** en promedio y **17.8 días** en el Sprint 5, en alerta roja; solo el Sprint 4 estuvo en verde con 3.3 días porque las pruebas y bugs se ejecutaron inmediatamente después de crearse."

---

## Bloque 7: Comparativos Globales y Cierre (Eric, Kelly y Equipo)

### Diapositiva 21: Comparativo de Avance y Recursos (Eric)
> "Comparando el avance contra el plan, ambas curvas siguen la proyección esperada: NutriMaker superó el plan en **+3.3 puntos porcentuales** completando sus 45 tarjetas al 100 %, mientras que Trapitos cerró alineado al plan con **0.0 pp** de desviación y un 96.7 % de avance. En ambos proyectos la mayor entrega de tarjetas se concentró en los Sprints 4 y 5. Respecto al esfuerzo estimado —a razón de 2 horas por Story Point—, Trapitos requirió **270 horas** y NutriMaker **240 horas**. Como conclusión, ambos equipos lograron cumplir su alcance concentrando la mayor carga operativa en las fases finales de validación."

### Diapositiva 22: Comparativo de Velocidad y Deuda Técnica (Eric)
> "Al contrastar la velocidad —con una media de **22.5 SP** en Trapitos y **24 SP** en NutriMaker—, más que la altura de las barras destaca que ambos proyectos comparten exactamente la misma curva: un ritmo moderado al inicio y un pico pronunciado en el Sprint 5 al ejecutar pruebas y corregir defectos. El resultado más sólido es que ambos equipos liquidaron el **100 % de su deuda técnica**: **20 SP** pagados en Trapitos y **22 SP** en NutriMaker, cerrando con **0 SP pendientes**."

### Diapositiva 23: Análisis de Cierre (Kelly)
> "Para cerrar nuestro análisis respondemos las cuatro preguntas clave:
> 1. **¿Cómo aseguramos la calidad?** Mediante integración continua que ejecuta todas las pruebas en cada cambio —223 ejecuciones en Trapitos y 47 en NutriMaker, todas en verde—, trazabilidad directa de cada prueba a un requerimiento y el cierre total de los 14 bugs encontrados.
> 2. **¿Qué tan estable y predecible es el proceso?** NutriMaker mostró mayor estabilidad con 89 % de cumplimiento y velocidad creciente, mientras que Trapitos cerró en 74 % por el arrastre de bugs del Sprint 5; en ambos el Lead Time superó al tiempo real de desarrollo por la espera en el backlog.
> 3. **¿Cómo se mide y mejora la calidad del código?** Con medición diaria automatizada de cobertura y defectos, convirtiendo cada fallo en un issue y pagando los 42 SP de deuda técnica dentro de los sprints, como la tarea #91 que elevó la cobertura de Trapitos a 87.8 %.
> 4. **¿Qué métrica mejoraríamos?** La **predictibilidad**, ya que ambos quedaron debajo del 90 % y depende directamente de nosotros: comprometer solo lo que cabe en el sprint y registrar las tareas justo al iniciarlas reduciría también el Lead Time."

### Diapositiva 24: Conclusiones Individuales (Todos)
* **Kelly:**
  > "Antes veía las pruebas como un trámite final; hoy entendí que ligar cada prueba a un requerimiento y medirla en cada cambio permite detectar y corregir bugs reales sprint a sprint."
* **Juan:**
  > "Sin experiencia previa en pruebas o gestión de proyectos, este proceso me enseñó a controlar riesgos, dar mantenimiento preventivo y entender el impacto real de las pruebas en el desarrollo."
* **Elizabeth:**
  > "Aprendí que la trazabilidad entre requerimientos y pruebas automatizadas es clave para validar que el sistema realmente resuelve las necesidades del cliente sin romper funcionalidades previas."
* **Laura:**
  > "Conocer y aplicar este proceso de aseguramiento de calidad con herramientas reales me da las bases para implementar controles de calidad en cualquier proyecto futuro."
* **Eric:**
  > "Escribir código funcional es solo la mitad del trabajo; la verdadera calidad está en respaldar cada cambio con evidencia, pruebas automatizadas y métricas reales en lugar de intuición."