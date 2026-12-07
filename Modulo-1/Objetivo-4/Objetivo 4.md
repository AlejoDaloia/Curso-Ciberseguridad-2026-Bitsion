# Objetivo 4 — Instalación de proxy

## Consigna

Preparar el entorno de trabajo mediante la instalación y configuración del proxy **Burp Suite** en el navegador web. Esto nos permitirá capturar, analizar y modificar peticiones HTTP en los próximos laboratorios.

Utilizar alguno de los laboratorios de Software Seguro para validar la correcta configuración del proxy. Deberás tomar una captura de pantalla que demuestre la intercepción del tráfico y acompañar dicha captura con una explicación sobre: **¿Qué es un proxy y cuál es la diferencia con una VPN?**

- **Formato de entrega:** Enlace al archivo `.md`.
- **Recurso:** Descargar Burp Suite Community Edition.

## Evidencia

- Captura de pantalla que demuestra la intercepción del tráfico: *(incluida en la entrega correspondiente).*

## ¿Qué es un proxy y cuál es la diferencia con una VPN?

Un **proxy** es un intermediario entre tu dispositivo e internet: en lugar de conectarte directo a una web o servicio, tu petición pasa primero por el servidor proxy, que la reenvía y te devuelve la respuesta. Suele operar a nivel de aplicación o protocolo (como HTTP, HTTPS o SOCKS5) y es muy común para filtrar tráfico, cachear contenido o cambiar la IP visible en un navegador o app específica.

Una **VPN** (red privada virtual) también enruta tu tráfico a través de otro servidor, pero trabaja a nivel de red/sistema operativo y cifra toda la conexión desde tu equipo hasta el servidor VPN mediante un túnel seguro.

### Diferencias clave

- **Cifrado:** Un proxy común no cifra el tráfico por sí mismo (HTTPS sigue cifrado de extremo a extremo en la web, pero el proxy no añade un túnel propio). Una VPN cifra todo el tráfico dentro del túnel, lo que protege mejor en redes públicas como un Wi-Fi abierto.
- **Alcance:** Un proxy suele configurarse por aplicación, navegador o tarea concreta. Una VPN suele abarcar todo el tráfico del dispositivo.
- **Rendimiento y uso:** Un proxy suele ser más ligero y rápido para tareas puntuales o alto volumen sin cifrado extra, mientras que una VPN prioriza privacidad y seguridad general, a costa de algo más de sobrecarga y posible latencia.

**En resumen:** el proxy actúa como un mensajero intermediario para ciertos tráficos, y la VPN crea un túnel cifrado para proteger toda tu conexión.
