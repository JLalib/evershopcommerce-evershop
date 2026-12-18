# 🛒 EverShop: Plataforma E-commerce Moderna con TypeScript, GraphQL y React

[![GitHub](https://img.shields.io/badge/GitHub-evershopcommerce%2Fevershop-181717?logo=github)](https://github.com/evershopcommerce/evershop)
[![Docker](https://img.shields.io/badge/Docker-evershopcommerce%2Fevershop-2496ED?logo=docker)](https://hub.docker.com/r/evershopcommerce/evershop)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](https://github.com/evershopcommerce/evershop/blob/main/LICENSE)

## 📋 Descripción general

**EverShop** es una plataforma de comercio electrónico moderna, construida con **TypeScript** como lenguaje principal, **GraphQL** para la capa de datos y **React** para la interfaz de usuario. Su arquitectura modular permite extender y personalizar cada aspecto del sistema mediante extensiones y temas, lo que la convierte en una opción sólida para proyectos que requieren flexibilidad total sin sacrificar la experiencia de desarrollo.

El proyecto está licenciado bajo **GPL-3.0** y cuenta con una comunidad activa en GitHub, Discord y Twitter.

## ✨ Características principales

- **TypeScript First** – Código base escrito íntegramente en TypeScript, proporcionando tipado estático, autocompletado y mayor mantenibilidad.
- **API GraphQL** – Capa de datos expuesta mediante GraphQL, permitiendo consultas flexibles y eficientes desde el frontend y facilitando integraciones externas.
- **Frontend React 19** – Interfaz de tienda y panel de administración construidos con React 19, aprovechando las últimas características del framework.
- **Arquitectura Modular** – Sistema de extensiones y temas que permite añadir funcionalidades y personalizar la apariencia sin modificar el núcleo.
- **Desarrollo con Docker** – Imagen oficial de Docker y `docker-compose.yml` listos para usar, con PostgreSQL 16 como base de datos predeterminada.
- **CLI Integrada** – Comandos para instalación, creación de usuarios, seed de datos, gestión de temas y compilación, accesibles mediante `npm scripts`.
- **Licencia GPL-3.0** – Software libre con licencia copyleft que garantiza la libertad de uso, modificación y distribución del código.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Node.js 20 o superior (para desarrollo local sin Docker)
- PostgreSQL 16 (gestionado automáticamente por Docker Compose)
- Puerto **3000** disponible para la aplicación
- Puerto **5432** disponible para la base de datos (opcional, solo si se expone)

## 🐳 Instalación

### Descargar docker-compose.yml

Obtén el archivo de composición oficial desde el repositorio:

```bash
curl -sSL https://raw.githubusercontent.com/evershopcommerce/evershop/main/docker-compose.yml -o docker-compose.yml
```

### Levantar los servicios

Inicia la aplicación y la base de datos en segundo plano:

```bash
docker compose up -d
```

### Acceder al proyecto

| Servicio | URL |
|----------|-----|
| **Aplicación web** | http://localhost:3000 |

> La tienda y el panel de administración estarán disponibles en `http://localhost:3000` tras completar el arranque de los contenedores.

## ⚙️ Configuración

1. **Variables de entorno de la base de datos**  
   El servicio `app` en `docker-compose.yml` utiliza las siguientes variables para conectar a PostgreSQL:
   ```yaml
   environment:
     DB_HOST: database
     DB_PORT: 5432
     DB_PASSWORD: postgres
     DB_USER: postgres
     DB_NAME: postgres
   ```
   Puedes sobrescribirlas mediante un archivo `.env` o directamente en `docker-compose.yml`.

2. **Persistencia de datos**  
   El volumen `postgres-data` asegura que los datos de la base de datos sobrevivan a reinicios y actualizaciones:
   ```yaml
   volumes:
     - postgres-data:/var/lib/postgresql/data
   ```

3. **Comandos CLI disponibles**  
   Desde el contenedor o en desarrollo local, la CLI expone:
   ```bash
   npm run setup          # Instalación inicial
   npm run user:create    # Crear usuario administrador
   npm run seed           # Poblar base de datos con datos de prueba
   npm run theme:active   # Activar tema
   npm run theme:create   # Crear nuevo tema
   npm run compile        # Compilar TypeScript a dist
   npm run build          # Construir bundles de frontend
   npm run dev            # Modo desarrollo con recarga en caliente
   ```

## 🚀 Primeros pasos

1. Descarga el `docker-compose.yml` oficial (ver sección **Instalación**).
2. Ejecuta `docker compose up -d` para levantar la pila completa.
3. Espera a que los contenedores estén *healthy* (verifica con `docker compose ps`).
4. Abre el navegador en **http://localhost:3000**.
5. Sigue el asistente de instalación web o ejecuta `npm run setup` y `npm run user:create` desde el contenedor `app` para crear tu usuario administrador.
6. ¡Listo! Ya puedes personalizar tu tienda, instalar extensiones o desarrollar tu propio tema.

## 💡 Casos de uso

- Crear tiendas online personalizadas con control total sobre el código y la experiencia de usuario.
- Desarrollar marketplaces o plataformas multi-vendedor mediante extensiones a medida.
- Proyectos *headless* donde el frontend consume la API GraphQL de EverShop.
- Migración desde plataformas monolíticas hacia una arquitectura modular y moderna.
- Entornos de desarrollo y *staging* reproducibles gracias a Docker Compose.

## 🔒 Acceso remoto seguro

Para exponer EverShop de forma segura en Internet:

- Despliega un **reverse proxy** (Traefik, Nginx Proxy Manager, Caddy) delante del contenedor `app`.
- Habilita **TLS/SSL** automático con Let's Encrypt.
- Restringe el acceso al panel de administración mediante **autenticación básica**, **OAuth/OIDC** o **VPN** (WireGuard, Tailscale).
- No expongas directamente el puerto 5432 de PostgreSQL; usa la red interna de Docker.

## 🛠️ Gestión y mantenimiento

### Actualizar imagen

```bash
docker compose pull
docker compose up -d
```

### Ver logs

```bash
docker compose logs -f app
docker compose logs -f database
```

### Backup de base de datos

```bash
docker run --rm \
  -v evershop_postgres-data:/data \
  -v $(pwd)/backup:/backup \
  alpine tar czf /backup/postgres-backup-$(date +%F).tar.gz -C /data .
```

### Limpiar recursos no usados

```bash
docker compose down -v --remove-orphans
docker system prune -f
```

## 📝 Licencia

Este proyecto está licenciado bajo **GPL-3.0**. Consulta el archivo [LICENSE](https://github.com/evershopcommerce/evershop/blob/main/LICENSE) para más detalles.

---

> 📖 **Artículo original**: [EverShop: Plataforma E-commerce Moderna con TypeScript, GraphQL y React](https://genbyte.blogspot.com/2026/11/evershop-plataforma-e-commerce-moderna.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad**: [Discord](https://discord.gg/GSzt7dt7RM) · [GitHub](https://github.com/evershopcommerce/evershop) · [Twitter/X](https://twitter.com/evershop)