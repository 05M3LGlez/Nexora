# Nexora

Proyecto **NEXORA PrismasCars Edition** para Windows.

## Descargar e instalar

Los instaladores oficiales se publican en [GitHub Releases](https://github.com/05M3LGlez/Nexora/releases).

- **Setup (.exe):** instalador de Windows. Permite elegir la carpeta de instalación y crea accesos directos.
- **Portable (.exe):** ejecuta la aplicación sin instalarla.

Las compilaciones se generan para Windows x64 mediante GitHub Actions. Cada publicación incluye ambos ejecutables cuando la compilación termina correctamente.

## Compilar desde el repositorio

1. Abre la pestaña **Actions**.
2. Selecciona **Build NEXORA for Windows**.
3. Pulsa **Run workflow** para iniciar una compilación manual.
4. Al terminar, descarga el artefacto `NEXORA-Windows` desde la ejecución.

Al subir cambios al ZIP fuente o al flujo de compilación en la rama `main`, GitHub Actions ejecuta automáticamente las pruebas, construye los ejecutables y publica los archivos en **Releases**.

## Código fuente

El paquete fuente de Windows se encuentra en:

`NEXORA-PrismasCars-Windows-2.0.1-GitHub-Actions.zip`
