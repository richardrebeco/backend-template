# NestJS Backend Template

Una plantilla moderna y completa para desarrollar APIs REST con NestJS, TypeScript 6, y CI/CD automatizado.

[![Node.js Version](https://img.shields.io/badge/Node.js-22.x-green.svg)](https://nodejs.org/)
[![NestJS Version](https://img.shields.io/badge/NestJS-11.x-red.svg)](https://nestjs.com/)
[![TypeScript Version](https://img.shields.io/badge/TypeScript-6.x-blue.svg)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🚀 Características

- **NestJS 11** - Framework moderno para Node.js
- **TypeScript 6** - Tipado estático avanzado
- **Node.js 22** - Última versión LTS
- **ESLint 9** - Linting moderno con reglas de TypeScript
- **Prettier** - Formateo automático de código
- **Jest** - Testing framework completo
- **Docker** - Containerización optimizada
- **GitHub Actions** - CI/CD automatizado
- **Health Checks** - Endpoints de monitoreo

## 📋 Prerrequisitos

- Node.js 22.x o superior
- npm o yarn
- Docker (opcional)

## 🛠️ Instalación

```bash
# Clonar el repositorio
git clone <repository-url>
cd nestjs-backend-template

# Instalar dependencias
npm install
```

## 🚀 Uso

### Desarrollo

```bash
# Iniciar en modo desarrollo con hot-reload
npm run start:dev

# Iniciar en modo debug
npm run start:debug

# Construir la aplicación
npm run build

# Ejecutar en producción
npm run start:prod
```

### Testing

```bash
# Ejecutar todos los tests
npm test

# Ejecutar tests en modo watch
npm run test:watch

# Ejecutar tests con cobertura
npm run test:cov

# Ejecutar tests e2e
npm run test:e2e
```

### Linting y Formateo

```bash
# Ejecutar linter
npm run lint

# Formatear código
npm run format
```

## 📁 Estructura del Proyecto

```
src/
├── app.controller.ts      # Controlador principal
├── app.controller.spec.ts # Tests unitarios
├── app.module.ts          # Módulo raíz
├── app.service.ts         # Servicio principal
└── main.ts                # Punto de entrada

test/
└── app.e2e-spec.ts        # Tests end-to-end

.github/
└── workflows/
    └── ci-cd.yml          # Pipeline CI/CD
```

## 🐳 Docker

### Construir imagen

```bash
docker build -t nestjs-backend-template .
```

### Ejecutar contenedor

```bash
docker run -p 3000:3000 nestjs-backend-template
```

### Usar Docker Compose

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - '3000:3000'
    environment:
      - NODE_ENV=production
```

## 🔧 Configuración

### Variables de Entorno

Crear un archivo `.env` en la raíz del proyecto:

```env
NODE_ENV=development
PORT=3000
CORS_ORIGIN=http://localhost:3000
```

### TypeScript

La configuración de TypeScript está optimizada para:
- Target: ES2022
- Módulos: CommonJS
- Strict mode: Habilitado parcialmente
- Source maps: Habilitados
- Decorators: Soportados

## 📊 API Endpoints

### GET /api
Retorna información básica de la aplicación.

**Respuesta:**
```json
{
  "message": "¡Hola desde NestJS Backend Template!",
  "timestamp": "2024-01-01T00:00:00.000Z",
  "version": "1.0.0"
}
```

### GET /api/health
Endpoint de health check para monitoreo.

**Respuesta:**
```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

## 🔒 Seguridad

- CORS configurado
- Health checks implementados
- Docker con usuario no-root
- Auditoría automática de dependencias en CI

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 🙏 Agradecimientos

- [NestJS](https://nestjs.com/) - Framework principal
- [TypeScript](https://www.typescriptlang.org/) - Sistema de tipos
- [Jest](https://jestjs.io/) - Framework de testing