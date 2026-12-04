# TutorBot_Web

Sistema de gestión y solicitud de tutorías académicas integrado con **n8n**, **Telegram** y **Google Sheets**, diseñado para incentivar la constancia académica mediante un sistema de puntos por cumplimiento.

---

## Update: Examen 1

Se implementó y verificó el **Sistema de Puntos por Cumplimiento** en `TutorBot_Web`:

- **Lógica de cálculo:** cada tutoría marcada como `Finalizada` asigna **10 puntos** (`tutorias_finalizadas * 10`).
- **Persistencia en Google Sheets:** el flujo consulta y actualiza el balance de `puntos` en la hoja `ESTUDIANTES` identificando al estudiante mediante su `telegram_user`.
- **Interfaz en Telegram:** se incorporó la opción `4. Ver mis Puntos` en el menú principal, manteniendo las materias (`Programación`, `Bases de Datos`, `Matemáticas`, `Lógica`) y respondiendo con el formato:
  `Hola [Nombre], actualmente tienes 🏆 [Puntos] puntos acumulados por tu constancia académica. ¡Sigue asistiendo a tus tutorías!`

### Evidencias

#### 1. Canvas de n8n y nodos del flujo
<img width="1920" height="1020" alt="1" src="https://github.com/user-attachments/assets/40d9c017-ae1c-47de-bf72-e269860ec437" />
<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/1023d7df-cd14-4fbf-a63d-48f3bd24caf5" />


#### 2. Respuesta de puntos en Telegram
<img width="1468" height="1020" alt="3" src="https://github.com/user-attachments/assets/8ba02e3b-f578-44ea-8ede-4d5da61a68ab" />


#### 3. Hoja ESTUDIANTES en Google Sheets actualizada
<img width="1920" height="1020" alt="4" src="https://github.com/user-attachments/assets/4f4579a8-a409-4d36-b8e3-eca756b769ad" />


---

## Arquitectura general

- **Entradas:** `Telegram Trigger` para interacciones directas desde el bot y `Webhook` para solicitudes originadas desde la interfaz web.
- **Fuentes de datos (Google Sheets):** lectura y actualización de hojas como `ESTUDIANTES`, `TUTORIAS`, `DISPONIBILIDAD`, `TUTORES` y sesiones de usuario.
- **Procesamiento central (`Cerebro_Wizard`):** enruta comandos del menú, gestiona cancelaciones o asignaciones de tutorías, calcula los puntos acumulados por tutorías finalizadas y arma las respuestas de Telegram.
- **Salidas:** envío de mensajes por Telegram (`Send a text message`), actualización de hojas en Google Sheets y respuesta HTTP (`Respond to Webhook`).
