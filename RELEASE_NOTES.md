# UltimMC 5.0.0

Fecha de publicación: 2026-12-04  
Rama: `develop`  
Base upstream: MultiMC `develop` (`b56ab2eb`, 2026-11-19)

## Requisitos

- **Linux x86_64:** Qt 5.15 instalado en el sistema (la distribución usa el layout `lin-nodeps`).
- **Windows x86 (32 bits):** no requiere instalar Qt; el ZIP incluye las DLL necesarias.
- Java instalado para ejecutar Minecraft. El lanzador detecta y permite elegir entre las instalaciones de Java disponibles.

## Instalación

### Linux x64

1. Descarga `UltimMC-linux-x64.zip`.
2. Descomprímelo en la carpeta que prefieras. Se creará una carpeta `UltimMC`.
3. Entra en la carpeta y ejecuta el lanzador:

   ```bash
   cd UltimMC
   ./MultiMC
   ```

   El script inicia `bin/MultiMC` con las rutas y bibliotecas incluidas en la distribución.

### Windows x86

1. Descarga `UltimMC-windows-x86.zip`.
2. Descomprímelo en la carpeta que prefieras. Se creará una carpeta `UltimMC`.
3. Ejecuta `UltimMC\MultiMC.exe`.

## Cambios de este fork

- Soporte de cuentas locales/offline con nombre de jugador personalizado.
- Soporte de autenticación mediante Ely.by, incluyendo obtención del perfil.
- Soporte del flujo legacy Mojang/Yggdrasil junto con Microsoft MSA.
- Integración de Authlib Injector para servidores que lo requieren.
- Uso de la API key MSA propia de UltimMC.
- Nuevo gestor de cuentas basado en el de MultiMC, con botones para añadir cuentas locales y de Ely.by.
- Corrección de los textos de los botones **Add Local Account** y **Add Ely.by Account** en el gestor de cuentas.

## Cambios heredados de MultiMC incluidos en esta versión

- Nuevo gestor de cuentas, perfiles y editor de skins/capas.
- Rediseño del sistema de iconos de instancias y recursos gráficos.
- Editor de temas, temas personalizados, modo oscuro y color de acento del sistema.
- Nuevo sistema de actualizaciones v2, con verificación de firmas y mirrors de descarga.
- Mejoras de red: mirrors, límites de descarga, timeouts y validación de tamaño.
- Corrección de la vulnerabilidad Base64 que afecta a Java 9+ (CVE-2026-114938).
- Correcciones de estabilidad, interfaz, diálogos, registros y empaquetado.

## Compilación de esta entrega

### Linux x64

- Compilador: GCC 12.2.0.
- CMake: 3.25.1, Ninja.
- Qt: 5.15.8.
- JDK usado para generar los JAR internos: OpenJDK 8 (el código Java declara compatibilidad con Java 7).
- Pruebas: 32/32 pruebas de CTest aprobadas.

### Windows x86

- Compilador: MinGW GCC 4.9.2 (32 bits).
- CMake: 3.30.4.
- Qt: 5.6.3 (MinGW 32 bits).
- JDK usado para generar los JAR internos: OpenJDK 8.
- Pruebas: suite de CTest aprobada en GitHub Actions.

## Archivos

- `UltimMC-linux-x64.zip`: distribución Linux x64.
- `UltimMC-linux-x64.zip.sha256`: suma de verificación SHA-256 del ZIP de Linux.
- `UltimMC-windows-x86.zip`: distribución Windows x86 (32 bits).
- `UltimMC-windows-x86.zip.sha256`: suma de verificación SHA-256 del ZIP de Windows.

## Nota

UltimMC es un fork no oficial de MultiMC. No contactes a los desarrolladores de MultiMC por problemas derivados de este fork.
