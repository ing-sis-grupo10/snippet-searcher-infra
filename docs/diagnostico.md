# Cómo diagnosticar un problema

Los servicios mandan sus logs, métricas y trazas a New Relic. Cada servicio aparece con su ambiente, por ejemplo
`snippet-service-prod`.

## Cómo nos enteramos

| Alerta | Cuándo avisa |
|---|---|
| Sitio caído | 2 chequeos fallidos en 5 minutos. Los hace New Relic desde afuera, una vez por minuto |
| Errores del servidor | 5 o más respuestas 5xx en 5 minutos en un servicio |
| Respuestas lentas | El 5% más lento de los pedidos tarda más de 3 segundos |

El chequeo es externo porque, si se apaga la máquina entera, nada de lo que corre adentro puede avisar. Los errores
4xx no avisan: son pedidos mal hechos, no fallas nuestras.

## Seguir un pedido: el requestId
Cada pedido recibe un identificador, que viaja entre los servicios y aparece en todos los logs. También vuelve al
navegador en el header `X-Request-Id`, que se ve en la pestaña Network. Con ese valor, en New Relic:

```sql
SELECT timestamp, entity.name, level, message FROM Log
WHERE context.requestId = '<el id>' SINCE 1 day ago ORDER BY timestamp
```

Los trabajos de la cola (lint, formato y tests automáticos) no nacen de un pedido: cada uno tiene su propio
identificador.

## Pasos

1. **¿Qué falla y desde cuándo?** La alerta dice el servicio y la hora. ¿Hubo un deploy justo antes?
2. **¿Es un servicio o todos?**
   ```sql
   SELECT count(*) FROM Transaction WHERE http.statusCode >= 500 FACET appName, request.uri SINCE 1 hour ago
   ```
3. **¿Cuál es el error?** Tomar el `requestId` de un pedido que falló y ver sus logs.
4. **¿Cómo está la máquina?** Por SSH:
   ```sh
   docker stack services snippet
   docker service ps snippet_snippet-service --no-trunc
   uptime; free -h
   ```
5. **Recuperar primero, arreglar después.** Si empezó con un deploy, volver atrás con
   `docker service rollback <servicio>`.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `502` en `/api` | Snippet Service no está arriba | Ver sus réplicas y por qué se reinicia |
| `503` con "El servicio de ... no está disponible" | Falla el servicio que nombra el mensaje | Mirar ese servicio, no Snippet Service |
| Snippets que quedan en `PENDING` | Redis o el servicio de lenguaje están caídos | Los trabajos siguen solos cuando vuelven |
| `unhealthy` y `load average` muy por encima de 2 | Arrancaron demasiados servicios a la vez | Apagar algunos con `docker service scale` y prenderlos de a uno |
| No responde nada, ni la página | La máquina está apagada | Prenderla desde Azure; los servicios arrancan solos |

## Caso real: la caída de dev del 15/12
- **Cómo nos enteramos:** el deploy informó que volvía atrás y llegó el mail de *Sitio caído*. La API respondía `502`.
- **Diagnóstico:** `docker service ps` mostraba contenedores muertos por `unhealthy`. La memoria alcanzaba, pero el
  `load average` era 21 en una máquina de 2 núcleos.
- **Causa:** se desplegaron tres servicios a la vez. Ninguno llegaba a responder en el tiempo permitido, Docker los
  mataba y volvían a arrancar todos juntos.
- **Recuperación:** se apagaron dos servicios con `docker service scale` y se prendieron de a uno. No se perdieron
  datos.
- **Para que no se repita:** más tiempo de arranque (`start_period`) y deploys de a un servicio.
