# Runbook: AppDown

## Meaning
This alert fires when Prometheus cannot reach the application for 30 seconds.

## Impact
Users cannot access the application, and the monitoring target is DOWN.

## Investigation
1. Check the AppDown alert in Prometheus.
2. Check the application target:
   up{job="lab14-app"}
3. Check container status:
   docker compose ps -a
4. Read application logs:
   docker compose logs --tail=100 lab14-app
5. Test application health:
   curl http://localhost:8000/healthz

## Recovery
If the application container is stopped, start it:

    docker compose start lab14-app

If necessary, restart the service:

    docker compose restart lab14-app

Check that the application target becomes UP and the alert is resolved.

## Escalation
Contact the DevOps engineer or application owner if the service cannot be restored.
