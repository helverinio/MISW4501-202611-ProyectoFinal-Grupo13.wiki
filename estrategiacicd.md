# Estrategia de Integración Continua y Despliegue Continuo (CI/CD)

## 1. Descripción General

Este documento describe la estrategia de CI/CD implementada en el proyecto utilizando **GitHub Actions** para automatizar pruebas, validación de código, construcción de artefactos y despliegue a infraestructura AWS.

---

## 2. Integración Continua (CI)

### 2.1 Ubicación de Archivos de Configuración

Los workflows de CI se encuentran en:
- **Ruta**: `.github/workflows/`
- **Archivos principales**:
  - `_python-service-ci.yml` - Template compartido para servicios Python (backend)
  - `_frontend-ci.yml` - Template compartido para aplicaciones Angular (frontend)
  - `ci-backend-*.yml` - Workflows específicos para cada microservicio Python
  - `ci-frontend-*.yml` - Workflows específicos para cada aplicación Angular

### 2.2 Estrategia de Triggers

Los workflows se activan automáticamente en los siguientes casos:

#### Para Backend (Microservicios Python):
- **Push a ramas GitFlow**: `feature/**`, `release/**`, `hotfix/**`
- **Pull Requests** hacia: `develop`, `main`, `feature/sprint1`
- **Detección de cambios**: Solo se ejecuta si hay cambios en la carpeta del servicio o en el propio workflow

#### Para Frontend (Aplicaciones Angular):
- **Push a ramas GitFlow**: `develop`, `feature/**`, `release/**`, `hotfix/**`
- **Pull Requests** hacia: `develop`, `main`, `feature/sprint1`
- **Detección de cambios**: Solo se ejecuta si hay cambios en la carpeta de la aplicación o en el workflow

### 2.3 Validaciones en Backend

Cada microservicio Python ejecuta el siguiente pipeline de validación:

**Ubicación de configuración**: `.github/workflows/_python-service-ci.yml`

**Pasos ejecutados**:

1. **Checkout del repositorio**
   - Descarga el código fuente completo

2. **Configuración del ambiente**
   - Instala Python 3.11
   - Actualiza pip e instala dependencias desde `requirements.txt`
   - Instala herramientas de testing: `pytest` y `pytest-cov`

3. **Verificación de pruebas unitarias** ⚠️
   - Valida que existan tests (`test_*.py` o `*_test.py`)
   - Falla si no se encuentran archivos de prueba
   - **Propósito**: Garantizar que todo código está cubierto por tests

4. **Ejecución de pruebas unitarias con cobertura**
   - **Comando**: `pytest` con configuración de cobertura
   - **Parámetros**:
     - `--maxfail=1`: Detiene en el primer error
     - `--cov=app`: Mide cobertura del módulo `app`
     - `--cov-fail-under=80`: Requiere mínimo 80% de cobertura (configurable por servicio)
     - `--cov-report=xml`: Genera reporte en formato XML
   - **Falla si**: Cobertura es menor al umbral definido

5. **Upload de reportes de cobertura**
   - Almacena los reportes como artefactos en GitHub Actions
   - **Nombre del artefacto**: `coverage-{service_name}`

**Microservicios validados**:

| Servicio | Archivo Workflow | Ruta | Cobertura Mínima |
|----------|------------------|------|------------------|
| gateway | `ci-backend-gateway.yml` | `microservices/gateway` | 80% |
| reservas | `ci-backend-reservas.yml` | `microservices/reservas` | 80% |
| pagos | `ci-backend-pagos.yml` | `microservices/pagos` | 80% |
| ext-payments | `ci-backend-ext-payments.yml` | `microservices/ext-payments` | 80% |
| usuarios | `ci-backend-usuarios.yml` | `microservices/usuarios` | 80% |

### 2.4 Validaciones en Frontend

Cada aplicación Angular ejecuta el siguiente pipeline de validación:

**Ubicación de configuración**: `.github/workflows/_frontend-ci.yml`

**Pasos ejecutados**:

1. **Checkout del repositorio**
   - Descarga el código fuente

2. **Configuración del ambiente**
   - Instala Node.js 20
   - Utiliza npm cache para optimizar instalación de dependencias
   - Lee `package-lock.json` desde la carpeta específica de la App

3. **Instalación de dependencias**
   - Comando: `npm ci` (instalación limpia sin modificar lock file)

4. **Linting**
   - Comando: `npm run lint`
   - Valida estándares de código TypeScript/Angular

5. **Pruebas unitarias**
   - Comando: `npm run test -- --watch=false`
   - Variable de entorno: `CI=true`
   - Ejecuta pruebas definidas en `karma.conf.js`

6. **Build de producción** ✅
   - Comando: `npm run build`
   - Genera artefactos compilados en carpeta `dist/`

**Aplicaciones validadas**:

