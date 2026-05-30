# Problemas y soluciones — Entrega 2

Problemas encontrados durante la Entrega 2 y cómo se resolvieron.

## Versiones inconsistentes entre entornos

- Problema: las versiones de Node y MongoDB diferían entre el entorno local, Docker y el CI,
  lo que generaba resultados distintos según dónde se ejecutaran las pruebas.
- Solución: se consolidó el stack en Node 20 y MongoDB 7 en todos los entornos (local, Docker,
  CI y README), fijando la versión con `.nvmrc` y el campo `engines`.

## El CI ocultaba fallos de pruebas

- Problema: el job de pruebas estaba configurado con `continue-on-error`, por lo que el pipeline
  podía aparecer en verde aunque hubiera pruebas fallando.
- Solución: se quitó `continue-on-error` para que el resultado del pipeline refleje de forma
  honesta el estado real de las pruebas (rojo si algo falla).

## Base de datos en el pipeline

- Problema: existía confusión sobre qué base de datos usaban las pruebas en CI. El workflow
  declara un contenedor `mongo:7`, pero las pruebas no se conectan a él.
- Solución: se confirmó que las pruebas usan `mongodb-memory-server` (MongoDB en memoria),
  por lo que no requieren una base de datos externa. El contenedor del workflow quedó anotado
  como limpieza opcional.

## Integración y ubicación de pruebas

- Problema: al integrar las nuevas funcionalidades, algunas pruebas quedaron mal ubicadas y
  hubo errores de importación y de sensibilidad a mayúsculas en las suites.
- Solución: se reubicaron las pruebas a sus historias de usuario correspondientes y se
  corrigieron los imports y las aserciones afectadas.

## Implementación duplicada del requerimiento de cuotas

- Problema: dos integrantes del equipo implementaron en paralelo la misma tarea relacionada con
  los fondos por cuotas, lo que generó dos versiones del mismo requerimiento.
- Solución: se consolidaron ambas implementaciones tomando una como base y aplicando sobre ella
  los cambios de la otra, unificándolas en una sola versión coherente, con la meta del fondo como
  autoridad.
