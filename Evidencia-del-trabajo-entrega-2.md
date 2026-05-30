# Evidencia del trabajo — Entrega 2

Evidencia del funcionamiento del pipeline de CI/CD y sus integraciones.

## Panel de GitHub Actions

El historial de ejecuciones del pipeline (estado de cada push y pull request, logs y duración de
cada etapa) está disponible en el panel de Actions del repositorio:

https://github.com/VaquitaApp/VaquitaApp/actions

## Notificaciones en Slack (#git-ci)

Cada ejecución del pipeline envía una notificación al canal `#git-ci` mediante la integración
con Slack, indicando el evento (`push` / `pull_request`), el commit y el estado del pipeline.

![Notificaciones de CI/CD en el canal #git-ci de Slack](slack-git-ci-1.png)

![Historial de notificaciones del pipeline en #git-ci](slack-git-ci-2.png)

![Notificaciones del pipeline para eventos push y pull request en #git-ci](slack-git-ci-3.png)
