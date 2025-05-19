
---
La plataforma implementa un flujo de **Integración Continua y Despliegue Continuo (CI/CD)** usando GitHub Actions. Esto permite:

- Validar automáticamente cada cambio en `src/`
- Ejecutar pruebas del backend y frontend
- Construir imágenes Docker listas para producción

---

## ⚙️ Archivo del pipeline

> `.github/workflows/Pipeline-PaginaWeb.yml`

---

## 🔄 Eventos que lo disparan

- `push` a cualquier rama que modifique archivos dentro de `src/**`
- `pull_request` con cambios sobre `src/**`

---

## 🧪 Etapas del pipeline

### 1. 🔍 Pruebas Backend (Python)
- Usa `setup-python` para instalar Python 3.10
- Instala dependencias desde `requirements.txt`
- Ejecuta `pytest` en `src/paginaweb/tests`

### 2. 🔍 Pruebas Frontend (Node.js)
- Usa `setup-node` con Node 18
- Ejecuta `npm ci` y luego `npm test`

### 3. 🐳 Build de imágenes Docker
- Construye el backend usando `Dockerfile.backend`
- Construye el frontend usando `Dockerfile.frontend`
- Solo si las pruebas pasaron correctamente

---

## 📌 Posibilidades de mejora

- **Despliegue automático** en producción (Vercel, VPS, etc.)
- **Análisis estático** con `eslint`, `flake8` o `black`
- **Cobertura de código** con Codecov o Coveralls
- **Push de imágenes a Docker Hub o GitHub Packages**

---

## ✅ Resultado

Este pipeline garantiza que cualquier cambio pase por validaciones automáticas antes de ser integrado al sistema, manteniendo la calidad del proyecto.
