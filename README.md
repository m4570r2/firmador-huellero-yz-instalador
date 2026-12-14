# Firmador Huellero YZ — Instalador remoto

Instalador y actualizador oficial para Windows. El código fuente y los paquetes de distribución permanecen en el repositorio privado `m4570r2/firmador-huellero-yz`. No se publican claves ni credenciales.

## Instalar o actualizar

Requisitos: Windows PowerShell 5.1, conexión a Internet y una cuenta GitHub autorizada. El script intenta instalar GitHub CLI con WinGet si falta. Cierre el firmador antes de continuar. Revise el script antes de ejecutarlo.

```powershell
irm https://raw.githubusercontent.com/m4570r2/firmador-huellero-yz-instalador/main/instalar.ps1 | iex
```

Consulta la última Release estable, descarga `Firmador_Huellero_YZ.zip` y `SHA256.txt`, verifica SHA256 y ejecuta `INSTALAR_FIRMADOR.ps1`. Mantiene las claves existentes y las carpetas de trabajo durante la instalación. No genera claves.

SHA256 comprueba integridad, no reemplaza una firma independiente. Ejecute únicamente código remoto de confianza. Para nuevas versiones publique una Release estable con esos mismos nombres de archivos.
