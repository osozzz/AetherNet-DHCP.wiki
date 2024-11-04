# Wiki del Proyecto AetherNet DHCP

¡Bienvenido al Proyecto AetherNet DHCP! Esta wiki sirve como una guía integral para entender el diseño, desarrollo y funcionalidad del servidor y cliente DHCP de AetherNet. A continuación, se presentan las diferentes secciones de la documentación del proyecto.

---

## 📜 **Introducción**

AetherNet DHCP es un proyecto que tiene como objetivo implementar un servidor y cliente DHCP (Dynamic Host Configuration Protocol) totalmente funcional. El servidor es capaz de asignar direcciones IP de manera dinámica a los clientes que las solicitan, gestionar los arrendamientos (leases) de IPs, manejar múltiples solicitudes simultáneamente y asignar direcciones IP eficientemente para evitar conflictos.

El cliente interactúa con el servidor para solicitar direcciones IP, gestionar la renovación de los arrendamientos y detectar conflictos de direcciones. Este proyecto está desarrollado en C, utilizando la API de Berkeley Sockets, y está diseñado para ejecutarse en entornos de nube (como AWS) para simular escenarios de despliegue en el mundo real.

---

## 🔧 **Desarrollo**

### **Servidor DHCP**
El servidor se encarga de realizar las siguientes tareas:
- **Gestión de mensajes DHCP (Discover, Offer, Request, Acknowledgment):** El servidor escucha las solicitudes de los clientes y responde con los mensajes adecuados del protocolo DHCP.
- **Multithreading:** El servidor utiliza hilos para manejar múltiples solicitudes de manera concurrente, mejorando el rendimiento y la escalabilidad.
- **Gestión de arrendamientos:** El servidor asigna direcciones IP con una duración específica y se asegura de que las IPs se renueven o liberen correctamente cuando expiran.
- **Detección de conflictos:** Los clientes pueden notificar al servidor sobre conflictos de IP mediante mensajes DHCPDECLINE, permitiendo que el servidor marque esas direcciones IP como no disponibles.

### **Cliente DHCP**
El cliente realiza las siguientes funciones:
- **Solicitud de direcciones IP:** El cliente envía un mensaje DHCPDISCOVER y maneja la respuesta DHCPOFFER del servidor.
- **Renovación de arrendamiento:** El cliente gestiona el arrendamiento de su dirección IP, renovándolo antes de que expire.
- **Detección de conflictos:** El cliente detecta conflictos de IP utilizando ARP ping y envía mensajes DHCPDECLINE si se detectan conflictos.

---

## ✅ **Aspectos Logrados y No logrados**

### **Aspectos Logrados:**
1. **Implementar la funcionalidad básica del servidor DHCP:** Se configuró el servidor para manejar los mensajes DHCPDISCOVER, DHCPOFFER, DHCPREQUEST y DHCPACK.
2. **Implementar la funcionalidad básica del cliente DHCP:** Se desarrolló un cliente capaz de enviar mensajes DHCPDISCOVER y manejar las respuestas DHCPOFFER, DHCPREQUEST y DHCPACK.
3. **Multithreading para solicitudes concurrentes de clientes:** El servidor fue implementado con multithreading para gestionar múltiples solicitudes simultáneamente.
4. **Estrategia de asignación de direcciones IP:** Se desarrolló lógica para evitar asignaciones duplicadas y reutilizar direcciones IP después de la expiración del arrendamiento.
5. **Gestión del tiempo de arrendamiento:** Se implementó la gestión de arrendamientos, incluyendo los temporizadores T1 y T2 para la renovación.
6. **Soporte para DHCPDECLINE y detección de conflictos de IP:** Se agregó el manejo de mensajes DHCPDECLINE cuando los clientes detectan conflictos de IP.
7. **Soporte para mensajes DHCPRELEASE:** Se añadió la capacidad de que los clientes liberen sus direcciones IP cuando ya no las necesiten.
8. **Detección de conflictos de IP en el cliente:** El cliente puede detectar conflictos de IP utilizando ARP ping y enviar mensajes DHCPDECLINE.
9. **Manejo de DHCPNAK:** Se implementó la gestión de mensajes DHCPNAK en el cliente, activando una nueva solicitud de IP.
10. **Pruebas unitarias para servidor y cliente:** Se desarrollaron pruebas unitarias básicas para garantizar la fiabilidad del servidor y del cliente.
11. **Apagado y limpieza del servidor de manera controlada:** Se implementó lógica para apagar el servidor de manera controlada y liberar los recursos como hilos y sockets.

