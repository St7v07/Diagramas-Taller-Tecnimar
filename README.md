# Diagramas de Procesos y Flujo — Taller Tecnimar

Repositorio de modelado funcional y diagramas de flujo del sistema de información **Taller Tecnimar**, enfocado en la gestión integral de recepción, diagnóstico, reparación de ventiladores y control de repuestos.

---

## 1. Diagrama Cero (Contexto General del Sistema)
Representa la vista global del sistema **Taller Tecnimar**, las entidades externas que interactúan con él (Cliente, Recepcionista, Técnico, Encargado de inventario y Administrador) y los flujos principales de información.

![Diagrama Cero - Taller Tecnimar](diagrama_0.png)

* **Archivo editable:** [`diagrama_0.drawio`](diagrama_0.drawio)

---

## 2. Diagrama de Flujo — Rol Recepcionista (Atención al Cliente)
Detalla el proceso operativo desde que el cliente ingresa al taller con un equipo defectuoso: verificación o registro de datos del cliente, registro de los artículos (ventiladores), creación de la orden de servicio, generación de comprobante de ingreso y notificación de entrega al finalizar la reparación.

![Diagrama de Flujo - Rol Recepcionista](diagrama_recepcionista.png)

* **Archivo editable:** [`diagrama_recepcionista.drawio`](diagrama_recepcionista.drawio)

---

## 3. Diagrama de Flujo — Gestión de Inventario y Repuestos
Describe el flujo controlado por el **Encargado de inventario** para validar la disponibilidad de repuestos solicitados en una orden de reparación, descontar existencias (`stock`), registrar el consumo en la orden y generar alertas de reposición cuando el inventario alcanza el nivel mínimo.

![Diagrama de Flujo - Gestión de Inventario](diagrama_inventario.png)

* **Archivo editable:** [`diagrama_inventario.drawio`](diagrama_inventario.drawio)

---

## Repositorios Relacionados
* **Diseño y Base de Datos Relacional (SQLite / MER):** [Base-De-Datos-Tecnimar](https://github.com/St7v07/Base-De-Datos-Tecnimar)

## Autor
* **Jhon Estiven Ortiz Martínez** — Tecnólogo en Análisis y Desarrollo de Software (SENA)
