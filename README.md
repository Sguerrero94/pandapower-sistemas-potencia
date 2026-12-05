# Análisis de sistemas de potencia con Python y pandapower

Estudios de sistemas de potencia con [pandapower](https://www.pandapower.org/), NumPy y Matplotlib.

| Carpeta | Estudio |
|---|---|
| [01-flujo-de-carga-9-nodos](simulaciones/01-flujo-de-carga-9-nodos) | Flujo de carga: sistema IEEE de 9 nodos |
| [02-control-de-tension](simulaciones/02-control-de-tension) | Control de tensión y flujo de potencia |
| [03-redes-radiales-desbalanceadas](simulaciones/03-redes-radiales-desbalanceadas) | Redes radiales desbalanceadas |
| [04-reconfiguracion-y-restauracion](simulaciones/04-reconfiguracion-y-restauracion) | Reconfiguración y restauración en distribución |
| [05-cortocircuito](simulaciones/05-cortocircuito) | Análisis de cortocircuito |
| [06-reles-de-distancia](simulaciones/06-reles-de-distancia) | Coordinación de relés de distancia |
| [07-reles-de-sobrecorriente](simulaciones/07-reles-de-sobrecorriente) | Coordinación de relés de sobrecorriente |
| [08-armonicos](simulaciones/08-armonicos) | Análisis de armónicos |

## Cómo ejecutarlo

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
```

Abre cualquier notebook y elige el kernel `.venv`.

## Alcance y fuentes

- Los sistemas de prueba y los valores marcados como *referencia* provienen de ejercicios de laboratorio universitario
  resueltos en DIgSILENT PowerFactory, incluidos resultados obtenidos por otras personas.
- Los parámetros que no estaban disponibles se ajustaron a esos valores y se señalan en cada notebook; en esos casos la
  coincidencia no es una validación independiente.
- Varios estudios (desbalanceado, fallas asimétricas, protecciones y armónicos) usan modelos propios en Python.
- El código se desarrolló y verificó con apoyo de un asistente de IA.
- Es material de aprendizaje; no sustituye un estudio de ingeniería.
