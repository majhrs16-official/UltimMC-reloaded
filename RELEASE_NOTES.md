Esta entrega actualiza UltimMC sobre la base de MultiMC `develop` (`b56ab2eb`, 2026-11-19).

## Cambios realizados en esta actualización

- Integración de la base actualizada de MultiMC.
- Adaptación del código de UltimMC al nuevo gestor de cuentas, perfiles y skins.
- Conservación de las funciones originales de UltimMC: cuentas locales/offline, Ely.by, Mojang/Yggdrasil, Authlib Injector y la API key MSA.
- Adaptación del diálogo de cuentas al nuevo `AccountsDialog`, con botones para añadir cuentas locales y de Ely.by.
- Corrección de los textos de los botones **Add Local Account** y **Add Ely.by Account**.
- Actualización del empaquetado y de la marca al sistema `branding/` de MultiMC.

Las funciones heredadas de UltimMC se mantienen; su autoría corresponde al proyecto UltimMC original.

## Plataformas

### Linux x64

Requiere Qt 5.15 instalado en el sistema. Descomprime `UltimMC-linux-x64.zip` y ejecuta:

```bash
UltimMC/MultiMC
```

### Windows x86

Incluye las DLL de Qt; no requiere instalar Qt. Descomprime `UltimMC-windows-x86.zip` y ejecuta:

```text
UltimMC\MultiMC.exe
```

En ambas plataformas es necesario tener Java instalado para ejecutar Minecraft.

## Compilación

| Plataforma | Compilador | Qt | Pruebas |
|---|---|---|---|
| Linux x64 | GCC 12.2.0 | 5.15.8 | 32/32 CTest |
| Windows x86 | MinGW GCC 4.9.2 | 5.6.3 | CTest correcto |

## Nota

UltimMC es un fork no oficial de MultiMC. No contactes a los desarrolladores de MultiMC por problemas derivados de este fork.
