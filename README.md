# Changelog - AutoCadena PRO

Todas las modificaciones notables en este proyecto serán documentadas en este archivo.

## [2.1.5] - 2026-06-30

## ✨ Novedades y Mejoras

### 📡 Decodificación y Remuestreo Dinámico de Red (Cero Distorsiones)
Hemos rediseñado el motor de streaming de red para que se sincronice en tiempo real con la tarjeta de sonido de tu computadora. 
- Anteriormente, el flujo de red estaba configurado para decodificarse a una velocidad fija, lo que provocaba aceleraciones o distorsiones de tono ("voz de ardilla") en computadoras con tarjetas configuradas a 48000 Hz o frecuencias superiores.
- Ahora, el motor de red consulta la configuración activa del sistema de sonido y le indica al decodificador (FFmpeg) procesar el flujo exactamente al mismo formato del sistema, eliminando cualquier diferencia de velocidad y garantizando un sonido 100% natural, claro y sin desfases.

### 🖥️ Interfaz de Ajustes 100% Responsiva (Laptops y Pantallas Pequeñas)
- Se ajustó el alto predeterminado de la ventana de configuración para encajar de manera óptima en pantallas de laptops y monitores con resoluciones de **1366x768** o inferiores, evitando que los botones de acción queden ocultos detrás de la barra de tareas de Windows.
- Se implementó un contenedor deslizante inteligente en el panel de opciones. Si la pantalla es pequeña, el usuario podrá deslizar las opciones verticalmente con comodidad sin que la ventana o los botones de "Guardar" y "Cancelar" se salgan del marco de la pantalla.

---

## [2.1.4] - 2026-06-29

## ✨ Novedades y Mejoras

### 🔊 Calidad de Sonido Impecable (Cero Micro-cortes)
Se elevó la prioridad del procesamiento de audio en el sistema de Windows. Ahora, cuando abras programas exigentes como navegadores de internet (Google Chrome, Firefox, etc.) o software de oficina, el sistema de audio de AutoCadena PRO no sufrirá de interrupciones, ruidos extraños o distorsiones de sonido.

### 🔌 Soporte Mejorado para WASAPI y Conexión Automática Inteligente
- **Prioridad WASAPI:** El selector de la configuración de audio ahora prioriza el sistema WASAPI por defecto para ofrecer la menor latencia y la mejor calidad posible.
- **Tolerancia y Adaptación de Tarjeta de Sonido:** El sistema ahora detecta automáticamente la tasa de sonido nativa de tu computadora (sea de 44100 Hz, 48000 Hz, etc.) y se adapta a ella al instante. Si una configuración no es soportada por la tarjeta de sonido, el programa busca una alternativa compatible en segundo plano de manera inteligente para evitar quedarse en silencio.
- **Soporte de Modo Exclusivo:** Añadida la opción para habilitar el "Modo Exclusivo" en WASAPI, ideal para emisoras de radio que dedican una tarjeta de sonido únicamente a este programa.

### 🎨 Personalización y Marca Simplificada
Hemos centralizado todos los textos, nombres, enlaces de soporte técnico y servidor web en un único lugar. Ahora es sumamente sencillo renombrar el software, cambiar los datos de la marca corporativa o apuntar a nuevos servidores web sin tener que modificar el código interno del sistema.

## 🛠️ Correcciones de Errores

- **Resolución de Conflictos Internos en Conexión Real:** Se corrigió un error interno que provocaba interrupciones en la transmisión de datos en tiempo real con la base de datos central bajo ciertas circunstancias.
- **Mejoras en Reconexiones:** Se optimizó la lógica de reconexión tras cortes de internet largos para evitar saturar tu red o generar archivos de registro gigantescos.
- **Organización de Archivos para Mayor Velocidad:** Se separaron los archivos del programa para que la versión instalada en la radio sea mucho más ligera y rápida, dejando los componentes de prueba aislados.

---

## [2.0.0] - 2026-04-28

### 🚀 Función Principal: Mensajes Presidenciales (Alocuciones)

- **Transmisión de Alocuciones Oficiales**: ¡Nueva función! Ahora el sistema permite conectar de forma automática con mensajes oficiales de interés público del Gobierno Nacional, además de las Cadenas Nacionales tradicionales.
- **Mensajes de Interés Público**: A diferencia de las Cadenas Nacionales obligatorias, el sistema ahora detecta alocuciones clasificadas por el Ministerio de Comunicación o Conatel como "mensajes oficiales de interés público".
- **Control y Flexibilidad**: Esta función es opcional. El usuario tiene la libertad de habilitar o deshabilitar la detección de Alocuciones desde el panel de Ajustes, permitiendo decidir si desea realizar la conmutación automática.
- **Ley Resorte**: Esta implementación facilita el cumplimiento de la Ley de Responsabilidad Social en Radio, Televisión y Medios Electrónicos, automatizando la difusión de mensajes del Ejecutivo Nacional cuando el prestador de servicio así lo determine.

### ✨ Novedades y Rediseño Visual

- **Estilo Gold Edition**: Hemos renovado la apariencia de la aplicación con un diseño más elegante y profesional, utilizando tonos dorados y oscuros para una experiencia premium.
- **Modos de Visualización**: Ahora puedes elegir entre Modo Claro, Modo Oscuro o dejar que la aplicación se adapte automáticamente al tema de tu Windows.
- **Nuevas Ventanas de Alerta**: Las alertas de Cadena Nacional y Mensajes Presidenciales ahora incluyen animaciones modernas y un diseño más claro para facilitar su identificación inmediata.
- **Personalización de Audios**: Se ha añadido la posibilidad de cargar tus propios archivos de sonido para el inicio y fin de las Alocuciones, permitiendo una identidad sonora única.
- **Asistente de Configuración Inteligente**: Un nuevo asistente te guiará en el primer inicio para configurar automáticamente los componentes de audio necesarios sin complicaciones técnicas.

### 🛠️ Mejoras en el Control de Radio

- **Transiciones Profesionales**: Al terminar una Alocución, el sistema reproducirá automáticamente la identificación de tu emisora antes de volver a la programación normal, asegurando una salida fluida y profesional.
- **Interfaz Adaptativa**: Los controles se ajustan a tu configuración; si usas la conexión por red, los botones manuales se ocultan para evitar errores de operación accidental.
- **Indicadores de Estado Precisos**: La pantalla principal ahora muestra con exactitud si la radio está en modo Normal, Cadena o Alocución.

### ⚙️ Estabilidad y Rendimiento

- **Respuesta Inmediata**: Se ha corregido un error que causaba demoras al encender o apagar los servicios. Ahora la respuesta del sistema es instantánea.
- **Conexión Robusta**: Hemos optimizado la comunicación con nuestros servidores para que la recepción de órdenes sea más estable y rápida, incluso en condiciones de internet inestable.
- **Menor Consumo de Recursos**: Mejoras internas para que la aplicación funcione de manera más fluida y consuma menos memoria en segundo plano.

---

## [1.2.0] - Versión Anterior

- Implementación base de monitoreo de audio.
- Integración inicial con servicios en la nube.
- Soporte básico de alertas de cadena nacional.
