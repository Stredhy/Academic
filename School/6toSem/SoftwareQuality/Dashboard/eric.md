# Guion Individual: Eric Oswaldo Aguilar Nova

**Equipo 3 | Sección D04 | Ciclo 2026B**  
**Rol:** Product Owner y Desarrollador – Proyecto B (NutriMaker)

---

## Resumen de Intervenciones
* **Diapositivas 9, 10 y 11:** Presentación del Proyecto B (NutriMaker), Riesgos y Cronograma.
* **Diapositivas 18, 19 y 20:** KPIs de NutriMaker (Velocidad, Predictibilidad y Lead Time).
* **Diapositivas 21 y 22:** Comparativos globales (Trapitos vs. NutriMaker).
* **Diapositiva 24:** Conclusión individual.

---

## Bloque 1: Proyecto B –  NutriMaker

### 📌 Diapositiva 9: Contexto y Objetivos (NutriMaker)
 "Ahora pasamos al Proyecto B, **NutriMaker**, desarrollado por Laura Albarrán y un servidor, Eric Nova, actualmente en su Sprint 5. Es una aplicación de escritorio en Java 23 y JavaFX que asiste a los nutriólogos generando automáticamente menús semanales personalizados a partir de los datos del paciente y parámetros calóricos, respaldados en MySQL y exportables a PDF con iText 7. Nuestro objetivo general fue entregar una herramienta rápida y confiable mediante tres objetivos específicos: proteger el acceso con hash BCrypt, automatizar la generación y exportación de dietas, y respaldar el sistema con 40 casos de prueba en cuatro niveles."

---

### 📌 Diapositiva 10: Análisis de Riesgos (NutriMaker)
 "De los 11 riesgos identificados en NutriMaker, destacamos los seis prioritarios. En nivel **Alto** abordamos cuatro: primero, la posible duplicación de IDs por concurrencia, mitigada cambiando el cálculo manual por `AUTO_INCREMENT`; segundo, la falta de cifrado en tránsito hacia la base de datos, documentando el alcance local y preparación para SSL; tercero, la protección de datos sensibles de pacientes mediante datos ficticios en pruebas y restricción de acceso; y cuarto, la indisponibilidad del servicio MySQL, mitigada con guías de instalación y mensajes claros de error. En nivel **Medio**, resolvimos desfases de zona horaria centralizando la conversión de fechas y estabilizamos las pruebas de interfaz en CI usando pantalla virtual fija y esperas explícitas."

---

### 📌 Diapositiva 11: Diagrama de Gantt (NutriMaker)
 "En nuestro roadmap de GitHub Projects observamos el flujo real de trabajo: en los primeros sprints ejecutamos la épica de migración de REST API a JDBC con MySQL, junto con la actualización de los documentos SAD y SDD y la función de editar dietas. Posteriormente, en la segunda mitad del proyecto concentramos la implementación de los 40 casos de prueba —unitarias, integración, sistema y aceptación—, cerrando en la recta final con la resolución de los defectos detectados y las tarjetas de deuda técnica."

---

## Bloque 2: KPIs de NutriMaker (Columna Derecha)

### 📌 Diapositiva 18: Velocidad Media *(Después de Kelly)*
 "En NutriMaker promediamos **24 SP por sprint** con un crecimiento constante hasta llegar a **44 SP** en el Sprint 5 —232 % sobre el promedio previo—, impulsado por el cierre de pruebas, bugs y deuda técnica."

---

### 📌 Diapositiva 19: Predictibilidad *(Después de Kelly)*
 "NutriMaker logró un **83.2 %** global; tras arrancar en 27 % en el Sprint 1, mantuvo el **100 % en verde** del Sprint 2 al 4 y cerró el Sprint 5 en **89 %**, a solo un punto de la meta."

---

### 📌 Diapositiva 20: Lead Time *(Después de Kelly)*
 "NutriMaker registró **18.76 días** en promedio y **17.8 días** en el Sprint 5, en alerta roja; solo el Sprint 4 estuvo en verde con 3.3 días porque las pruebas y bugs se ejecutaron inmediatamente después de crearse."

---

## Bloque 3: Comparativos Globales (Trapitos vs. NutriMaker)

### 📌 Diapositiva 21: Comparativo de Avance y Recursos
 "Comparando el avance contra el plan, ambas curvas siguen la proyección esperada: NutriMaker superó el plan en **+3.3 puntos porcentuales** completando sus 45 tarjetas al 100 %, mientras que Trapitos cerró alineado al plan con **0.0 pp** de desviación y un 96.7 % de avance. En ambos proyectos la mayor entrega de tarjetas se concentró en los Sprints 4 y 5. Respecto al esfuerzo estimado —a razón de 2 horas por Story Point—, Trapitos requirió **270 horas** y NutriMaker **240 horas**. Como conclusión, ambos equipos lograron cumplir su alcance concentrando la mayor carga operativa en las fases finales de validación."

---

### 📌 Diapositiva 22: Comparativo de Velocidad y Deuda Técnica
 "Al contrastar la velocidad —con una media de **22.5 SP** en Trapitos y **24 SP** en NutriMaker—, más que la altura de las barras destaca que ambos proyectos comparten exactamente la misma curva: un ritmo moderado al inicio y un pico pronunciado en el Sprint 5 al ejecutar pruebas y corregir defectos. El resultado más sólido es que ambos equipos liquidaron el **100 % de su deuda técnica**: **20 SP** pagados en Trapitos y **22 SP** en NutriMaker, cerrando con **0 SP pendientes**."

---

## Bloque 4: Cierre Individual

### 📌 Diapositiva 24: Conclusión Personal *(Turno final)*
 "Escribir código funcional es solo la mitad del trabajo; la verdadera calidad está en respaldar cada cambio con evidencia, pruebas automatizadas y métricas reales en lugar de intuición."