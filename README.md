# Control por Gestos (Web) — MediaPipe

Aplicación web que reconoce **órdenes por gestos de mano** usando la cámara de la computadora con **MediaPipe Tasks Vision (HandLandmarker)**.  
Incluye un modo de **suspender/despertar**: si no se detecta una orden válida durante algunos segundos, la app entra en *SUSPENDIDO* y se reactiva al detectar movimiento.

---

## Características principales

- ✅ Reconocimiento de mano en tiempo real con **MediaPipe HandLandmarker**
- ✅ Interfaz moderna con **Bootstrap 5** + estilo “dark glass”
- ✅ Estructura en archivos separados: **HTML / CSS / JS**
- ✅ Modo **ACTIVO / SUSPENDIDO**
  - *Auto-suspender*: si no hay orden válida por X ms
  - *Despertar*: al detectar movimiento en cámara
- ✅ Mensaje por defecto cuando no coincide: **"Orden no reconocida"**
- ✅ Uso de **Async/Await/Fetch** para descargar el modelo `.task`
- ✅ Soporte para vista de cámara **espejada** (modo selfie)

---

## Gestos soportados (versión fácil)

> Los gestos están diseñados para ser fáciles de hacer y fáciles de distinguir.

| Orden | Gesto |
|------|------|
| Avanzar | Palma abierta (5 dedos) |
| Retroceder | Puño (0 dedos) |
| Detener | OK (pulgar + índice) |
| Vuelta derecha | Índice apuntando → |
| Vuelta izquierda | Índice apuntando ← |
| 90° derecha | Pulgar apuntando → |
| 90° izquierda | Pulgar apuntando ← |
| 360° derecha | 3 dedos (índice+medio+anular) |
| 360° izquierda | 2 dedos (índice+medio) |

Si el gesto no coincide con alguno de los anteriores, se muestra:
**"Orden no reconocida"**

---

## Estructura del proyecto
/(ControlPorGestos)
│── index.html
│── styles.css
│── app.js
│── README.md

## Requisitos

- Navegador moderno (Chrome/Edge recomendado)
- Permiso de cámara habilitado
- Ejecutar en servidor local (por seguridad del navegador y WASM)

---