# Sistema de citas en línea – Clínica San Rafael (Lima, 2026)

Proyecto Final Integrador – Herramientas de Desarrollo Profesional TIC (UTP, Grupo 4).

## Estado por componente
| Componente | Estado | Ubicación |
|---|---|---|
| Asistente de citas (Gemini + Streamlit) | Implementado (prototipo) | /streamlit-asistente |
| Agente administrativo (n8n + Telegram + Sheets) | Implementado y probado (7 casos, datos ficticios) | /n8n |
| Adaptador Python con pruebas unitarias | Implementado (18 pruebas) | /adaptador-python |
| Monitoreo IoT (ESP32, MQTT) | Diseño con esquema Wokwi | /iot-diseno |
| Guía AR (ARCore) | Diseño conceptual | /docs |
| CI (GitHub Actions) | Ejecuta las pruebas unitarias | .github/workflows |

## Cómo ejecutar
1. `cp .env.example .env` y completar las claves propias.
2. `pip install -r requirements.txt`
3. `streamlit run streamlit-asistente/app.py`

## Integrantes
(Grupo 4 – nombres y códigos)

## Aviso
Todos los datos son ficticios. No usar con datos reales de pacientes.