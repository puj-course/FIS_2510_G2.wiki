# 🖥️ Uso del Sistema

Esta guía describe cómo los usuarios interactúan con la plataforma FEED-Back una vez está en ejecución.

---

## 🌐 Acceso a la Plataforma

Después de ejecutar `docker-compose up`, accede a:

- **Frontend (interfaz web)**: [http://localhost:3000](http://localhost:3000)
- **Backend API (documentación interactiva)**: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## 🧭 Pasos para usar el sistema

### 1. 📨 Registro de Usuario
El usuario debe registrarse en la plataforma utilizando un **correo electrónico válido**.

- Se valida que el correo sea único.
- La cuenta queda registrada para recibir notificaciones personalizadas.

### 2. 🔐 Inicio de Sesión
Después del registro, el usuario puede iniciar sesión con su correo.

- El sistema valida las credenciales y genera acceso al sistema.

### 3. 📈 Predicción de Precios
Una vez dentro, el usuario puede navegar a la sección de **predicción de precios**.

### 4. 📦 Selección de Producto
El usuario selecciona el producto sobre el cual desea consultar un precio estimado.

- Ej: Arroz, Huevos, Leche...

### 5. 🏪 Selección de Tienda
Luego, elige la tienda para la predicción (por ejemplo: Olímpica, Jumbo, Éxito...).

### 6. 📬 Recepción de Resultados
El sistema:

- Muestra el **precio estimado** en pantalla.
- Envía una **notificación automática por Telegram** al usuario registrado.

---

## 📩 Notificaciones

El bot de Telegram asociado al backend enviará al usuario un mensaje con el producto consultado, la tienda seleccionada y el precio estimado.

> Asegúrate de haber autorizado el bot para recibir notificaciones correctamente.

---

## 📊 API REST

Los endpoints también pueden ser accedidos vía API directamente desde la documentación autogenerada de FastAPI:

👉 [http://localhost:8000/docs](http://localhost:8000/docs)

Esto permite:

- Realizar predicciones desde herramientas externas
- Probar funcionalidades sin la interfaz web

---

