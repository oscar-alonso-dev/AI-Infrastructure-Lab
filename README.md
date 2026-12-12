\# AI Infrastructure Lab



Proyecto práctico de infraestructura de inteligencia artificial local, orientado al aprendizaje y demostración del despliegue de modelos de lenguaje (LLM), gestión de APIs, contenerización y administración de servicios.



La infraestructura integra modelos de IA ejecutados localmente mediante Ollama, con LiteLLM como API Gateway y Docker Compose para gestionar los servicios.



\## 1. Arquitectura



```text

&#x20;             Cliente / Aplicación

&#x20;                      |

&#x20;                      v

&#x20;               LiteLLM Gateway

&#x20;                  Puerto 4000

&#x20;                      |

&#x20;                      v

&#x20;                    Ollama

&#x20;                 Puerto 11434

&#x20;                      |

&#x20;            +---------+---------+

&#x20;            |         |         |

&#x20;            v         v         v

&#x20;         Llama 3.2  Qwen 2.5  Qwen 2.5

&#x20;                     7B        14B



&#x20;                 PostgreSQL

&#x20;              Base de datos

```



\### Componentes



| Componente | Función |

|---|---|

| Ollama | Ejecuta y administra los modelos de lenguaje locales. |

| LiteLLM | API Gateway que proporciona una API compatible con OpenAI, autenticación y enrutamiento entre modelos. |

| PostgreSQL | Almacena información persistente de LiteLLM. |

| Docker Compose | Despliega y administra los servicios de la infraestructura. |

| GPU NVIDIA | Acelera la inferencia de modelos locales cuando es compatible. |



\## 2. Modelos disponibles



La configuración actual de LiteLLM permite acceder a los siguientes modelos:



| Alias en LiteLLM | Modelo en Ollama |

|---|---|

| `llama-local` | `llama3.2:latest` |

| `qwen-7b-local` | `qwen2.5:7b` |

| `qwen-14b-local` | `qwen2.5:14b` |



Los alias permiten utilizar nombres independientes de los nombres originales de los modelos en Ollama.



\## 3. Requisitos



\- Windows 11 o Linux.

\- Docker Desktop o Docker Engine con Docker Compose.

\- Ollama instalado y en ejecución.

\- Modelos LLM descargados mediante Ollama.

\- GPU NVIDIA recomendada para acelerar la inferencia.



\## 4. Estructura del proyecto



```text

AI-Infrastructure-Lab/

│

├── config/

│   └── litellm.yaml

│

├── .env

├── .env.example

├── .gitignore

├── docker-compose.yml

└── README.md

```



\## 5. Instalación y despliegue



\### 5.1. Clonar el repositorio



```bash

git clone https://github.com/oscar-alonso-dev/AI-Infrastructure-Lab.git

cd AI-Infrastructure-Lab

```



\### 5.2. Configurar las variables de entorno



Crear el archivo `.env` a partir de la plantilla:



\*\*Windows CMD:\*\*



```cmd

copy .env.example .env

```



Editar `.env` y sustituir todos los valores de ejemplo por credenciales propias.



Variables necesarias:



\- `LITELLM\_MASTER\_KEY`

\- `LITELLM\_SALT\_KEY`

\- `POSTGRES\_DB`

\- `POSTGRES\_USER`

\- `POSTGRES\_PASSWORD`



El archivo `.env` contiene información sensible y nunca debe subirse al repositorio.



\### 5.3. Descargar los modelos de Ollama



```bash

ollama pull llama3.2:latest

ollama pull qwen2.5:7b

ollama pull qwen2.5:14b

```



Comprobar que Ollama está en ejecución antes de iniciar LiteLLM.



\### 5.4. Iniciar la infraestructura



```bash

docker compose up -d

```



Este comando inicia los servicios de PostgreSQL y LiteLLM.



\### 5.5. Comprobar los servicios



```bash

docker compose ps

docker compose logs --tail 30 litellm

```



API de LiteLLM:



```text

http://localhost:4000

```



\## 6. Uso de la API



\### Consultar los modelos disponibles



```cmd

curl http://localhost:4000/v1/models -H "Authorization: Bearer TU\_MASTER\_KEY"

```



\### Enviar una petición a un modelo



```cmd

curl http://localhost:4000/v1/chat/completions -H "Content-Type: application/json" -H "Authorization: Bearer TU\_MASTER\_KEY" -d "{\\"model\\":\\"qwen-7b-local\\",\\"messages\\":\[{\\"role\\":\\"user\\",\\"content\\":\\"Explica qué es una API.\\"}]}"

```



La petición se envía a LiteLLM, que identifica el modelo solicitado y redirige la petición a Ollama.



\## 7. Gestión de claves y permisos



LiteLLM permite gestionar dos tipos principales de credenciales:



\- \*\*Master Key:\*\* clave administrativa para gestionar LiteLLM.

\- \*\*Virtual Keys:\*\* credenciales individuales para usuarios o aplicaciones, con permisos y límites de consumo configurables.



Ejemplo de creación de una Virtual Key limitada a Qwen 7B:



```cmd

curl http://localhost:4000/key/generate -X POST -H "Content-Type: application/json" -H "Authorization: Bearer TU\_MASTER\_KEY" -d "{\\"models\\":\[\\"qwen-7b-local\\"]}"

```



Las Virtual Keys deben almacenarse de forma segura y nunca publicarse en el repositorio.



\## 8. Objetivos de aprendizaje



Este proyecto se desarrolla como entorno práctico de aprendizaje de AI Infrastructure y AI Platform Engineering.



Tecnologías y conceptos trabajados:



\- Despliegue e inferencia de modelos LLM locales.

\- Cuantización y gestión de modelos.

\- Administración de CPU, RAM, GPU y VRAM.

\- Arquitectura AI Gateway.

\- APIs compatibles con OpenAI.

\- Autenticación y control de acceso.

\- Docker y Docker Compose.

\- Integración con PostgreSQL.

\- Monitorización y automatización de infraestructura.



\## 9. Hoja de ruta



\- \[x] Despliegue de modelos locales mediante Ollama.

\- \[x] Infraestructura con Docker Compose.

\- \[x] Integración de LiteLLM como AI Gateway.

\- \[x] Integración de PostgreSQL.

\- \[x] Configuración de múltiples modelos.

\- \[x] Creación de Virtual Keys y permisos por modelo.

\- \[ ] Gestión avanzada de APIs y límites de consumo.

\- \[ ] Monitorización con Prometheus y Grafana.

\- \[ ] Despliegue con Kubernetes.

\- \[ ] Automatización CI/CD.

\- \[ ] Infraestructura como código con Terraform.



\## 10. Seguridad



\- Excluir `.env` del control de versiones.

\- No publicar Master Keys ni Virtual Keys.

\- Utilizar claves individuales para cada aplicación o usuario.

\- Restringir la exposición de los servicios en la red.

\- Aplicar autenticación y controles de acceso adecuados.



\---



\*\*Proyecto:\*\* AI Infrastructure Lab  

\*\*Autor:\*\* oscar-alonso-dev  

\*\*Objetivo:\*\* aprendizaje práctico y demostración de tecnologías de infraestructura de inteligencia artificial.

