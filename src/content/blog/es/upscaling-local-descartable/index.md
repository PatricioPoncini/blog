---
title: '¿Se puede mejorar una foto borrosa con IA? Sí, y sin subirla a ningún lado'
summary: 'Pasar fotos viejas, chicas o borrosas a HD ya no requiere un servicio online. Cómo hacerlo en tu propia Mac con SeedVR2 y un script de bash que baja el modelo, mejora la carpeta completa y borra los 7 GB al terminar. Con el antes y el después de tres fotos.'
date: '2026-12-28'
draft: false
tags:
  - AI
  - Bash
  - MacOS
  - CLI
  - DeveloperTools
---

## Contenido

- [El problema](#el-problema)
- [Qué hace upscale-once](#qué-hace-upscale-once)
- [El resultado](#el-resultado)
- [Comparar antes y después](#comparar-antes-y-después)
- [Todo en una sola carpeta](#todo-en-una-sola-carpeta)
- [Lo que no era tan simple](#lo-que-no-era-tan-simple)
- [Cuándo no borrar](#cuándo-no-borrar)
- [Límites](#límites)
- [Conclusión](#conclusión)

## El problema

Tenía fotos viejas y chicas que quería pasar a HD. Para eso hay muchos servicios online: subís la foto, esperás y bajás el resultado. Pero son fotos personales, y prefería que no salieran de mi máquina.

La alternativa es correr el modelo localmente, algo que además tenía ganas de probar. El inconveniente es el espacio: el modelo que elegí pesa unos 7 GB, y es una tarea que hago cada tanto. No quería dejar todo eso instalado para usarlo de vez en cuando.

De ahí salió [upscale-once](https://github.com/PatricioPoncini/upscale-once), un script de bash que baja el modelo, mejora una carpeta de fotos y después borra todo lo que bajó.

## Qué hace upscale-once

Se instala en tres líneas y se usa con una:

```sh
brew install uv
git clone https://github.com/PatricioPoncini/upscale-once.git
cd upscale-once
./upscale.sh ~/Desktop/fotos
```

Los resultados quedan como PNG en `~/Desktop/fotos_hd`, con prácticamente el doble de ancho y de alto (mflux redondea un poco para abajo). Los originales no se tocan.

![El flujo de upscale-once: bajar, procesar, comprobar y recién entonces borrar](/photos/upscale-once-flow.svg)

Por debajo hay dos piezas:

- **SeedVR2 3B**, un modelo de difusión para aumentar la resolución de imágenes. No estira los píxeles: genera detalle nuevo a partir de lo que ve.
- **[mflux](https://github.com/filipstrand/mflux)**, un proyecto que corre modelos de imágenes sobre MLX, el framework de Apple para sus propios chips. Es el que hace el trabajo pesado.

## El resultado

Lo probé con tres fotos chicas de dominio público. En cada comparación, arriba está la foto y abajo el detalle del recuadro amarillo. El "antes" está ampliado al mismo tamaño para poder compararlo.

**Un loro, de 400x300 a 788x592.** El borde del pico y el ojo quedan definidos, y desaparecen los bloques de la compresión JPG.

![Antes y después de la foto de un loro, con un detalle de la cabeza](/photos/upscale-once-parrot.jpg)

**Un edificio en Budapest, de 480x555 a 960x1110.** La foto se sacó con un celular en 2007. Los marcos de las ventanas y las molduras se ven mucho más nítidos.

![Antes y después de la foto de un edificio, con un detalle de la ventana](/photos/upscale-once-building.jpg)

**Una locomotora, de 314x345 a 624x684.** Es la más chica de las tres y donde más se nota el cambio: los faros, los topes y las piezas del frente pasan de manchas a formas definidas.

![Antes y después de la foto de una locomotora, con un detalle del frente](/photos/upscale-once-train.jpg)

Un detalle a tener en cuenta: como el modelo genera lo que falta, los textos muy chicos pueden cambiar, como el número de esta locomotora. Para fotos familiares, paisajes o recuerdos no es un problema, y los originales siempre quedan intactos.

## Comparar antes y después

Para ver si valió la pena no hace falta abrir los archivos de a uno. Con `--compare`, al terminar se abre una página con un control deslizante sobre cada foto:

```sh
./upscale.sh ~/Desktop/fotos --compare
```

![La página de comparación con la foto del edificio: a la izquierda el original, a la derecha el resultado](/photos/upscale-once-compare.jpg)

También tiene zoom, que es donde más se nota la diferencia. Es un HTML local que lee las fotos de tu disco, así que tampoco se sube nada. Y si la carpeta ya estaba mejorada, solo arma la página, sin bajar el modelo.

Si la carpeta es grande, conviene empezar con `--try`: mejora una sola foto, te muestra la comparación y te pregunta si seguís con el resto.

## Todo en una sola carpeta

Para poder borrar todo, primero hay que saber dónde está todo. Por defecto, cada herramienta guarda sus cosas en un lugar distinto: Hugging Face, mflux y `uv` tienen su propia caché.

Buscar el modelo en la caché global y borrarlo era una mala idea, porque otro proyecto podría estar usando esos mismos archivos. Es más simple que nunca lleguen ahí:

```sh
CACHE="$REPO/.cache"
export HF_HOME="$CACHE/huggingface"
export HF_HUB_CACHE="$HF_HOME/hub"
export MFLUX_CACHE_DIR="$CACHE/mflux"
export UV_CACHE_DIR="$CACHE/uv"
export UV_PYTHON_INSTALL_DIR="$CACHE/python"
```

Con esas variables, el modelo, los paquetes de Python y hasta el propio Python, si `uv` necesita bajarlo, terminan dentro del proyecto. La limpieza pasa a ser un `rm -rf` de una única carpeta que creó el script.

Para ejecutar mflux uso `uvx`, que corre una herramienta de Python sin instalarla de forma permanente. La versión está fijada en `mflux==0.25.0`, y eso importa por lo que viene ahora.

## Lo que no era tan simple

La primera versión mental del script eran tres líneas: bajar, procesar, borrar. Los problemas aparecieron al probarlo con carpetas de verdad y al leer el código de mflux.

### Un código de salida 0 no significa que terminó

Lo natural es confiar en el código de salida: si mflux devuelve 0, salió bien y puedo borrar el modelo. Pero mflux se detiene cuando la batería de una MacBook baja al 5%. Imprime un mensaje, deja de procesar y **termina con 0**.

Es razonable desde su punto de vista: fue una parada controlada, no un error. Para mi script sería un desastre silencioso: 40 fotos pendientes, 12 procesadas, el modelo borrado y un "listo" en pantalla.

Por eso el código de salida es solo una de las señales. Después de correr mflux, el script recorre la lista de fotos pendientes y comprueba que cada una tenga su resultado.

### Que el archivo exista no significa que esté completo

El siguiente paso obvio es mirar si existe `foto.png`. Tampoco alcanza: si el proceso se corta mientras guarda, queda un archivo a medio escribir. Existe, tiene el nombre correcto y está roto.

Por suerte, el formato PNG tiene un final reconocible. Todo PNG completo termina con un bloque llamado `IEND`, que siempre son los mismos bytes:

```sh
is_complete() {
  [ -f "$1" ] && [ "$(tail -c 8 "$1" | xxd -p)" = "49454e44ae426082" ]
}
```

Leer 8 bytes por foto es prácticamente gratis y detecta los archivos cortados. No valida la imagen entera, pero sí responde la pregunta que me interesa: ¿se terminó de guardar?

La misma función resuelve otro problema. Si cortás el proceso con `Ctrl+C`, el próximo intento saltea las fotos completas y sigue con el resto. No hay archivo de estado ni base de datos: **el estado son los propios resultados**. Es la misma idea de [idempotencia](/blog/que-es-la-idempotencia) que usamos en una API, aplicada a una carpeta.

### El misterio de `foto_foto.png`

mflux acepta varias imágenes en el mismo comando, y conviene aprovecharlo para cargar el modelo una sola vez. También permite usar `{image_name}` en la ruta de salida. Pero al combinar las dos cosas, los archivos salían como `foto_foto.png`.

La razón está en su código: cuando recibe más de una ruta, agrega `_{image_name}` al nombre de salida por su cuenta. Si ya lo habías puesto vos, aparece dos veces.

En cambio, si recibe **una sola ruta** y esa ruta es una carpeta, procesa todo lo que hay adentro sin agregar nada. Entonces el script arma una carpeta temporal con enlaces simbólicos a las fotos pendientes y le pasa esa carpeta. De paso, eso permite dejar afuera las que ya están hechas y convertir las HEIC de iPhone, un formato que mflux no toma, sin escribir nada en la carpeta original.

### Carpetas con llaves en el nombre

mflux procesa la ruta de salida con el `.format()` de Python, que interpreta todo lo que está entre llaves. Una carpeta llamada `viaje {2019}` rompe el comando, y lo hace recién cuando la primera foto ya se procesó y hay que guardarla.

Se arregla duplicando las llaves, que es la forma de escaparlas:

```sh
template="$(printf '%s' "$OUTPUT" | sed 's/[{}]/&&/g')/{image_name}.png"
```

### Dos fotos, un mismo resultado

Si en la carpeta hay un `playa.jpg` y un `playa.png`, los dos producirían `playa.png`. En ese caso el script no arranca y te pide que renombres uno. Podría inventar un nombre, pero prefiero un error claro al principio antes que una sorpresa al final.

## Cuándo no borrar

Todas esas comprobaciones existen para tomar una única decisión: borrar o no borrar. La regla quedó así:

| Qué pasó                                  | ¿Se borra el modelo? |
| ----------------------------------------- | -------------------- |
| Todas las fotos pendientes se completaron | Sí                   |
| Probaste con `--try` y elegiste no seguir | Sí                   |
| mflux falló o faltan resultados           | No                   |
| Cortaste el proceso con `Ctrl+C`          | No                   |
| Alguna foto pudo haber salido negra       | No, y te avisa       |
| Usaste `--keep-model`                     | No                   |

Los dos errores posibles no cuestan lo mismo. Si conservo el modelo de más, perdés 7 GB de disco hasta que corras `./upscale.sh clean`. Si lo borro de más, tenés que volver a bajarlo. Y si encima digo que terminó cuando no terminó, quizás te enteres meses después. Ante la duda, no se borra y se avisa.

## Límites

- **Solo funciona en Macs con Apple Silicon**, porque depende de MLX.
- **Saltea las fotos de más de 2,25 MP por defecto.** Al duplicar el ancho y el alto, los píxeles se multiplican por cuatro, y el límite de salida es de 9 MP. Eso deja afuera las fotos de 12 MP de un celular actual: está pensado para fotos chicas.
- **La memoria manda.** Una foto de 9 MP de salida llegó a un pico de 11,4 GB en mi Mac de 16 GB. Podés subir el límite con `MAX_MP=20`, pero no lo probé por encima de 9.
- **Cada uso vuelve a bajar todo.** Es el precio de no dejar nada. Si vas a procesar varias carpetas, usá `--keep-model` y al final `clean`.

Si lo usás todas las semanas, instalá mflux y dejá el modelo en disco. Este script es para el otro caso.

## Conclusión

La parte que parecía difícil, correr un modelo de IA en mi máquina, se resolvió con un comando. mflux hace ese trabajo muy bien. Lo que llevó tiempo fue todo lo que está alrededor:

- **Aislar** lo que se baja, para poder borrarlo sin afectar a nadie más.
- **Verificar el resultado**, no el código de salida.
- **Poder retomar**, usando los archivos ya terminados como estado.
- **Ante la duda, conservar.** Borrar es el último paso y hay que ganárselo.

Nada de eso es específico de la IA. Vale para cualquier script que termine en un `rm -rf`.

El código está en [GitHub](https://github.com/PatricioPoncini/upscale-once): un script de bash y una página HTML.

**¡Gracias por leer, nos vemos en la próxima entrega!** 👋
