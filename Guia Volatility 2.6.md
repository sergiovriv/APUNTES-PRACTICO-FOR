
## Usar e importar perfiles

Un perfil no es más que la definición de las estructuras de memoria de un SO concreto. Primero hemos de ver cuál es el perfil que requiere nuestra imagen.raw. Esto se hace con el comando:

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" imageinfo
```

Para listar todos los perfiles disponibles:

```powershell
.\volatility_2.6_win64_standalone.exe --info | findstr Profile
```

---

## Añadir plugins

La edición standalone nos trae todos los plugins standard, pero si se necesita añadir alguno más se añade con el parámetro `--plugins=C:\rutacarpetaplugins`

---

## Comandos Volatility 2

---

### IMAGEINFO

Analiza el dump de memoria y nos sugiere perfiles a usar, suele ser el primer comando que ejecutamos, deberíamos apuntar el resultado en un copypaste.

El comando nos devuelve exactamente:

- Perfiles sugeridos
- Arquitectura (x86/x64)
- Dirección DTB y KDBG
- Número de procesadores
- Fecha y hora del volcado

```powershell
.\volatility_2.6_win64_standalone.exe -f "C:\evidencia\imagen.raw" imageinfo
```

> [!tip] Si imageinfo nos da varios perfiles lo mejor es pillar el primero de la lista.

---

### PSLIST

Recorre la lista de procesos y muestra todos los procesos activos que estaban en memoria.

- Nombre del proceso, PID, PPID (proceso padre)
- Número de hilos (Thds) y handles (Hnds)
- Sesión, si es Wow64 (32 bits en SO 64 bits)
- Fecha de inicio y de finalización

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 pslist
```

---

### PSTREE

Hace lo mismo que PSLIST pero con la jerarquía visible, para ver huérfanos.

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 pstree
```

---

### PSSCAN

Lo mismo que pslist pero incluye procesos que se han desvinculado de la lista.

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 psscan
```

---

### CMDLINE

Nos dice los argumentos con los que se lanzó cada proceso, útil para ver aplicaciones, rutas o maliciosos.

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 cmdline
```

---

### CMDSCAN

Nos da el histórico de comandos ejecutados para ver los comandos que se escribieron en cmd.exe si los hubiera.

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 cmdscan
```

---

### CONSOLES

Similar a cmdscan pero más completo ya que extrae tanto los comandos introducidos como el output que devolvieron.

- Comandos ejecutados
- Output visible en la consola
- Título de la ventana, posición en pantalla
- Historial de entrada y salida

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 consoles
```

---

### NETSCAN

Escanea la memoria buscando estructuras de red para detectar conexiones TCP/UDP activas y puertos en escucha.

- Protocolo (TCPv4, TCPv6, UDPv4, UDPv6)
- Dirección y puerto local
- Dirección y puerto remoto
- Estado de la conexión (LISTENING, ESTABLISHED, CLOSED, CLOSE_WAIT...)
- PID y nombre del proceso propietario
- Fecha de creación

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 netscan
```

Filtrar solo conexiones establecidas:

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 netscan | findstr ESTABLISHED
```

Filtrar solo puertos en escucha:

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 netscan | findstr LISTENING
```

---

### FILESCAN

Escanea la memoria buscando objetos FILE_OBJECT para listar todos los ficheros que estaban cargados o referenciados en memoria.

- Offset físico del objeto en memoria
- Número de punteros y handles
- Permisos de acceso (R=Read, W=Write, D=Delete)
- Ruta completa del fichero

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 filescan
```

---

### DUMPFILES — Extraer ficheros

Extraer un fichero concreto por offset:

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 dumpfiles -Q 0x000000003fa3ebc0 --dump-dir="C:\evidencia\dumps"
```

Extraer ficheros de un proceso por PID:

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 dumpfiles -p 2424 --dump-dir="C:\evidencia\dumps"
```

Extraer todos los ficheros:

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 dumpfiles --dump-dir="C:\evidencia\dumps"
```

---

### PROCDUMP

Extrae el .exe de un proceso específico de la memoria y lo guarda en disco.

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 procdump -p 2424 --dump-dir="C:\evidencia\dumps"
```

---

### HASHDUMP

Extrae los hashes LM y NTLM de las cuentas de usuario locales desde los hives SAM y SYSTEM cargados en memoria.

- Nombre de usuario
- RID (identificador relativo)
- Hash LM (normalmente vacío en sistemas modernos)
- Hash NTLM

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 hashdump
```

---

### CLIPBOARD

Extrae el contenido del portapapeles.

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 clipboard
```

---

### MALFIND

Busca regiones de memoria sospechosas.

- PID y nombre del proceso afectado
- Dirección de la región sospechosa
- VAD tags y protección de memoria
- Hexdump y desensamblado del código encontrado

```powershell
.\volatility_2.6_win64_standalone.exe -f "imagen.raw" --profile=Win7SP1x64 malfind --dump-dir="C:\evidencia\malfind"
```