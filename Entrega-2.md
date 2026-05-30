# Entrega 2 — Integración Continua y Despliegue Continuo (CI/CD)

Informe de experiencia de la Entrega 2 de VaquitaApp. El objetivo de esta entrega es
incorporar un flujo de Integración Continua / Despliegue Continuo (CI/CD) sobre el MVP
construido en la Entrega 1, junto con dos nuevos requerimientos funcionales y los
compromisos pendientes de la entrega anterior.

## Objetivo de la Entrega 2

- Automatizar el ciclo de validación: que cada cambio en el repositorio (push / PR) dispare
  un pipeline que ejecute pruebas y compilación, sin pasos manuales.
- Asociar el estado al commit/PR: que el resultado quede reflejado en GitHub (verde/rojo) y
  bloquee la integración si algo rompe, terminando con el "en mi máquina funciona".
- Detectar errores temprano y dar trazabilidad (historial de ejecuciones, logs).
- Notificar al equipo vía Slack cuando el pipeline pasa o falla.
- Profesionalizar la infraestructura como base para el despliegue de la Entrega 3.

## Qué se implementó

- Pipeline CI/CD en GitHub Actions (`node.js.yml`): pruebas del backend más lint y build del
  frontend en cada push/PR a `develop` y `main`.
- Integraciones: GitHub con Actions (status checks y branch protection) y Actions con Slack.
- Dos requerimientos funcionales nuevos: metas parciales (hitos) y pago de múltiples cuotas
  en fondos por cuota.
- Correcciones y mejoras comprometidas en la Entrega 1.

> Herramienta elegida: GitHub Actions. El enunciado de la Entrega 2 permite explícitamente
> usar otras herramientas de CI/CD además de Jenkins (sección 3.3: "También se puede utilizar
> otras herramientas de CI/CD, como por ejemplo Azure DevOps o Github actions").

## Contenido del informe

| Sección (Anexo A) | Página |
|---|---|
| Arquitectura / Infraestructura (obligatoria) | [Arquitectura del proyecto](Arquitectura-del-proyecto) (sección Infraestructura y CI/CD) |
| Pipeline CI/CD, integraciones, cómo ejecutar, pruebas y CI | [Github Actions](Github-Actions) |
| Mejoras en la aplicación (requerimientos nuevos y correcciones) | [Mejoras y requerimientos — Entrega 2](Mejoras-y-requerimientos-entrega-2) |
| Problemas encontrados y soluciones | [Problemas y soluciones — Entrega 2](Problemas-y-soluciones-entrega-2) |
| Evidencia | [Evidencia del trabajo — Entrega 2](Evidencia-del-trabajo-entrega-2) |

## Cápsula de video

El video de la Entrega 2 está disponible en: https://youtu.be/HmHlrf5R01I

La cápsula cubre: alcances de la herramienta, descripción del trabajo realizado, uso de
GitHub Actions y problemas encontrados con sus soluciones.
