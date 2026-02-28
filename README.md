# Telegram Bot con Spring Boot

## Descripción
Este proyecto implementa un chatbot de Telegram utilizando Spring Boot y la librería telegrambots-spring-boot-starter.

El bot responde automáticamente a los mensajes enviados por el usuario.

## Tecnologías utilizadas
- Java 17
- Spring Boot 2.7.2
- Maven
- Telegram Bots API

## Funcionamiento
El bot utiliza el modelo Long Polling para recibir actualizaciones desde la API de Telegram.

Cuando el usuario envía un mensaje, el método `onUpdateReceived()` procesa el texto y envía una respuesta automática.

## Estructura del proyecto
- `TelegrambootApplication.java` → Clase principal
- `TelegramBoot.java` → Implementación del bot
- `pom.xml` → Configuración de dependencias

## Seguridad
El token del bot fue eliminado del repositorio por motivos de seguridad.

## Ejecución
1. Clonar el repositorio
2. Configurar el token en la clase `TelegramBoot`
3. Ejecutar como Spring Boot Application
4. Buscar el bot en Telegram y enviar un mensaje
