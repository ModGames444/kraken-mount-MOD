# Kraken Mount 0.5.0-abyss — fork de modgames44

Fork de [quer3q/kraken-mount](https://github.com/quer3q/kraken-mount) con interfaz **The Abyss**, telemetría en vivo y **ampr-emu-ng 0.5.7** empaquetado. Esta versión está basada en upstream **0.5.0**, así que incluye todo lo nuevo del proyecto original hasta esa versión, **incluido el control de ventilador**.

---

## Novedades de este fork

- **Interfaz The Abyss** — tema oceánico propio del Kraken (teal bioluminiscente + azul mar, fondo abisal y burbujas).
  - **Dashboard** (vista por defecto): resumen del sistema con estado de la consola, almacenamiento, biblioteca montada y motor AMPR.
  - **Diagnostics**: sónar de CPU/RAM en vivo, dona de almacenamiento, bitácora y fallos del casco. Solo lectura.
- **Telemetría** (`/api/telemetry`): lecturas de CPU, RAM y uptime del payload vía `sysctl`. Inspirado en el monitor de TITAN-CORE, con estilo propio.
- **ampr-emu-ng 0.5.7 empaquetado**: motor AMPR con el LZ4 rápido (`AMPR_LZ4_FAST`) sobre la base de quer3q 0.5.1.

## Novedades heredadas de upstream 0.5.0

- **Instalacion fake de juegos PS4** (`ps4fake`, port de ps4mount de gasb07): un `.pkg` base fake-firmado de PS4 recibe los archivos de una instalacion real, con nullfs sobre `/user/app/<TID>`; el sistema monta el PFS al lanzar. Probado en consola (FW 13.60) con un juego; borrado/movido aun sin probar.
- Nueva accion de **desinstalar** (`/api/uninstall/`).
- Mejoras en `kraken-mount-pkg`, scan, install, register y cache.
- **ampr empaquetado por upstream subio a 0.5.3** (ver nota de compilacion).


## Heredado de upstream (hasta 0.5.0)

- Relanzado robusto (sandboxes stale) y nombre de proceso `kraken-mount.elf` (0.4.5).

- **Gestor de archivos** (pestaña Files) y **apagado/reinicio de consola** (nuevos en 0.4.4).

- **Control de ventilador** (pestaña Fan): temperatura objetivo de `/dev/icc_fan` con lecturas SoC/CPU/M.2, target global o por juego. (Integrado con el tema The Abyss.)
- Instalador nativo de PKG (`/api/install`) con destino interno o externo.
- Montaje de imágenes de disco (`.img` / LVD) y liberación del contenedor `.ffpfsc` cuando su imagen interna no monta.
- Backports y gestión de apps ocultas.
- Auto-actualización del payload y relanzado de apps instaladas.
- Manejo de crashes y QR de acceso desde el teléfono.

---

## Formatos que monta

**Juegos (igual que ShadowMount+):** archivos `.pkg` y **carpetas de juego**, mediante inyección de fakelib + motor AMPR, con registro del icono en el menú principal.

**Imágenes de disco (vía LVD + driver de FS del kernel):**

| Extensión | Sistema de archivos |
|-----------|---------------------|
| `.exfat`  | exFAT               |
| `.ffpkg`  | UFS2                |
| `.ffpfs`  | PFS                 |
| `.ffpfsc` | PFS comprimido (zstd) |

> **zstd** no es un formato montable por sí solo: es la compresión interna de los contenedores `.ffpfsc` (que se descomprimen al vuelo) y de las cachés de AMPR que genera Kraken.

---

## Instalación

1. Descarga `kraken-mount.elf` de esta release.
2. Envíalo al payload loader de tu PS5.
3. Abre la interfaz web desde el navegador o el teléfono (la IP y el QR aparecen en pantalla).
4. Copia tus `.pkg` o carpetas de juego a `/data/homebrew` (o `homebrew` en un USB) y pulsa **Rescan**. El icono aparece en el menú principal cuando se detecta y registra el contenido.

> El motor AMPR (`libSceAmpr.sprx` 0.5.7) va incrustado en el ELF; no hay que instalarlo aparte.
>
> Nota: upstream 0.5.0 empaqueta ampr **0.5.3**. Nuestro 0.5.7 se basa en quer3q 0.5.1 + LZ4 rapido; si quieres incorporar las mejoras de 0.5.2/0.5.3, habria que recompilar ampr sobre esa base (es un update aparte de ampr-emu-ng).

## Compatibilidad

- Mismo contrato con ampr que las versiones previas (pack AMPR v3, `kraken.image`, inyección de fakelib): no requiere cambios en ampr-emu-ng.
- **No convive con ShadowMount+**: ambos usan los mismos puntos de montaje (`/system_ex/app/<TID>`) y la misma base de registro. Kraken espera a que ShadowMount+ se cierre antes de continuar.

## Para quienes compilan

- Toolchain: compatible con **rustc 1.99** (el `rust-version` de `ps5-dump-forge` se baja de 1.100 a 1.99 en el script de build, sin tocar tu toolchain).
- `blake3` se fuerza a su implementación **100 % Rust** (`features = ["pure"]`) para evitar el backend en C/ensamblador, que el compilador de PS5 rechaza.
- `ps5-dump-forge` y los shims de C no cambiaron respecto a versiones previas, así que el proceso de compilación es el mismo (sin tocar tu `compilar_kraken_wsl.sh`).

---

## Créditos

- [quer3q/kraken-mount](https://github.com/quer3q/kraken-mount) — proyecto base.
- TITAN-CORE (devchmod) — inspiración para el monitor de telemetría.
- Interfaz The Abyss, telemetría y empaquetado de ampr 0.5.7 — modgames44.
