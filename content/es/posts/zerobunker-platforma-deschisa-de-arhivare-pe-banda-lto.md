---
title: "ZeroBunker: he creado una plataforma abierta de archivado en cinta LTO"
date: 2026-12-21T13:55:00+02:00
image: '/images/zerobunker-app.png'
tags: ['zerobunker', 'lto', 'backup', 'open-source']
---

He creado [ZeroBunker](https://zerobunker.eu), una plataforma de código abierto donde **cualquiera que tenga equipo LTO puede convertirse en proveedor de archivado a largo plazo**, con los precios que él mismo decida.

## De dónde surgió

Nació de una necesidad mía. Trabajo con inteligencia artificial y acumulo muchos datos: conjuntos de entrenamiento, modelos, archivos que no abro durante meses, pero que no me puedo permitir perder.

El almacenamiento en la nube se paga cada mes, para siempre, y todos los datos están en manos de una sola empresa. **Yo quería lo contrario: pagar una vez y tener los datos en varios sitios, con personas distintas.**

La cinta LTO está pensada para eso. El cartucho se escribe una vez y se queda en una estantería, desconectado de cualquier red. No consume corriente y no se puede atacar a distancia.

## Qué es ZeroBunker

ZeroBunker no es una empresa de almacenamiento. Es software de código abierto (licencia AGPL-3.0) y un directorio público de proveedores independientes.

Cada proveedor tiene su equipo, su país, sus precios y sus cuentas de cobro. La plataforma no posee cartuchos, no recibe dinero y no cobra comisión.

Los archivos se cifran en tu ordenador, en la aplicación de escritorio, antes de salir. **Ni el proveedor ni la plataforma pueden leerlos.** La contraseña de la bóveda y el código de archivo se quedan solo contigo. Si los pierdes, nadie te los puede recuperar.

Pagas al inicio, directamente al proveedor: la subida temporal de datos y el archivado. Mientras los datos están en la cinta no pagas nada. Solo pagas si necesitas recuperarlos.

## Cualquiera con equipo LTO puede ser proveedor

Si tienes una unidad LTO y un lugar donde guardar los cartuchos fuera de línea, puedes solicitarlo. También necesitas un almacenamiento compatible con S3 para la subida temporal y una forma de cobro: una cuenta de Stripe para tarjeta o una cartera de Bitcoin.

**Los precios los decides tú.** La plataforma no impone ninguna tarifa. El dinero llega directamente a tu cuenta.

Cada solicitud se verifica y se aprueba antes de aparecer en el directorio. Tras la aprobación, el proveedor confirma cada mes que tiene todos los cartuchos. Quien no confirma sale de la lista, y los incidentes quedan en su historial público, que no puede borrar.

El directorio acaba de abrirse y todavía no tiene proveedores aprobados. Si tienes el equipo, puedes ser de los primeros.

## Mi regla: los datos en tres sitios

Los datos que importan deben estar en tres sitios, no en uno solo.

1. **Primera copia en un proveedor de ZeroBunker.**
2. **Segunda copia en otro proveedor de ZeroBunker**, preferiblemente de otro país. La aplicación te deja elegir hasta tres proveedores y cada uno guarda una copia completa.
3. **Tercera copia en tu casa.** Pídele al proveedor que te envíe a domicilio un cartucho LTO con tu archivo. Esto se acuerda directamente con él, no a través de la plataforma.

Si un proveedor desaparece, te queda el otro. Si desaparecen los dos, tienes el cartucho en el armario. **Así estás seguro de que no pierdes los datos.**

## La plataforma no ofrece ninguna garantía

Lo digo claramente: **ZeroBunker no garantiza nada.** Es una plataforma abierta para todo el mundo. La confirmación mensual es la declaración del proveedor; nadie va a contar sus cartuchos.

Lo que ofrece la plataforma es transparencia: código que puedes leer, cifrado hecho en tu equipo e historial público de cada proveedor. Por eso insisto en las tres copias. La seguridad viene de que tus datos están en varios sitios, no de una promesa.

## Dónde encontrarla

La aplicación está en [zerobunker.eu](https://zerobunker.eu), para macOS, Windows y Linux. El código está en GitHub: [la aplicación de escritorio](https://github.com/ZeroBunker/ZeroBunker) y [el servidor](https://github.com/ZeroBunker/backend).

Si tienes datos que guardar a largo plazo, echa un vistazo al proyecto. Si tienes equipo LTO, solicítalo y fija tus precios.
