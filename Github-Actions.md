# 🛠️ Pipeline CI/CD (GitHub Actions)

Para automatizar el ciclo de vida del proyecto, se configuró un workflow nativo en **GitHub Actions** (`node.js.yml`) diseñado específicamente para un entorno monorrepositorio, gestionando las carpetas `./client` y `./server` de forma totalmente independiente.

---

## 🎯 Disparadores (Triggers)

El pipeline reacciona automáticamente ante los siguientes eventos de Git:

* **`pull_request`:** Se activa al proponer cambios mediante un PR hacia las ramas `develop` o `main`. Valida el código de forma preventiva antes de permitir la fusión.
* **`push`:** Se activa de forma automática al realizar un *Merge* o subida directa en las ramas críticas `develop` y `main`.

---

## 🏗️ Infraestructura y Servicios Integrados

El pipeline se ejecuta sobre una máquina virtual limpia (`ubuntu-latest`). 

> 💡 **Base de Datos Efímera:** Para que los **314 tests de integración** de la API backend validen las Historias de Usuario (HU) de forma real, se configuró un contenedor de **MongoDB 6.0** en el puerto `27017` dentro de la misma máquina virtual. Este servicio se levanta y se destruye automáticamente en cada ejecución, garantizando un entorno de pruebas aislado y limpio.

---

## 📋 Etapas del Pipeline (Steps)

| # | Etapa / Comando | Descripción |
| :--- | :--- | :--- |
| **1** | **Checkout** <br>`actions/checkout@v4` | Clona el código fuente del repositorio dentro del entorno virtual de Ubuntu. |
| **2** | **Setup Node.js** <br>`actions/setup-node@v4` | Inicializa Node.js en su versión **v20** y optimiza el tiempo de ejecución cacheando las dependencias mediante el archivo `./server/package-lock.json`. |
| **3** | **Bloque Backend** <br>`./server` | Ejecuta una instalación limpia (`npm ci`) y lanza la suite de pruebas (`npm test`), inyectando en memoria las variables críticas del `.env` (`MONGO_URI`, `JWT_SECRET`, etc.) de forma volátil y segura. |
| **4** | **Bloque Frontend** <br>`./client` | Instala los módulos del cliente y ejecuta `npm run build` para asegurar que el empaquetado de Vite/React compile correctamente sin errores de sintaxis antes de integrarse. |
| **5** | **Alerta de Slack** <br>`rtCamp/action-slack-notify@v2` | Configurado bajo la directiva estricta `if: always()`. Envía una notificación inmediata al canal **`#git-ci`** tanto si el pipeline pasa (`success` en verde) como si falla (`failure` en rojo). |

---

## 🔐 Gestión Segura de Credenciales (GitHub Secrets)

Para resguardar la seguridad del proyecto y evitar la mala práctica de subir archivos `.env` o credenciales explícitas al repositorio, se utilizó la plataforma **GitHub Secrets**:

1. Se ingresó a la ruta: `Settings` ➡️ `Secrets and variables` ➡️ `Actions` en la interfaz web del repositorio.
2. Se creó el secreto cifrado **`SLACK_WEBHOOK_URL`** que almacena la URL de la API de comunicación de Slack.
3. Esta variable es invocada de forma protegida en el archivo YAML como:
   ```yaml
   ${{ secrets.SLACK_WEBHOOK_URL }}