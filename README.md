# AI-Infrastructure-Lab

Laboratorio práctico de infraestructura de Inteligencia Artificial. Proyecto personal orientado al despliegue, integración, administración y control de modelos de lenguaje (LLM) en un entorno local.

El objetivo es aprender cómo construir una infraestructura capaz de ofrecer diferentes modelos de IA a usuarios y aplicaciones, centralizando el acceso mediante un AI Gateway y aplicando controles de seguridad y consumo.

## 1. Arquitectura

La infraestructura utiliza Ollama para ejecutar los modelos localmente, LiteLLM como puerta de enlace de IA y PostgreSQL para almacenar información persistente.

```text
              CLIENTE / APLICACIÓN
                       |
                       v
                LITELLM GATEWAY
                  Puerto 4000
                       |
              API compatible OpenAI
                       |
                       v
                    OLLAMA
                 Puerto 11434
                       |
              +--------+--------+
              |        |        |
              v        v        v
           Llama 3.2 Qwen 7B  Qwen 14B

                 POSTGRESQL
                Base de datos
```

### Componentes

| Tecnología | Función |
|---|---|
| Ollama | Ejecución y administración de modelos LLM locales. |
| LiteLLM | AI Gateway para centralizar peticiones, autenticación, permisos y enrutamiento. |
| PostgreSQL | Persistencia de información de LiteLLM. |
| Docker | Ejecución de servicios en contenedores. |
| Docker Compose | Despliegue y administración de la infraestructura. |
| NVIDIA GPU | Aceleración de inferencia mediante GPU cuando es compatible. |

## 2. Modelos configurados

Los modelos se ejecutan localmente mediante Ollama y se exponen a través de LiteLLM utilizando alias independientes.

| Alias en LiteLLM | Modelo en Ollama |
|---|---|
| `llama-local` | `llama3.2:latest` |
| `qwen-7b-local` | `qwen2.5:7b` |
| `qwen-14b-local` | `qwen2.5:14b` |

Esta separación permite que las aplicaciones utilicen un nombre lógico sin depender directamente del nombre del modelo en Ollama.

## 3. Requisitos

- Windows 11 o Linux.
- Docker Desktop o Docker Engine.
- Docker Compose.
- Ollama instalado y funcionando.
- Modelos descargados mediante Ollama.
- GPU NVIDIA recomendada para acelerar la inferencia.

## 4. Estructura del proyecto

```text
AI-Infrastructure-Lab/
│
├── config/
│   └── litellm.yaml
│
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

El archivo `.env` se crea localmente y está excluido del repositorio mediante `.gitignore`.

## 5. Instalación y despliegue

### 5.1. Clonar el repositorio

Desde Windows CMD:

```cmd
git clone https://github.com/oscar-alonso-dev/AI-Infrastructure-Lab.git
cd AI-Infrastructure-Lab
```

### 5.2. Configurar variables de entorno

Crear el archivo `.env` a partir de la plantilla:

```cmd
copy .env.example .env
```

Editar el archivo:

```cmd
notepad .env
```

Configurar las siguientes variables con valores propios y seguros:

```dotenv
LITELLM_MASTER_KEY=TU_MASTER_KEY
LITELLM_SALT_KEY=TU_SALT_KEY

