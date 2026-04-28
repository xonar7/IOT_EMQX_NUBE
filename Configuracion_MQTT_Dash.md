# 📱 Configuración de MQTT Dash para Temperaturas

Este documento explica cómo configurar la aplicación **MQTT Dash** en tu dispositivo móvil para extraer y visualizar correctamente las temperaturas de los dos sensores DS18B20 que envía tu ESP32.

## 📦 Entendiendo el Formato de los Datos

Tu ESP32 agrupa las lecturas de los dos sensores y las envía juntas en un único mensaje (payload) bajo el formato **JSON**. 

Cuando el ESP32 publica en el topic `test/temperaturas`, el mensaje se ve así:
```json
{"sensor1":24.0,"sensor2":24.1}
```

Como MQTT Dash espera por defecto un valor numérico simple (por ejemplo `24.0`), necesitamos decirle exactamente qué parte de ese texto JSON debe extraer. Para ello, utilizamos **JSON Path**.

## 🔑 ¿Qué es JSON Path?
Es una forma de "navegar" dentro del JSON para sacar un dato específico.
- El símbolo `$` representa la raíz (el inicio) del JSON.
- `.sensor1` o `.sensor2` indica la propiedad exacta que queremos leer.

| Tu Payload JSON | JSON Path | Resultado Extraído |
| :--- | :--- | :--- |
| `{"sensor1":24.0,"sensor2":24.1}` | `$.sensor1` | **24.0** |
| `{"sensor1":24.0,"sensor2":24.1}` | `$.sensor2` | **24.1** |

---

## 🛠️ Configuración Paso a Paso en MQTT Dash

Necesitas crear **dos métricas (widgets)** separadas en tu panel, una para cada sensor. Al configurar cada widget (tipo *Text/Log* o *Range/Progress*), busca el campo que dice:
> `"Extract from JSON path (if payload is in JSON format), e.g.: $.level.value"`

En el cuadro de texto vacío que está justo debajo, ingresa la ruta correspondiente.

### 🌡️ Métrica 1 — Sensor 1
Configura los campos de la siguiente manera:

| Campo | Valor |
| :--- | :--- |
| **Name** | Temperatura Sensor 1 |
| **Topic (sub)** | `test/temperaturas` |
| **Extract from JSON path** | `$.sensor1` |
| **Min** | `0.0` |
| **Max** | `40.0` |
| **Precision** | `1` |
| **Enable publishing** | ❌ **Desactivar** (es solo lectura) |

### 🌡️ Métrica 2 — Sensor 2
Crea un segundo widget y configúralo así:

| Campo | Valor |
| :--- | :--- |
| **Name** | Temperatura Sensor 2 |
| **Topic (sub)** | `test/temperaturas` |
| **Extract from JSON path** | `$.sensor2` |
| **Min** | `0.0` |
| **Max** | `40.0` |
| **Precision** | `1` |
| **Enable publishing** | ❌ **Desactivar** (es solo lectura) |

---

> [!WARNING]
> ## ⚠️ Importante: Desactiva "Enable publishing"
> 
> Es **CRUCIAL** que desactives la casilla **Enable publishing** en ambos widgets de temperatura. 
> 
> **¿Por qué?**
> Las temperaturas son datos de **solo lectura** (el ESP32 las genera, el celular solo las muestra). Si dejas esta opción activa, al tocar accidentalmente el control en el dashboard, tu celular enviará un número al topic `test/temperaturas`, corrompiendo la lectura real que viene del ESP32 y causando comportamientos inesperados.
