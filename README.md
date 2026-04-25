# 🔍 Práctica 5 — Escáner I2C

---

## 📌 Descripción

Este programa implementa un **escáner del bus I2C** usando un microcontrolador (ESP32, Arduino, etc.).

👉 Su función es **detectar automáticamente qué dispositivos están conectados al bus I2C** y mostrar sus direcciones por el monitor serie.

Es una herramienta **básica pero imprescindible** para:
- Verificar conexiones
- Detectar direcciones reales de sensores
- Depurar errores de comunicación I2C

---

## ⚙️ Funcionamiento

El programa realiza continuamente los siguientes pasos:

1. 🔁 Recorre todas las direcciones I2C posibles (`0x01` → `0x7F`)
2. 📡 Intenta comunicarse con cada dirección
3. ✅ Si el dispositivo responde → lo detecta
4. ❌ Si no responde → pasa a la siguiente
5. 📤 Muestra los resultados por el **monitor serie**
6. ⏱️ Espera 5 segundos y repite

---

## 🧠 Concepto clave

El escaneo se basa en:

```cpp
Wire.endTransmission()