| Aplicación | Archivo Workflow | Ruta |
|-----------|------------------|------|
| web-client | `ci-frontend-web-client.yml` | `frontends/web-client` |
| web-admin | `ci-frontend-web-admin.yml` | `frontends/web-admin` |

---

## 3. Despliegue Continuo (CD)

### 3.1 Ubicación de Archivos de Configuración

El workflow de CD se encuentra en:
- **Ruta**: `.github/workflows/cd-aws-main.yml`
- **Infraestructura como Código (IaC)**: `infra/aws/terraform/`

### 3.2 Trigger de Despliegue

- **Evento**: Pull Request cerrado y **fusionado** a rama `main`
- **Condición**: Solo ejecuta si `github.event.pull_request.merged == true`
- **Región AWS**: `us-east-2`

### 3.3 Flujo de Despliegue

#### **Fase 1: Autenticación y Configuración**

1. **Checkout del commit fusionado**
   - Obtiene el código de la rama main

2. **Configuración de credenciales AWS**
   - Utiliza GitHub OIDC para asumir rol IAM
   - **Rol**: Variable `AWS_GITHUB_ACTIONS_ROLE_ARN` (almacenado en GitHub Secrets)
   - **Duración**: 3600 segundos (validación corta de credenciales)

3. **Inicialización de Terraform**
   - **Ubicación**: `infra/aws/terraform/`
   - Configura backend remoto en S3 con:
     - Bucket: `$TF_BACKEND_BUCKET`
     - Key: `$TF_BACKEND_KEY`
     - DynamoDB Table: Para locks distribuidos
     - Encriptación: Habilitada

**Ubicación de variables de Terraform**: `.github/workflows/cd-aws-main.yml` (variables de GitHub Actions)

#### **Fase 2: Provisión de Infraestructura**

1. **Terraform Apply**
   - Aplica cambios en infraestructura AWS
   - Lock timeout: 15 minutos
   - **Archivos IaC**:
     - `infra/aws/terraform/main.tf` - Recursos principales
     - `infra/aws/terraform/outputs.tf` - Salidas (ECR repos, S3 buckets, etc.)
     - `infra/aws/terraform/providers.tf` - Configuración de proveedores
     - `infra/aws/terraform/variables.tf` - Variables de entrada
     - `infra/aws/terraform/taskdefs/` - Definiciones de tareas ECS

2. **Captura de outputs de Terraform**
   - Exporta outputs a `tf-outputs.json`
   - Contiene referencias a recursos creados (ECR repos, S3 buckets, CloudFront distributions)

#### **Fase 3: Construcción de Imágenes Docker**

1. **Login a Amazon ECR**
   - Autentica con Amazon Elastic Container Registry

2. **Build y Push de Microservicios**
   - **Servicios**: gateway, reservas, pagos, ext-payments, usuarios
   - **Ubicación**: `microservices/{servicio}/`
   - **Proceso**:
     ```
     docker build -t {REPO}:{SHA_COMMIT} {PATH}
     docker tag {REPO}:{SHA_COMMIT} {REPO}:latest
     docker push {REPO}:{SHA_COMMIT}
     docker push {REPO}:latest
     ```
   - Utiliza commit SHA para trazabilidad de versiones

**Variables de salida** (desde `tf-outputs.json`):
- `ecr_repositories` - Mapa de repositorios ECR por servicio

#### **Fase 4: Construcción del Frontend**

1. **Setup de Node.js**
   - Instala Node.js 20
   - Cachea npm packages de ambas apps

2. **Build de Aplicaciones Angular**
   - **web-client**: `frontends/web-client/`
     ```bash
     npm ci
     npm run build -- --configuration production
     ```
   - **web-admin**: `frontends/web-admin/`
     ```bash
     npm ci
     npm run build -- --configuration production
     ```
   - Genera artefactos optimizados en `dist/browser/`

#### **Fase 5: Publicación en S3 y Distribución**

1. **Sync a S3**
   - Sincroniza builds compilados con S3 buckets
   - **Parámetro `--delete`**: Elimina archivos no presentes en build local
   - **Destinos**:
     - `frontends/web-client/dist/browser/` → S3 bucket web-client
     - `frontends/web-admin/dist/browser/` → S3 bucket web-admin

2. **Invalidación CloudFront**
   - Invalida la caché CDN para ambas distribuciones
   - Path: `/*` (todos los objetos)
   - Permite entrega inmediata de nuevas versiones

**Variables de salida** (desde `tf-outputs.json`):
- `frontend_buckets` - S3 buckets por aplicación
- `frontend_cloudfront_distribution_ids` - CloudFront distribution IDs

#### **Fase 6: Despliegue de Servicios ECS (Mediante CodeDeploy)**

1. **Configuración de Blue-Green Deployment**
   - Utiliza AWS CodeDeploy para rolling deployment
   - Estrategia: Blue-Green (zero-downtime)
   - Timeout: 3 horas (180 minutos)

