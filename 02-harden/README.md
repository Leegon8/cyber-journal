# Proyecto Harden

## Introducción

Este proyecto documenta el proceso de reinstalación y endurecimiento
(*hardening*) de un servidor doméstico basado en Raspberry Pi 4. El equipo había
permanecido expuesto a Internet durante un periodo prolongado, por lo que su
integridad no podía darse por garantizada.

Partiendo de esa premisa, se descarta cualquier intento de depurar el sistema
existente: un dispositivo que ha estado expuesto el tiempo suficiente debe
tratarse como potencialmente comprometido, y la única vía defendible es
reconstruirlo desde cero. El proyecto arranca, por tanto, con una reinstalación
completa del sistema operativo a partir de una imagen limpia, y continúa con la
aplicación progresiva y documentada de medidas de seguridad.

El objetivo es doble. En el plano técnico, reducir la superficie de ataque del
servidor y establecer una base sólida y mantenible. En el plano formativo,
servir como ejercicio práctico dentro de un itinerario de aprendizaje en
ciberseguridad, justificando cada decisión en lugar de limitarse a ejecutarla.

### Objetivos

- Reinstalar el sistema operativo desde una imagen limpia y verificada.
- Aplicar medidas de *hardening* de forma sistemática y documentada.
- Dejar constancia del estado inicial, los cambios aplicados y las tareas pendientes.

## Sistema operativo
El servidor opera sobre Raspberry Pi OS Lite (64-bit), basado en **Debian 13
"Trixie" (versión 13.8)** sobre arquitectura ARM64 (aarch64). Se trata de la
variante headless de la distribución oficial de Raspberry Pi: no incorpora
entorno de escritorio ni servidor gráfico (X11/Wayland), por lo que toda la
administración se realiza mediante línea de comandos a través de SSH.
La elección responde a criterios de hardening:
• Reducción de la superficie de ataque: al prescindir del stack gráfico y
  de los paquetes asociados al escritorio, se minimiza el número de servicios
  en ejecución y de componentes potencialmente vulnerables.
• Menor consumo de recursos: libera CPU, memoria y almacenamiento,
  dejándolos disponibles para los servicios del propio servidor.
• Base Debian estable: hereda el ciclo de actualizaciones de seguridad y la
  gestión de paquetes (APT) de Debian, lo que facilita el mantenimiento y la
  aplicación de parches.

## Acceso remoto (SSH)

El acceso al servidor se realiza exclusivamente por SSH; no hay acceso físico
ni interfaz gráfica. El servicio SSH se habilitó durante la preparación de la
imagen, a través de las opciones avanzadas de Raspberry Pi Imager (antes del
primer arranque), junto con la definición del hostname (`raspibot`) y de un
usuario de sistema propio (se evita así el usuario `pi` por defecto).

La conexión desde el equipo cliente se establece resolviendo el hostname por
mDNS (sufijo `.local`), sin necesidad de conocer la IP:

​```bash
ssh <usuario>@raspibot.local
​```

**Estado actual de la configuración:**

| Parámetro             | Valor actual        |
|-----------------------|---------------------|
| Autenticación         | Contraseña          |
| Puerto                | 22 (por defecto)    |
| Usuario `pi` por defecto | No (usuario propio) |

### Endurecimiento pendiente de SSH
- [ ] Migrar a autenticación por clave pública (par de claves SSH)
- [ ] Deshabilitar la autenticación por contraseña una vez validada la clave
- [ ] Verificar/deshabilitar el login de root
- [ ] (Opcional) Cambiar el puerto por defecto
