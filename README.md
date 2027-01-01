# Director967

Cambia solo las escenas y los rótulos de OBS durante las carreras de iRacing.

## [Descargar Director967 1.5.2](https://github.com/asdmanquearphoto-cloud/Director967-descargas/raw/main/Director967.exe)

1. Guarda `Director967.exe` en una carpeta fija, por ejemplo `Documentos\Director967`.
2. Ábrelo. Si Windows muestra un aviso azul, porque el programa no está firmado: **Más información > Ejecutar de todas formas**.
3. La primera vez, un asistente prepara OBS.

Necesita Windows de 64 bits, OBS 28 o posterior e iRacing. Después se actualiza solo al abrirlo.

## Guías

- [Guía de instalación](guias/967_Guia_Instalacion_Director967_v0.7.pdf)
- [Guía rápida](guias/967_Guia_Rapida_Director967_v0.4.pdf)
- [Leyenda de mensajes](guias/967_Leyenda_Mensajes_Director967_v0.4.pdf)
- [Guía de overlays con iOverlay](guias/967_Guia_Overlays_iOverlay_v0.1.pdf)

## Enviar un error

Con una buena explicación, el error se puede repetir y arreglar. Si estás en directo, haz la captura si puedes, sigue a mano en OBS y envíalo al terminar.

1. **Haz una captura** cuando ocurra, con `Windows + Mayús + S`. Que se vea la ventana de Director967 entera, con el aviso rojo y la versión, que sale abajo en la ventana de preparación. Si el fallo se ve en OBS, haz otra de OBS. Si es un movimiento o un parpadeo, mejor un vídeo corto.
2. **Apunta la hora** y qué estabas haciendo.
3. **Intenta repetirlo** sin emitir y anota los pasos, uno por línea. Si no se repite, dilo también: es un dato útil.
4. **Busca el registro**: pulsa `Windows + R`, pega `%APPDATA%\OBS-SimRacing-Director`, pulsa Intro y abre `director.log`. Copia solo las líneas de esa hora.
5. **[Abre el formulario de errores](https://github.com/asdmanquearphoto-cloud/Director967-descargas/issues/new?template=error.yml)**, rellénalo y arrastra dentro las capturas. Hace falta una cuenta de GitHub, que es gratuita. Si no tienes, manda lo mismo a quien te pasó el programa.

**Ejemplo de pasos que ayudan**

> 1. Abro OBS y después Director967. Las dos luces están en verde.
> 2. En iRacing entra a conducir otro piloto.
> 3. Debería ponerse la escena 02, pero sigue la 03. Pasa siempre.

**Antes de enviarlo: lo que escribas lo puede ver cualquiera**

- Tapa en las capturas las direcciones del chat y de las alertas, las contraseñas y los nombres que no quieras publicar.
- No subas `director.log` entero: lleva nombres de pilotos y puede llevar tu usuario de Windows. Cámbialos en las líneas que copies, por ejemplo por «Piloto A».
- No envíes nunca el perfil de OBS, `service.json`, la colección de escenas ni la carpeta `Copias de OBS`. Pueden llevar claves con las que otra persona emitiría en tu canal.

## Cambios de cada versión

- [Versión 1.5.2](cambios/967_Cambios_Director967_v1.5.2.pdf)
- [Versión 1.5.1](cambios/967_Cambios_Director967_v1.5.1.pdf)
- [Versión 1.5](cambios/967_Cambios_Director967_v1.5.pdf)
- [Versión 1.4.0](cambios/967_Cambios_Director967_v1.4.0.pdf)
- [Versión 1.3.0](cambios/967_Cambios_Director967_v1.3.0.pdf)
- [Versión 1.2.1](cambios/967_Cambios_Director967_v1.2.1.pdf)
- [Versión 1.2.0](cambios/967_Cambios_Director967_v1.2.0.pdf)
- [Versión 1.1.2](cambios/967_Cambios_Director967_v1.1.2.pdf)
- [Versión 1.1.1](cambios/967_Cambios_Director967_v1.1.1.pdf)
- [Versión 1.1.0](cambios/967_Cambios_Director967_v1.1.0.pdf)

`Director967-1.5.2.exe` y `version.json` los usa el programa para actualizarse. No hace falta descargarlos.
