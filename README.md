# AutoCadena PRO — Releases Oficiales

Repositorio oficial de versiones compiladas, notas de lanzamiento e instaladores de **AutoCadena PRO**.

---

## 🚀 Última Versión Disponible: v2.1.7

### 📌 AutoCadena PRO v2.1.7 (10 de agosto de 2026)

> **Actualización de optimización de interfaz, secuencia de transmisión, resiliencia de red, compatibilidad de sistema, descargas seguras y administración de registros.**

#### ✨ Novedades y Mejoras Clave
- **🎙️ Secuencia Oficial Impecable en Cadena Nacional**: Transición directa al audio de la transmisión oficial con sincronización previa en segundo plano sin reproducir identificaciones intermedias antes del enlace.
- **📊 Respuesta Visual Dinámica en Medidores de Audio**: Barras de VU-Meter en tiempo real respondiendo de manera instantánea y precisa a las variaciones del volumen de transmisión.
- **🌐 Conexión Resiliente y Descargas Seguras**: Límite inteligente de 500 MB en descargas de actualización, cabeceras HTTP Client Hints estandarizadas y resiliencia de socket FFmpeg ante micro-cortes.
- **📂 Rotación Diaria de Registros por Fecha**: Rotación automática a las 00:00:00 (`autocadena.YYYY-MM-DD.log`) con historial de 30 días y purga automática.
- **⚡ Sincronización Interna y Compilación Dinámica**: Inyección dinámica de versión desde `.env` (`2.1.7`) en compilación Nuitka 4.1.3 y compatibilidad nativa con Windows 11.

---

## 📜 Historial de Versiones

### 📌 AutoCadena PRO v2.1.6 (3 de julio de 2026)
- **🚀 Tecnología de Conexión de Audio**: Modo de llamada directa por eventos con prioridad de tiempo real a nivel de proceso/hilo para evitar micro-cortes al abrir programas pesados.
- **🤫 Silencio Limpio**: Generación transparente de silencio sin ruidos rotos ni clics metálicos ante vaciado de cola por sobrecarga masiva.
- **🔄 Auto-Recuperación Inteligente**: Detección y reinicio silencioso en segundo plano de dispositivos de sonido desconectados en menos de un segundo.

### 📌 AutoCadena PRO v2.1.5
- Mejoras de estabilidad en reconexión asíncrona Realtime con Supabase.
- Sincronización thread-safe del estado local con cerrojos reentrantes.

---

*Desarrollado por **Dansware**.*
