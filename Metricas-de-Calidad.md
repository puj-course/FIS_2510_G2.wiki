# Cobertura de Pruebas %

### ✅ Cobertura manual del sistema (por lenguaje)

Se analizaron manualmente los módulos con pruebas (`IA.py`, `notify.py`, `server.js`) respecto al total de líneas útiles del sistema:

- Total líneas en Python: **664**
- Total líneas en JavaScript: **496**
- Total sistema: **1,160 líneas**
- Total líneas cubiertas por pruebas: **362 líneas**
- ✅ **Cobertura total estimada: 31.2%**

Aunque los módulos cubiertos presentan coberturas internas superiores al 85%, el sistema en conjunto muestra una cobertura general baja debido a la falta de pruebas en otros componentes. Esta métrica refuerza la necesidad de extender el plan de pruebas a controladores, componentes frontend y servicios auxiliares para fortalecer la robustez general del sistema.


# Complejidad Ciclomatica

## 📊 Complejidad Ciclomática Manual – Python y JavaScript

| 📁 Archivo                              | 🧠 Función / Método                           | 💡 Decisiones Clave                    | 🔢 CC Estimada |
|----------------------------------------|-----------------------------------------------|----------------------------------------|----------------|
| `ai_service.py`                         | `predict`                                      | `if`, `try`, `model.predict()`         | 5              |
|                                         | `PredictRequest`, `PredictResponse`           | Clases planas                          | 1              |
| `IA.py`                                 | `PredictionFacade`                            | Uso de estrategia condicional          | 5              |
|                                         | `get_prediction`, `_find_column`, etc.        | `if`, `raise`, `filter`, lógica de IA  | 4 × 5 funciones|
|                                         | `_train_model`, clases `Strategy`             | Inicialización y uso sencillo          | 2–1            |
| `notify.py`                             | `TelegramStrategy`, `NotificationManager`     | `try/catch`, `if`, decorators          | 3–2            |
|                                         | `send_telegram`, `ValidationDecorator.send`   | `if`, llamada interna                  | 2              |
| **Subtotal Python**                    | ~30 elementos                                  | —                                      | **≈ 2.2**      |
| `server.js`                             | `createRouteHandler`, `applyMiddlewares`      | `if`, `else`, `logger`                 | 3–4            |
|                                         | `start`, `stop`                               | `if`                                   | 2              |
| `authService.js`                        | `leerUsuarios`, `login`, `register`           | `if`, `find`, `some()`                 | 2              |
| `telegramNotifier.js`                   | `send`, `LoggingDecorator`, `ValidationDecorator` | `try/catch`, `if`, `console.log`  | 2–3            |
| `AuthController.js`                     | `iniciarSesion`                               | `if`                                   | 2              |
| `PredictionService.js`                 | `predict`                                     | `try/catch`, `if`                      | 3              |
| `Comparador.jsx`, `Prediccion.jsx`     | `handlePredict`                               | `try/catch`, `setState`, `if`          | 3              |
| `Login.jsx`, `Register.jsx`            | `handleSubmit`                                | `try/catch`, `if`, `navigate()`        | 3              |
| **Subtotal JavaScript**                | ~16 funciones                                 | —                                      | **≈ 2.56**     |

---

### 🧮 Resumen Global

| Lenguaje   | Funciones evaluadas | CC promedio |
|------------|---------------------|-------------|
| Python     | ~30                 | **2.2**     |
| JavaScript | 16                  | **2.56**    |
| **Total**  | **46+**             | **≈ 2.4**   |


### 🧠 Complejidad Ciclomática Global del Proyecto

Se realizó un análisis manual (Python) y automatizado (Radon) para medir la complejidad lógica del sistema. El análisis abarcó 46 funciones/métodos de producción (excluyendo pruebas).

- **Complejidad ciclomática promedio general**: **≈ 2.4**
- **Todas las funciones clasificadas con letra A (baja complejidad)**
- La función más compleja (`predict`) tiene **CC = 5**, dentro del rango aceptable
- El uso de patrones como Strategy, Singleton y Decorator ha mantenido el sistema modular y sencillo de mantener

