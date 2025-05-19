# 📐 Arquitectura del Sistema

La plataforma FEED-Back está diseñada con una arquitectura modular que separa claramente las responsabilidades entre frontend, backend y procesamiento de datos.

---

## 🧱 Componentes Principales

- **Frontend (React + Vite)**  
  Interfaz gráfica interactiva para mostrar resultados, gráficas, formularios y navegación de usuario.

- **Backend (Node.js + FastAPI)**  
  - FastAPI (Python): Lógica de negocio y servicios de predicción.
  - Node.js: Servidor de notificaciones (ej. integración con Telegram).

- **Modelo de IA**  
  Entrenado mediante regresión multivariable, recibe como entrada características de productos y devuelve un valor estimado de precio.

- **Contenedores (Docker)**  
  Cada componente está empacado en un contenedor independiente: frontend, backend y scraping.

---

## 🔁 Flujo General

```text
Usuario
  ↓
Frontend (React)
  ↓                       ↘
Backend API (Node.js)     → FastAPI (Python)
  ↓                            ↓
Notificaciones            → Modelo IA
