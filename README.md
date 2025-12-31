# IPD Proyecto Final - 100% Completado
[![Dashboard K8s](screenshot-dashboard.jpg)](screenshot-dashboard.jpg)

## Resultados:
- OBJ1: 5 pods paralelos ✓
- OBJ2: Common Crawl pipeline ✓  
- OBJ3: Docker→K8s orquestado ✓
- OBJ4: Logs pipeline paralelo ✓
- OBJ5: Escalabilidad 10 réplicas ✓

## Demo:
```bash
kubectl apply -f k8s/ingesta-job.yaml
kubectl get pods -w
kubectl logs -l job-name=ipd-warc-ingesta
```