### **Aspectos No logrados:**
- La implementación del servidor DHCP fue funcional, pero podria ser más robusto para soportar un entorno de producción. Presenta limitaciones en términos de escalabilidad y administración de direcciones IP, lo que podría mejorarse para optimizar su rendimiento y adaptarse mejor a redes más complejas.


---

##  🐋 **Docker**

Imagenes de las pruebas en Docker:

![Imagen de WhatsApp 2024-11-03 a las 14 49 01_94d8ec24](https://github.com/user-attachments/assets/e6c7c905-ef4c-4648-9a86-b96c310b6f71)

![Imagen de WhatsApp 2024-11-03 a las 14 49 44_b4ac4b2c](https://github.com/user-attachments/assets/65c0e387-344a-471f-95a9-89ce4660701c)

![Imagen de WhatsApp 2024-11-03 a las 14 53 20_76dc0c61](https://github.com/user-attachments/assets/f20406b3-1954-4918-9f6c-5d18df112c76)

![Imagen de WhatsApp 2024-11-03 a las 14 53 33_a8f4a803](https://github.com/user-attachments/assets/ba3d98ca-dc8a-4be4-9296-ec7039fcf0d0)

![Imagen de WhatsApp 2024-11-03 a las 14 53 45_68503ba7](https://github.com/user-attachments/assets/802ae3c8-0558-4de8-87b5-5a16aa464684)

![Imagen de WhatsApp 2024-11-03 a las 14 53 59_41602c6c](https://github.com/user-attachments/assets/3090aa18-2c4f-4dfe-9416-8808226b5b15)


---
##  ☁️ **AWS Academy**

Imagenes del despliegue de AWS Academy:

![Imagen de WhatsApp 2024-11-03 a las 14 46 39_b379d07b](https://github.com/user-attachments/assets/b3b78900-4b42-4e5b-b806-c76755388a5e)

![Imagen de WhatsApp 2024-11-03 a las 14 45 52_30a394b8](https://github.com/user-attachments/assets/68b7a6c6-0aa5-491c-843e-6a95631ed95d)

![Imagen de WhatsApp 2024-11-03 a las 14 45 44_99a64cd5](https://github.com/user-attachments/assets/d546bf20-3589-4730-86be-f9ecfc2ea874)

![Imagen de WhatsApp 2024-11-03 a las 14 43 53_26f70c49](https://github.com/user-attachments/assets/1fb364ae-0a1e-4543-9314-d01fdc425eef)

![Imagen de WhatsApp 2024-11-03 a las 14 40 43_8d8e0bb5](https://github.com/user-attachments/assets/be0aa98e-6176-44a5-9655-cabf15e9abde)

![Imagen de WhatsApp 2024-11-03 a las 14 40 45_66549fd7](https://github.com/user-attachments/assets/02197e73-1a5a-4ee8-9312-e6bc54cf90a3)

![Imagen de WhatsApp 2024-11-03 a las 14 41 22_239d5748](https://github.com/user-attachments/assets/f5458ed6-78ed-4d10-96cf-ed3083aee630)

![Imagen de WhatsApp 2024-11-03 a las 14 42 04_ea042d18](https://github.com/user-attachments/assets/fcde891e-5f47-47e4-b26a-8236d04e7a09)

![Imagen de WhatsApp 2024-11-03 a las 14 42 28_38241373](https://github.com/user-attachments/assets/d97e1373-d688-4b12-9053-4a5e68204f7f)

![Imagen de WhatsApp 2024-11-03 a las 14 42 48_9a00489b](https://github.com/user-attachments/assets/d531aa20-b34b-4c93-b5b1-c56ec4640673)

---

## 📚 **Conclusiones**

El proyecto AetherNet DHCP demuestra la implementación de un servidor DHCP capaz de gestionar múltiples clientes de manera concurrente, asignando direcciones IP eficientemente y manejando los tiempos de arrendamiento. La funcionalidad de detección de conflictos asegura que no se asignen direcciones duplicadas, mejorando la robustez del sistema. Aunque el proyecto cumple con los requisitos básicos, hay margen para mejoras en términos de optimización y escalabilidad.

---

## 🔗 **Referencias**

- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [IETF RFC 2131 - Dynamic Host Configuration Protocol](https://datatracker.ietf.org/doc/html/rfc2131)
- [GeeksForGeeks: TCP Server-Client Implementation in C](https://www.geeksforgeeks.org/tcp-server-client-implementation-in-c/)
