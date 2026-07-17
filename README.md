# 🚁 Drones de Emergencia: Planificación Jerárquica con JSHOP2

<div align="center">
  <img src="images/planificacion.png" width="500">
</div>

## 📖 Descripción del Proyecto
Este proyecto forma parte de la **Parte 2 de la Práctica 2 (PECL2)** de la asignatura **Planificación Automática**. Consiste en el desarrollo y modelado de un dominio de logística de emergencias mediante drones utilizando el planificador jerárquico **JSHOP2**.

El objetivo de esta fase es implementar una versión compleja de un sistema de transporte, sustituyendo los objetos discretos (como personas o cajas físicas individuales) por variables numéricas o *fluents* para representar demandas y capacidades, optimizando el rendimiento mediante heurísticas en la selección de tareas y recursos.

## ⭐ Características Principales
* **Representación Fluente (Numérica):** Transición de representaciones clásicas discretas a un modelo basado en cantidades. Se emplean predicados como `(nboxes-at ?location ?type ?bl)`, `(nboxes-at ?transportador ?type ?bt)` y `(supply-needed ?type ?location ?bn)` para contabilizar la comida y medicinas.
* **Manejo de Capacidades Complejas:** El dominio es capaz de resolver la asignación de recursos cuando la demanda supera la capacidad individual de los transportadores, requiriendo múltiples viajes o el uso coordinado de flotas heterogéneas.
* **Optimización por Prioridad de Demanda:** Implementación de un modelo mejorado (`drone_localizaciones.jshop`) que, mediante el ordenamiento de precondiciones y llamadas a funciones (`call <`), fuerza al dron a atender primero las localizaciones con mayor necesidad de recursos.
* **Optimización por Capacidad de Carga:** Mejora adicional (`drone_transportadores.jshop`) que evalúa la capacidad máxima de los transportadores disponibles frente a la demanda del destino, eligiendo dinámicamente el vehículo más grande para minimizar la cantidad de viajes.

## 🗂️ Estructura del Código y Archivos
* `drone.jshop`: Dominio base con la representación fluente de necesidades y recursos. Capaz de solventar las demandas de suministros con múltiples viajes.
* `drone_mejorado.jshop`: Versión consolidada que integra las lógicas de optimización de rendimiento para forzar al planificador a elegir las mejores rutas y vehículos en su primera búsqueda.
* Archivos de problemas (`problem_1` a `problem_10`): Batería de pruebas diseñada para validar las 10 circunstancias exigidas, incluyendo:
    * Múltiples localizaciones con demandas dispares (ej. 20, 50, 100 cajas).
    * Flotas heterogéneas de transportadores (capacidades de 10, 20, 30, 40, 50, 100 y 150 cajas).
    * Desajustes de capacidad (demandas de 50 o 51 cajas para transportadores de 10).

## 🚀 Ejecución y Validación
El sistema ha sido probado en un entorno Linux utilizando `jshop2-console.sh`. Para cada problema, JSHOP2 deduce el plan correcto generando acciones secuenciales que involucran la toma de cajas (`!take-box`), la estiba en el vehículo (`!let-box-in-transportador`), el movimiento entre ubicaciones (`!mover-con-transportador`) y la descarga.
