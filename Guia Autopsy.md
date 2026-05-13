# Ingest Modules

Módulos que se ejecutan cuando añadimos una fuente de datos a un caso. Cada módulo analiza la evidencia buscando un tipo de información concreto.

> Cuidado con la reejecución Se ejecutan sobre el estado actual de las evidencias, importa el orden de ejecución y hay riesgo de duplicar artefactos.

---

## Actividad y Evidencia del Usuario

### Recent Activity `ligero`

Extrae la actividad reciente del usuario: historial de navegación, descargas, cookies, programas instalados, dispositivos USB conectados, información del SO, etc.

Resultados en **Data Artifacts**.

### Keyword Search `intermedio`

Buscar palabras clave en los archivos y artefactos indexados. Además de buscar texto literal, detecta automáticamente "tipos de información" como direcciones IP, URLs, emails y números de teléfono.

Resultados en **Analysis Results → Keyword Hits**.

### Email Parser `ligero`

Procesa correos electrónicos de diversos formatos: MBOX, EML, PST. Extrae remitentes, destinatarios, asuntos, cuerpo del mensaje y adjuntos.

Resultados en **Data Artifacts**.

### Plaso `pesado`

Procesa logs del sistema y reconstruye la cronología de eventos y genera una línea temporal detallada.

Resultados en **Timeline**.

## Verificación de Integridad y Validación

### File Type Identification `ligero`

Determina el tipo real de cada archivo basándose en su estructura interna (magic bytes), no en la extensión. Así sabe si un .jpg es realmente un JPEG o si alguien le cambió la extensión para ocultarlo.

Resultados en **File Views → File Types → By MIME Type**.

### Extension Mismatch Detector `ligero`

Detecta archivos donde la extensión no coincide con el tipo real del archivo y así detectar ficheros ocultos o intentos de evasión.

Depende de **File Type Identification**.

Resultados en **Analysis Results → Extension Mismatch Detected**.

### Hash Lookup `intermedio`

Calcula el hash MD5 de cada archivo y lo compara con bases de datos de hashes conocidos. Sirve para descartar archivos del sistema conocidos y para detectar ficheros maliciosos.

Se marca cada fichero como "Known" o "Known Bad".

> [!tip] Necesita configuración previa en Tools → Options → Hash Sets.

### Data Source Integrity `ligero`

Verifica la integridad de la imagen forense comparando los hashes calculados con los que se proporcionaron al añadir la fuente de datos.

---

## Análisis Especializado de Contenidos y Dispositivos

### Picture Analyzer `ligero`

Analiza imágenes extrayendo metadatos EXIF: coordenadas GPS, modelo de cámara, fecha de captura, etc.

Resultados en **Analysis Results → EXIF Metadata** y en **Geolocation**.

### GPX Parser `ligero`

Extrae y analiza datos de geolocalización de archivos GPX (formato de intercambio GPS). Muestra rutas y waypoints.

Resultados en **Geolocation**.

### Android Analyzer (aLEAPP) `intermedio`

Usa la herramienta aLEAPP para analizar en profundidad datos forenses de dispositivos Android: apps, mensajes, historial, etc.

### Android Analyzer (general) `intermedio`

Analiza sistemas y aplicaciones de terceros en dispositivos Android. Es el módulo genérico de Android, separado del aLEAPP.

### iOS Analyzer (iLEAPP) `intermedio`

Usa iLEAPP para analizar dispositivos iOS (iPhone, iPad): mensajes, fotos, historial de ubicaciones, apps, etc.

### DJI Drone Analyzer `ligero`

Extrae y analiza datos forenses de drones DJI: registros de vuelo, telemetría, coordenadas GPS de rutas.

Resultados en **Data Artifacts** y **Geolocation**.

---

## Extracción y Recuperación de Archivos

### Embedded File Extractor `intermedio`

Extrae archivos incrustados dentro de otros documentos: imágenes dentro de .docx, ficheros dentro de .zip, .rar, etc. Los archivos extraídos se añaden al caso y quedan disponibles para el resto de módulos.

Los ficheros extraídos aparecen en el árbol de directorios junto al archivo contenedor.
### PhotoRec Carver `muy pesado`

Recupera archivos eliminados del espacio sin asignar del disco mediante técnicas de carving. Busca cabeceras de ficheros conocidos (JPEG, PDF, ZIP...) en el espacio no asignado y reconstruye los archivos.

Los ficheros recuperados aparecen en **$CarvedFiles** dentro del árbol de directorios.

> [!warning] Si PhotoRec recupera malware del espacio sin asignar, el antivirus puede saltar.

### Virtual Machine Extractor `intermedio-pesado`

Detecta y extrae archivos pertenecientes a máquinas virtuales (.vmdk, .vhd) y los añade como fuente de datos adicional al caso.

---

## Detección y Análisis de Amenazas

### Encryption Detection `ligero`

Detecta la presencia de archivos cifrados analizando su entropía. Los archivos cifrados tienen una entropía muy alta (cercana a aleatoria).

Resultados en **Analysis Results → Encryption Suspected**.

### Interesting Files Identifier `ligero`

Señala archivos relevantes basados en reglas predefinidas: almacenamiento Cloud (Dropbox, OneDrive), wallets de criptomonedas, programas de cifrado y privacidad (TrueCrypt, VeraCrypt, Tor).

Resultados en **Analysis Results → Interesting Items**.

### YARA Analyzer `intermedio-pesado`

Usa reglas YARA para detectar archivos sospechosos y malware. Necesita que le configures los ficheros de reglas YARA previamente.
### Cyber Triage Malware Scanner `intermedio`

Escanea en busca de malware usando el servicio online CyberTriage.com. Requiere licencia.

