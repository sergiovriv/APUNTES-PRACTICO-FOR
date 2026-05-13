
Verificar la integridad de la evidencia.

**En PowerShell:**

```powershell
Get-FileHash -Algorithm SHA256 "C:\ruta\mem.raw"
```

**En CMD (con certutil):**

```cmd
certutil -hashfile "C:\ruta\mem.raw" SHA256
```