POSTGRES_DB=litellm
POSTGRES_USER=litellm
POSTGRES_PASSWORD=TU_PASSWORD
```

**Importante:** estos valores son ejemplos. Deben sustituirse por credenciales propias antes de iniciar los servicios.

Nunca subir `.env` a GitHub.

### 5.3. Descargar los modelos

Comprobar que Ollama está instalado y descargar los modelos:

```cmd
ollama pull llama3.2:latest
ollama pull qwen2.5:7b
ollama pull qwen2.5:14b
```

Comprobar los modelos disponibles:

```cmd
ollama list
```

### 5.4. Iniciar la infraestructura

Desde la carpeta del proyecto:

```cmd
docker compose up -d
```

Docker Compose inicia:

- PostgreSQL.
- LiteLLM.

LiteLLM se comunica con Ollama mediante:

```text
http://host.docker.internal:11434
```

Esta dirección permite que el contenedor Docker acceda al servicio Ollama ejecutado en Windows.

### 5.5. Comprobar los servicios

Consultar el estado:

```cmd
docker compose ps
```

Consultar los registros de LiteLLM:

```cmd
docker compose logs --tail 30 litellm
```

La API de LiteLLM estará disponible localmente en:

```text
http://localhost:4000
```

## 6. Uso de la API

LiteLLM proporciona una API compatible con OpenAI para acceder a los modelos configurados.

### 6.1. Comprobar disponibilidad

```cmd
curl http://localhost:4000/health/liveliness
```

### 6.2. Consultar modelos registrados

```cmd
curl http://localhost:4000/v1/models -H "Authorization: Bearer TU_MASTER_KEY"
```

### 6.3. Enviar una petición a un modelo

Ejemplo utilizando Qwen 7B:

```cmd
curl http://localhost:4000/v1/chat/completions -H "Content-Type: application/json" -H "Authorization: Bearer TU_MASTER_KEY" -d "{\"model\":\"qwen-7b-local\",\"messages\":[{\"role\":\"user\",\"content\":\"Explica qué es una API.\"}]}"
```

El recorrido de la petición es:

1. La aplicación envía una petición HTTP a LiteLLM.
2. LiteLLM autentica la solicitud.
3. Identifica el alias del modelo solicitado.
4. Redirige la petición a Ollama.
5. Ollama ejecuta el modelo.
6. La respuesta vuelve a la aplicación a través de LiteLLM.

## 7. Gestión de claves y permisos

LiteLLM permite centralizar la autenticación y controlar qué usuarios o aplicaciones pueden utilizar cada modelo.

### Master Key

Es la clave administrativa de LiteLLM.

Se utiliza para realizar operaciones de administración, como crear Virtual Keys, gestionar equipos y configurar permisos.

Debe mantenerse privada y no compartirse con usuarios finales.

### Virtual Keys

Son credenciales individuales que permiten a usuarios o aplicaciones acceder a la API.

Cada Virtual Key puede tener configuraciones específicas:

- Modelos autorizados.
- Límites de peticiones.
- Límites de tokens.
- Presupuesto máximo.
- Fecha de expiración.

### Crear una Virtual Key

Ejemplo de creación de una clave con acceso exclusivo a Qwen 7B:

```cmd
curl http://localhost:4000/key/generate -X POST -H "Content-Type: application/json" -H "Authorization: Bearer TU_MASTER_KEY" -d "{\"models\":[\"qwen-7b-local\"]}"
```

La respuesta contiene una clave secreta que debe guardarse de forma segura.

LiteLLM no vuelve a mostrar el secreto original cuando se consulta posteriormente la información de la clave.

### Consultar las Virtual Keys

```cmd
curl http://localhost:4000/key/list -H "Authorization: Bearer TU_MASTER_KEY"
```

### Consultar información de una Virtual Key

Se puede consultar mediante su identificador interno:

```cmd
curl -G http://localhost:4000/key/info -H "Authorization: Bearer TU_MASTER_KEY" --data-urlencode "key=TU_TOKEN_ID"
```

La información permite comprobar modelos autorizados, estado, límites y equipo asociado.

## 8. Organización por departamentos

LiteLLM permite utilizar Teams para organizar los accesos por departamentos o grupos de usuarios.

Ejemplo de organización:

| Departamento | Modelos autorizados |
|---|---|
| Administración | Llama 3.2 |
| Desarrollo | Qwen 7B y Qwen 14B |
| Soporte | Qwen 7B |

Cada departamento puede disponer de sus propias Virtual Keys y límites de consumo.

### Crear un equipo

Ejemplo de creación de un equipo para Soporte:

```cmd
curl http://localhost:4000/team/new -X POST -H "Content-Type: application/json" -H "Authorization: Bearer TU_MASTER_KEY" -d "{\"team_alias\":\"Soporte\",\"models\":[\"qwen-7b-local\"],\"rpm_limit\":5,\"tpm_limit\":5000}"
```

### Asociar una Virtual Key a un equipo

```cmd
curl http://localhost:4000/key/update -X POST -H "Content-Type: application/json" -H "Authorization: Bearer TU_MASTER_KEY" -d "{\"key\":\"TU_VIRTUAL_KEY\",\"team_id\":\"TU_TEAM_ID\"}"
```

De esta forma, las claves pueden organizarse y administrarse dentro de la estructura de equipos.

## 9. Control de consumo: RPM y TPM

LiteLLM permite establecer límites de utilización para evitar consumos excesivos.

| Parámetro | Significado |
|---|---|
| RPM | Requests Per Minute: máximo de peticiones por minuto. |
| TPM | Tokens Per Minute: máximo de tokens por minuto. |
| Max Budget | Presupuesto máximo asociado a una clave o equipo. |
| Expiration | Fecha de expiración de una clave. |

Ejemplo: crear una Virtual Key con acceso a Qwen 7B y un máximo de 2 peticiones por minuto:

```cmd
curl http://localhost:4000/key/generate -X POST -H "Content-Type: application/json" -H "Authorization: Bearer TU_MASTER_KEY" -d "{\"models\":[\"qwen-7b-local\"],\"rpm_limit\":2,\"tpm_limit\":5000}"
```

Si una clave supera los límites configurados, LiteLLM puede rechazar las peticiones correspondientes.

## 10. Seguridad

Aspectos de seguridad aplicados al laboratorio:

- Exclusión de `.env` mediante `.gitignore`.
- Uso de variables de entorno para credenciales.
- Separación entre Master Key y Virtual Keys.
- Control de acceso por modelos.
- Organización de permisos mediante equipos.
- Límites de consumo por clave o equipo.
- Exposición local de la API mediante `127.0.0.1:4000`.

Las claves reales nunca deben incluirse en el código, documentación pública o repositorio.

## 11. Hoja de ruta

Estado actual y próximos objetivos:

- [x] Instalación y ejecución local de modelos con Ollama.
- [x] Integración de Docker y Docker Compose.
- [x] Despliegue de LiteLLM como AI Gateway.
- [x] Integración con PostgreSQL.
- [x] Configuración de múltiples modelos.
- [x] API compatible con OpenAI.
- [x] Creación y gestión de Virtual Keys.
- [x] Permisos de acceso por modelo.
- [x] Organización mediante Teams y departamentos.
- [x] Configuración de límites RPM y TPM.
- [ ] Monitorización con Prometheus y Grafana.
- [ ] Observabilidad y análisis de rendimiento.
- [ ] Automatización CI/CD con GitHub Actions.
- [ ] Orquestación de servicios con Kubernetes.
- [ ] Infraestructura como código con Terraform.

## 12. Objetivo del proyecto

AI-Infrastructure-Lab es un proyecto práctico de aprendizaje orientado a AI Infrastructure y AI Platform Engineering.

Busca aplicar conocimientos de administración de sistemas, redes, contenedores, APIs, seguridad y automatización a la construcción de infraestructuras capaces de desplegar y ofrecer servicios de Inteligencia Artificial.

El proyecto evoluciona progresivamente mediante pruebas, documentación y nuevas funcionalidades.

---

**Proyecto:** AI-Infrastructure-Lab  
**Repositorio:** https://github.com/oscar-alonso-dev/AI-Infrastructure-Lab  
**Autor:** oscar-alonso-dev
