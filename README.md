# 🧰 infra-jenkins

Infraestructura local de **CI/CD con Jenkins** en Docker Desktop.

---

## 🚀 Características
- Jenkins LTS ejecutándose en contenedor.
- Acceso a Docker del host vía `tcp://host.docker.internal:2375`.
- Permite construir y desplegar contenedores localmente (como un mini Heroku).
- Persistencia en volumen `jenkins_home`.

---

## ⚙️ Requisitos
- **Docker Desktop** v4.30+
- Opción activada en *Settings → General → Expose daemon on tcp://localhost:2375 without TLS* ✅

---

## ▶️ Levantar Jenkins

```bash
docker compose up -d
