# 🏢 Plataforma de Operaciones Empresariales con IA

[![Python](https://img.shields.io/badge/Python-3.12+-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-green)](https://fastapi.tiangolo.com)
[![Next.js](https://img.shields.io/badge/Next.js-16-purple)](https://nextjs.org)
[![4Geeks Academy](https://img.shields.io/badge/4Geeks-Academy-blue)](https://4geeksacademy.com)

**Monorepo full-stack que demuestra sistemas empresariales aumentados con IA** — desde agentes inteligentes y pipelines RAG hasta paneles de operaciones en tiempo real y gestión de proveedores. Construido para la cadena de restaurantes **Brasaland** como proyecto final del programa de Ingeniería en IA de 4Geeks Academy.

> _English version available in [README.md](./README.md)._

---

## 📋 Contenido

- [¿Qué es?](#-qué-es)
- [El Problema](#-el-problema)
- [La Solución](#-la-solución)
- [Stack Tecnológico](#-stack-tecnológico)
- [Arquitectura](#-arquitectura)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Inicio Rápido](#-inicio-rápido)
- [Documentación](#-documentación)
- [Capturas](#-capturas)
- [Demo](#-demo)
- [Roadmap](#-roadmap)

---

## 🎯 ¿Qué Es?

Este repositorio es un **proyecto final de Ingeniería en IA** que construye una plataforma completa de operaciones internas para **Brasaland**, una cadena de 14 restaurantes que opera en Colombia y Florida.

Demuestra **integración de IA de punta a punta** en un contexto empresarial real:

- 🤖 **Agentes de IA** que asisten en operaciones, gestión de proveedores y servicio al cliente
- 🧠 **Pipelines RAG (Retrieval-Augmented Generation)** que fundamentan respuestas de IA en conocimiento empresarial
- 🔄 **Automatización de flujos** para seguimiento de incidencias, reportes y notificaciones
- 📊 **Analítica predictiva** para pronósticos de ventas y planificación operativa
- 🖥️ **Aplicaciones full-stack** — frontends Next.js, backends FastAPI, sistemas de eventos en tiempo real
- 🔒 **Seguridad de nivel empresarial** con telemetría y auditoría

> Este no es un proyecto de juguete. Simula la complejidad de sistemas de IA en producción desplegados en una empresa real.

---

## ❓ El Problema

**Brasaland** creció de un restaurante a 14 ubicaciones en dos países — pero sus operaciones aún se manejaban con WhatsApp, hojas de cálculo y llamadas manuales.

La empresa necesitaba una **plataforma centralizada aumentada con IA** — no solo otro panel, sino un sistema que pudiera razonar, aprender y automatizar.

---

## ✅ La Solución

| Capacidad | Implementación |
|-----------|---------------|
| 🏷️ **Gestor Centralizado de Incidencias** | Triaje, categorización y enrutamiento con IA |
| 🤖 **Agentes Inteligentes** | Agentes especializados para operaciones, compras, soporte |
| 📚 **Base de Conocimiento Empresarial** | Pipeline RAG sobre documentos internos de Brasaland |
| 📊 **Analítica Predictiva** | Modelos ML para pronóstico de ventas (Random Forest) |
| 🔄 **Automatización de Flujos** | Incidencia → acción → notificación automatizada |
| 🖥️ **Apps Full-Stack** | Panel de operaciones, web pública, portal de aplicación |
| 🔒 **Seguridad y Cumplimiento** | Auditoría NIST AI RMF, OWASP Top 10, telemetría |

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías |
|------|-------------|
| **Backend** | Python 3.12+, FastAPI, LangGraph, Celery, Redis, PostgreSQL + pgvector, Qdrant |
| **Frontend** | Next.js 16 (React 19), Tailwind CSS, TypeScript |
| **IA y Datos** | scikit-learn, pandas, numpy, FastEmbed, OpenAI API |
| **Infraestructura** | Docker Compose, uv, MCP |

---

## 🏗️ Arquitectura

```
Cliente (Next.js / HTML) → API (FastAPI) → Servicios (Celery, RAG, ML) → Datos (PG, Qdrant, Redis)
```

Ver [architecture.md](./docs/architecture/architecture.md) para detalles completos.

---

## 📁 Estructura del Proyecto

```
ai-engineering-company-project-monorepo/
├── .agents/          # Configuración del sistema de agentes IA
├── agents/           # Patrones y plantillas de agentes
├── apps/             # Aplicaciones de producción
├── audit/            # Auditorías de UX/diseño
├── data/             # Capa de datos (raw, process, pipelines, eval)
├── docs/             # Documentación centralizada
│   ├── architecture/ # Arquitectura y decisiones técnicas
│   ├── context/      # Contexto de empresa y proyecto
│   ├── guides/       # Guías de desarrollo
│   ├── reports/      # Reportes técnicos
│   └── ...
├── mcps/             # Configuraciones de servidores MCP
├── memory-bank/      # Memoria persistente de agentes IA
├── migrations/       # Migraciones de base de datos
├── packages/         # Paquetes compartidos
├── scripts/          # Automatización y análisis
│   └── analysis/     # Scripts de ML (modelos, evaluación)
├── services/         # Backend (FastAPI, reporting)
├── skills/           # Skills reutilizables para agentes
├── src/              # Código TypeScript compartido (@repo/*)
├── tests/            # Suites de pruebas
├── uis/              # Interfaces de usuario
└── workflows/        # Definiciones de flujos de trabajo
```

Ver [README.md](./README.md) para la estructura completa.

---

## 🚀 Inicio Rápido

```bash
# Requisitos: Docker, Python 3.12+, Node.js 20+, uv

# 1. Clonar y configurar entorno
git clone https://github.com/AnthonyPV052/ai-engineering-company-project-monorepo.git
cd ai-engineering-company-project-monorepo
cp .env.example .env

# 2. Iniciar servicios backend
docker compose up -d

# 3. Ejecutar pruebas
uv run --project services/api pytest

# 4. Iniciar frontend
cd uis/website && npm install && npm run dev
```

---

## 📚 Documentación

| Documento | Descripción |
|-----------|-------------|
| [architecture.md](./docs/architecture/architecture.md) | Arquitectura del sistema |
| [decisions.md](./docs/architecture/decisions.md) | Registro de decisiones técnicas (ADRs) |
| [setup.md](./docs/guides/setup.md) | Guía de instalación y configuración |
| [deployment.md](./docs/guides/deployment.md) | Estrategia de despliegue |
| [REORGANIZATION.md](./REORGANIZATION.md) | Propuesta y ejecución de reorganización del repositorio |

---

## 📸 Capturas

> [PENDIENTE: Insertar captura del dashboard de incidencias]

> [PENDIENTE: Insertar captura del backoffice de operaciones]

> [PENDIENTE: Insertar captura del portal de aplicación]

## 🎥 Demo

> [PENDIENTE: Insertar GIF de navegación del backoffice]

> [PENDIENTE: Insertar enlace de video demo]

---

## 🗺️ Roadmap

| Fase | Enfoque | Estado |
|------|---------|--------|
| **Fase 1-9** | Fundación, incidencias, RAG, agentes, tiempo real, memoria, frontends, seguridad, telemetría | ✅ Completado |
| **Fase 10** | Talent Pipeline Tracker | 🔄 En Progreso |
| **Fase 11-12** | Colaboración multi-agente, CI/CD, despliegue producción | 📅 Planeado |

---

<div align="center">
  <sub>
    Construido con ❤️ para el proyecto final de Ingeniería en IA ·
    <a href="https://4geeksacademy.com">4Geeks Academy</a>
  </sub>
</div>

---

## Hitos (referencia)

| Hito | Enfoque       | Entregables típicos                              |
| ---- | ------------- | ------------------------------------------------ |
| 0    | Prework       | Configuración del entorno, primeros prompts      |
| 1    | Web           | Sitio corporativo, formularios, SEO              |
| 2    | Programación  | Lógica de negocio, puntuación, cálculos          |
| 3    | UI con IA     | Interfaces generadas con IA                      |
| 4    | Next.js       | Portales, app de fidelización, UI de operaciones |
| 5    | Backend       | API central (ubicaciones, menús, ventas, etc.)   |
| 6    | Telemetría    | Pipeline de datos, dashboards                    |
| 7    | RAG y memoria | Base de conocimiento semántica, búsqueda         |
| 8    | Agentes       | Agentes de soporte, onboarding, formación        |
| 9    | Workflows     | Automatizaciones con n8n                         |
| 10   | Tiempo real   | Dashboards en vivo, alertas, streaming           |

---

## Enlaces

- [4Geeks Academy — Ingeniería de IA](https://4geeksacademy.com/es/programas-de-carrera/ingenieria-ia)
- [Cómo empezar un proyecto de código](https://4geeks.com/lesson/how-to-start-a-project)

---

## Contribuidores

Esta plantilla fue creada como parte del Programa de Carrera de Ingeniería de IA de 4Geeks Academy por [@marcogonzalo](https://www.linkedin.com/in/marcogonzalo) y [@alezanchezr](https://x.com/alesanchezr), junto a otros muchos colaboradores. Descubre más sobre nuestro [Curso de Ingeniería de IA](https://4geeksacademy.com/es/programas-de-carrera/ingenieria-ia) y sobre [otros cursos](https://4geeksacademy.com/es/comparar-programas).

Puedes encontrar otras plantillas y recursos similares en la [página de GitHub de 4Geeks Academy](https://github.com/4geeksacademy).

_Esta plantilla la mantiene 4Geeks Academy para el track de Ingeniería de IA. Uso exclusivo del programa._
