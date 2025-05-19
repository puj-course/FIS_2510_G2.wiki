# 🧪 Guía de Instalación

Sigue estos pasos para instalar y ejecutar la plataforma FEED-Back localmente usando Docker.

---

## 📋 Requisitos

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- (Opcional) Node.js ≥ 18 y Python ≥ 3.10 si se desea ejecución manual

---

## 📁 Clonar el repositorio

```bash
git clone https://github.com/puj-course/fis_2025_g2.git
cd fis_2025_g2

## 🐳 Ejecutar con Docker Compose 
docker-compose up --build

## 🧪 Ejecutar pruebas manuales

# Python (Backend)
cd src/paginaweb/tests
pytest

# JS (Frontend)
cd src/paginaweb
npm install
npm test


