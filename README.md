# alertron-tts
Automated SIP callout orchestration with priority queues (Redis Streams), real-time NOC dashboard, Piper TTS synthesis, audit logging &amp; DLQ management.


# 📞 Notification Operations Console CallOUT (Alertron TTS)
**Sistema automatizado de llamadas SIP con colas de prioridad, dashboard y síntesis TTS.**

Enruta alertas por prioridad (`P1/P2/P3`) vía Redis, sintetiza mensajes TTS, gestiona sesiones SIP, y provee un panel de control para monitoreo, gestión de DLQ y pruebas manuales.

## 🏗️ Arquitectura
```
[Alert Source] → `api.py` → Redis Streams (P1/P2/P3) → `worker.py` → SIP Gateway
                                 ↓
                          `dashboard.py` 
```

## ✨ Características
- ✅ Enrutamiento por prioridad con deduplicación atómica y gestión de PEL
- ✅ Dashboard en tiempo real con contadores, DLQ y consola de pruebas manuales
- ✅ Pipeline TTS moderno: `resample_poly`, caché con locks, modo fonético
- ✅ Sesión SIP estable: `ctrl_tcp`, backoff con jitter, teardown seguro
- ✅ Auditoría completa (`audit`) y health checks sin exposición interna
- ✅ Despliegue listo para `systemd` 

## 🛠️ Stack Tecnológico
`Python 3.11+` • `FastAPI` • `Flask` • `redis-py` • `Baresip` • `Piper TTS` • `systemd` • `asyncio`

## 🔒 Seguridad & Privacidad
- 🔐 `DASHBOARD_PASS` es **obligatorio**
- 📦 No se incluyen credenciales SIP, claves internas ni IPs privadas
- 🔑 Secrets gestionados vía `EnvironmentFile` o HashiCorp Vault
- 🌐 Recomendado: Nginx/Caddy + TLS para los puertos expuestos
- 📜 Runbook completo en [`docs/OPS_RUNBOOK.md`]

## 📄 Licencia
MIT License. Ver [`LICENSE`](LICENSE) para detalles.
-
<img width="975" height="892" alt="AlertronTTSDashboard" src="https://github.com/user-attachments/assets/912ff763-ebe3-4fe4-98a3-87cbc7a1ed05" />
