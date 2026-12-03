# Runbook: HighErrorRate

## Meaning
This alert fires when more than 2% of requests return HTTP 5xx errors and the request rate is above 0.5 requests per second for one minute.

## Impact
Users may receive errors when trying to use the application.

## Investigation
1. Check the HighErrorRate alert in Prometheus.
2. Open the Errors — 5xx ratio panel in Grafana.
3. Check application logs:
   docker compose logs --tail=100 lab14-app
4. Search for HTTP 5xx errors in Loki:
   {service="lab14-app"} | json | status >= 500
5. Check the current error ratio:
   job:http_errors:ratio_rate1m{job="lab14-app"}

## Recovery
If the issue was caused by fault injection, disable it:

    curl -X POST "http://localhost:8000/chaos?error_rate=0"

If the issue continues, inspect the application logs and fix the underlying problem.

## Escalation
Contact the application developer or DevOps engineer if errors continue.
