# Resuelve C — Descargas

Este repositorio **solo distribuye las versiones compiladas** de *Resuelve C*, una
aplicación Android **offline** para resolver ejercicios de lenguaje C escritos en
español.

> El código fuente es privado. Aquí solo se publican APK firmados y sus notas.

## Descargar la última versión

**➡️ [Descargar ResuelveC-2.3-arm64.apk](https://github.com/onsi19/resuelve-c-releases/releases/download/v2.3/ResuelveC-2.3-arm64.apk)**

O entra en [Releases](https://github.com/onsi19/resuelve-c-releases/releases/latest)
para ver todas las versiones.

## Qué hace

- Genera **código C11 completo**, explicación paso a paso, pseudocódigo y errores
  comunes a partir de un enunciado en español.
- **115 plantillas** del temario (Unidades I–VII).
- **IA local opcional** (Qwen2.5-Coder 0.5B) que funciona sin conexión.
- **Verificación real de compilación** con TinyCC dentro del teléfono.
- No envía los enunciados a ningún servidor.

## Requisitos

- Android 7.0 (API 24) o superior.
- **ARM64** (arm64-v8a).
- ~2 GB de RAM libres solo si usas la IA local.

## Instalación

1. Descarga el APK.
2. Permite "instalar apps desconocidas" para el navegador o gestor de archivos.
3. Instala y abre. Las 115 plantillas funcionan sin conexión.

> Si tenías la versión **debug** anterior, desinstálala antes: está firmada con
> otra llave y Android no permite actualizar encima.

## Modelo de IA (opcional)

El modelo GGUF **no está incluido** en el APK. Puedes:

- descargarlo por WiFi desde la propia app (~491 MB, con reanudación y verificación), o
- importar un archivo `.gguf` que ya tengas en el teléfono.

## Firma e integridad

- Firmado con: `CN=Resuelve C, OU=Desarrollo, O=Raule, L=Caracas, ST=Distrito Capital, C=VE`
- SHA-256 del certificado:
  `608791A8251437A30CDDE7D70183139750A96CF1A23834690CD54F466236A0AF`
- SHA-256 del APK v2.3:
  `A6E9735FBE1EF9B97A97AB57F74EA4A573D04DCB47BBB76865BAAE836481754D`

Verificar en Windows:

```bat
certutil -hashfile ResuelveC-2.3-arm64.apk SHA256
```

## Historial

- **v2.3** — Backup sin el modelo GGUF y descarga reanudable con verificación SHA-256.
- **v2.2** — Verificación con TinyCC, modelo descargable por WiFi, 115 plantillas.
- **v2.1** — Descarga del modelo y 8 ejercicios de estructuras (OCW).
- **v2.0** — Motor híbrido: plantillas + IA local.

## Créditos y licencias

- **TinyCC**: LGPL-2.1.
- **llama.cpp**: MIT.
- **Qwen2.5-Coder 0.5B**: Apache-2.0.