2. **Actualización de ECS Task Definitions**
   - Registra nuevas versiones con imágenes Docker actualizadas
   - Referencia: Commit SHA para auditoría

3. **Despliegue de Servicios**
   - Cada microservicio se actualiza de forma independiente
   - Health checks validan disponibilidad durante rollout

---

## 4. Ciclo Completo de CI/CD

```
┌─────────────────────────────────────────────────────────────────┐
│ Developer: Commit a Rama Feature                                 │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ GitHub Actions - CI Pipeline                                    │
│ ✓ Backend: Tests + Coverage (80% mínimo)                        │
│ ✓ Frontend: Lint + Tests + Build                                │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ Developer: Abre Pull Request a main                              │
│ (CI checks deben pasar para permitir merge)                      │
└──────────────────────┬──────────────────────────────────────────┘
                       │
         ┌─────────────┴──────────────┐
         │ Manual Review & Approval   │
         │ (Code Review Process)      │
         └─────────────┬──────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ PR Mergeado a main                                               │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ GitHub Actions - CD Pipeline                                    │
│ (se ejecuta automáticamente)                                     │
│ ✓ Terraform: Provisionamiento de infraestructura               │
│ ✓ Backend: Build Docker + Push a ECR                            │
│ ✓ Frontend: Build Angular + Sync a S3 + CloudFront             │
│ ✓ ECS: Despliegue Blue-Green                                    │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ ✅ Aplicación en PRODUCCIÓN (us-east-2)                         │
│ • Microservicios en ECS Fargate                                 │
│ • Frontends distribuidos por CloudFront                         │
│ • Base de datos y caché configurados                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Matriz de Requisitos por Entrono

| Fase | Rama | Validaciones | Despliegue |
|------|------|-------------|-----------|
| **Desarrollo** | `develop` | CI en Push | Manual (sin CD) |
| **Feature** | `feature/**` | CI en Push & PR | Manual |
| **Release** | `release/**` | CI en Push & PR | Manual |
| **Producción** | `main` | CI en PR | Automático (CD en merge) |

---

## 6. Guardrails de Calidad

### Backend
- ✅ **Cobertura de Tests**: Mínimo 80% en todos los servicios
- ✅ **Detección de Tests**: Falla si no existen tests
- ✅ **Dependencias**: Instaladas desde `requirements.txt`

### Frontend
- ✅ **Linting**: ESLint/Prettier validación
- ✅ **Unit Tests**: Karma + Jasmine
- ✅ **Build Production**: Minificación y optimización Angular

### Infraestructura
- ✅ **terraform validate**: Validación de sintaxis IaC
- ✅ **Bloqueos distribuidos**: DynamoDB para prevenir race conditions
- ✅ **State management**: Encriptación en reposo (S3)

---

## 7. Troubleshooting y Observabilidad

### Dónde ver resultados de CI
- **GitHub UI**: Actions tab → Workflow específico
- **Reportes de Cobertura**: Artifacts en ejecución completada
- **Logs**: Disponibles en cada step del workflow

### Dónde ver resultados de CD
- **CloudWatch**: Logs de ECS/CodeDeploy
- **AWS Console**: Estado de despliegues en CodeDeploy
- **Terraform State**: `infra/aws/terraform/tfstate-current.json`

---

## 8. Referencias Rápidas en el codigo

| Componente | Ubicación | 
|-----------|-----------|
| Workflows base | `.github/workflows/` |
| Servicios Python | `microservices/*/` | 
| Aplicaciones Angular | `frontends/*/` | 
| Infraestructura Terraform | `infra/aws/terraform/` |
| Secrets & Variables | GitHub Settings > Secrets/Variables | 
| Task Definitions | `infra/aws/terraform/taskdefs/` | 

Evidencias: 
* [Actions](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/actions)
* [Ejemplo action backend](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/actions/runs/23699237983/job/69039881861)
* [Ejemplo action frontend](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/actions/runs/23699491559/job/69040519745)
* [Ejemplo CD](https://github.com/helverinio/MISW4501-202611-ProyectoFinal-Grupo13/actions/runs/23607621970/job/68754595440)

<img width="975" height="412" alt="image" src="https://github.com/user-attachments/assets/7d92214c-6be1-4091-9722-1d27e1759d3f" />

<img width="975" height="251" alt="image" src="https://github.com/user-attachments/assets/0220d631-b285-41b3-8c31-66bb572f56c8" />

<img width="975" height="191" alt="image" src="https://github.com/user-attachments/assets/49d0b457-b1a7-4150-bd29-34c3e98d6a55" />

<img width="975" height="188" alt="image" src="https://github.com/user-attachments/assets/37795cf5-7194-4a1d-9516-6bedc1fc08de" />



