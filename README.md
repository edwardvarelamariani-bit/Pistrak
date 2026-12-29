<p align="center"><img src="img/banner.png" alt="Pistrak" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/macOS-arm64-ff9614?style=flat-square&labelColor=0b0b0d" alt="macOS">
<img src="https://img.shields.io/badge/Windows-portable-ff9614?style=flat-square&labelColor=0b0b0d" alt="Windows">
<img src="https://img.shields.io/badge/Electron-33-ffb347?style=flat-square&labelColor=0b0b0d" alt="Electron">
<img src="https://img.shields.io/badge/JavaScript-sin_frameworks-ffb347?style=flat-square&labelColor=0b0b0d" alt="JavaScript">
</p>

<p align="center"><b>Reproductor de escritorio para colecciones de música enormes y desordenadas: más de 20.000 canciones, etiquetas rotas, portadas que faltan y cero listas hechas a mano.</b></p>

<p align="center">
<a href="#-qué-es-y-por-qué-es-difícil">Por qué es difícil</a> ·
<a href="#-retos-técnicos">Retos técnicos</a> ·
<a href="#-funciones">Funciones</a> ·
<a href="#-capturas">Capturas</a> ·
<a href="#-cómo-está-organizado">Arquitectura</a> ·
<a href="#-tres-meses-de-evolución">Evolución</a>
</p>

![Pantalla principal](img/principal.png)

## ▸ Qué es y por qué es difícil

A primera vista es un reproductor de música. Por dentro son **varios programas a la vez** que tienen que convivir sin pisarse en una sola ventana:

- un **motor de audio** (ecualizador, crossfade, normalización de volumen, analizador de espectro);
- un **gestor de biblioteca** que indexa más de 20.000 archivos, lee sus etiquetas y las corrige cuando están mal;
- un **editor de etiquetas** que escribe en los archivos y los identifica por huella acústica;
- un **buscador de letras** con transcripción local por IA cuando no existe la letra;
- clientes de **diez servicios externos con límites de uso** (MusicBrainz, AcoustID, LRCLIB, Radio Browser, Wikipedia, Discogs, Cover Art Archive, Deezer, iTunes y Groq), que fallan, se caen o devuelven datos sucios;
- un **motor gráfico** con fondos animados 2D en canvas y una discoteca 3D en Three.js;
- un **reproductor de radio**, un **módulo de vídeo** y un **mini reproductor**;
- y todo ello funcionando igual en **macOS y Windows** desde una única base de código.

Solo en cinco archivos principales (`renderer.js`, `main.js`, `bg.js`, `styles.css` e `index.html`) hay **más de 10.400 líneas**, y eso sin contar el resto de módulos.

| | |
|---|---|
| **+20.000** canciones indexadas sin que la interfaz se resienta | **5.098** líneas en el renderer, con 190 funciones de primer nivel |
| **10** servicios externos integrados, con reintentos y límites | **2** sistemas operativos, **1** base de código |
| **3** meses de desarrollo iterativo | **2** ediciones del mismo código (personal y para compartir) |

## ▸ Retos técnicos

Lo que sigue no son características sino **problemas que costó entender**. En varios, las primeras soluciones no funcionaron.

### 1. La ventana se congelaba al redimensionar

**Síntoma.** Al salir de pantalla completa o arrastrar el borde, toda la aplicación se quedaba bloqueada. El audio seguía sonando un rato porque va por otra vía, pero la imagen no respondía.

**Lo que no funcionó.** Se probaron cuatro arreglos, todos sobre la ventana: forzar el tamaño un píxel, escuchar los eventos de pantalla completa de macOS, esperar 400 ms a que terminase la animación de salida y, por último, ocultar y volver a mostrar la ventana. Ninguno cambió nada. El golpe definitivo fue que **abrir las herramientas de desarrollo también bloqueaba la app**: no tenía que ver con pantalla completa, sino con cualquier cambio de tamaño.

**Causa real.** La lista dibujaba **una fila en el DOM por cada canción, unas 20.000**. Cada cambio de tamaño obligaba al navegador a recalcular todas a la vez.

**Solución.** Scroll virtual: solo se dibujan las filas visibles más un pequeño margen. Se verificó con 20.000 canciones simuladas: **23 filas reales en pantalla**. Se descartaron y revirtieron todos los parches anteriores.

### 2. Etiquetas rotas por todas partes

**Síntoma.** Álbumes enteros salían como "Track No12" y "Álbum desconocido", aunque los nombres de archivo estaban bien.

**Causa.** Los archivos nunca habían tenido etiquetas correctas. No era un fallo del programa, era el estado de los datos.

**Solución.** Una cadena de recuperación: se detectan los títulos basura, se descartan, se separan los campos mezclados ("Artista - Álbum" metido en un solo campo) y se **deduce lo que falta a partir del nombre del archivo y de la carpeta**.

### 3. Una misma portada repetida en 75 artistas

**Síntoma.** En una carpeta mezclada, **291 de 309 portadas incrustadas eran la misma imagen**, repartida entre 75 artistas distintos.

**Causa.** Una pasada de incrustado pegó la imagen de la carpeta en todos los archivos de dentro, sin comprobar que fueran del mismo disco.

**Solución.** Solo se incrusta una imagen de carpeta si **todas las pistas son del mismo álbum y artista** y únicamente en pistas sin portada. Los fallos de red ya no se guardan como "sin portada". Además se añadió una pasada que sustituye por versiones mayores las portadas de baja resolución (menos de 500 px), guardándolas en una caché aparte sin tocar los archivos originales.

### 4. Letras sincronizadas aunque no existan

La letra se busca en **tres niveles**: la API exacta de LRCLIB, su búsqueda aproximada y, si no hay nada, **transcripción con Whisper en local**, sin enviar el audio a ningún servidor.

- **Rendimiento.** Cargar el modelo para cada canción era inviable. Un servidor Python persistente mantiene el modelo en memoria y se comunica con la app por un protocolo JSON de entrada y salida estándar.
- **Alucinaciones.** Sobre pistas sin voz, Whisper inventa frases típicas ("subtítulos realizados por…" en varios idiomas). Hay un filtro que **descarta esas frases inventadas**.
- **Condiciones de carrera.** Se corrigieron un contador que mezclaba la precarga con la reproducción activa, varias transcripciones simultáneas compitiendo por la GPU y letras vacías que se guardaban en caché antes de que Whisper acabara.
- **Ahorro.** No se busca letra ni se transcribe en vídeos o temas muy largos.

### 5. Información del disco con varias fuentes en cascada

Los proveedores de IA gratuitos cambian sin avisar: uno agotó su cuota y otro movió sus modelos a un plan de pago. La solución fue **no depender de ninguno**: se consulta primero MusicBrainz, después Wikipedia y, como último recurso, una búsqueda web con un modelo de lenguaje. Los modos **Automático / Manual / Apagado** evitan saturar los servicios cuando se salta de canción en canción.

### 6. Etiquetado por huella acústica

Identificar una canción por cómo suena combina `fpcalc`, AcoustID, MusicBrainz y Cover Art Archive. Se hizo **en dos fases**: primero un script de solo lectura que proponía etiquetas sin escribir nada, para medir la fiabilidad antes de integrarlo. En la prueba, **20 de 20 canciones salieron con una puntuación de 0,90 o más**. Después se integró en el editor, con una pausa automática cuando MusicBrainz devuelve errores 503 repetidos.

### 7. La estantería de discos

Es uno de los fondos animados: **tres niveles, cada uno con su propia rueda independiente** de carátulas de álbumes reales, que se pueden seleccionar. Tuvo dos fallos curiosos:

- **No salía ninguna carátula.** El efecto arrancaba antes de que la biblioteca terminara de cargarse. Ahora reintenta y se reconstruye cuando llegan los datos.
- **Siempre faltaba un disco en la fila de arriba.** Un hueco con retardo de exactamente 0 nunca se rellenaba, porque la condición exigía "mayor que 0". Se reprodujo con una simulación (5 discos arriba y 6 en las demás filas) y se corrigió con una sola comparación.

### 8. Estado que sobrevivía a un cambio de carpeta

Al cambiar de biblioteca, la app sustituía la lista de canciones pero conservaba **el orden aleatorio de la biblioteca anterior**, hecho de posiciones que ya no existían. El botón "siguiente" no hacía nada, sin ningún error visible. Ahora se reinicia el orden y, además, **la música sigue sonando** hasta que se elige otro tema.

### 9. Dos sistemas operativos con un solo código

- Una única base con comprobaciones de plataforma, en lugar de dos copias que se desincronizan.
- Rutas de Windows limitadas a 260 caracteres: extraer el paquete en una carpeta profunda **corrompía archivos sin avisar**.
- URLs de archivo construidas a mano que funcionan en Mac y fallan en Windows: se sustituyen por la función estándar.
- Los favoritos se guardan con rutas portables (`vol:`, `home:`) para que sobrevivan a un cambio de nombre de disco.
- **ffmpeg y las licencias.** El ffmpeg de Mac que se usaba se compila con una opción que impide redistribuirlo, por lo que la edición para compartir lo lleva solo donde la licencia lo permite, con sus avisos.

### 10. Vídeo que el navegador no entiende

Chromium no reproduce `.avi`, `.wmv`, `.flv`, `.mpg` ni `.ts`. Si falla, la app **convierte el vídeo a MP4 con ffmpeg** en una caché limitada a 3 GB, que se cancela si se cambia de tema.

### 11. Pequeños misterios con grandes consecuencias

- **El aviso de "siguiente tema" nunca salía.** Una clase `hidden` con `!important` que el código jamás quitaba.
- **Electron no se instalaba.** Node 26 bloquea en silencio los scripts de instalación, y el binario no se descargaba. Hubo que aprobarlo, extraerlo a mano y recrear un archivo de ruta de 36 bytes exactos.
- **Se perdía la caché de portadas.** Guardar miles de carátulas en base64 dentro de un único JSON excede el límite de texto de V8 y falla sin errores.
- **Tras editar etiquetas, el reproductor se paraba.** El archivo cambiaba en disco mientras estaba cargado; ahora recarga el audio solo.

## ▸ Funciones

| | |
|---|---|
| **🎵 Biblioteca**<br>Vista por álbumes, favoritos, playlists y exportación de favoritos | **🎤 Karaoke**<br>Letra sincronizada con LRCLIB y Whisper en local |
| **🏷️ Editor de etiquetas**<br>Por tema o por carpeta, con autoetiquetado por huella acústica | **🖼️ Portadas**<br>Búsqueda en internet y mejora de las de baja resolución |
| **📻 Radio**<br>Emisoras guardadas y directorio por país y estilo | **🎬 Vídeo**<br>Conciertos dentro del reproductor, con conversión automática |
| **🎚️ Sonido**<br>Ecualizador, crossfade y volumen parejo | **🔀 Mezcla inteligente**<br>Prioriza lo que lleva más tiempo sin sonar, con historial entre sesiones |
| **✨ Visuales**<br>Giradiscos, osciloscopio, casete, vúmetros, estantería de discos | **🪟 Interfaz**<br>Skins, paneles retráctiles, mini reproductor y teclas multimedia |

## ▸ Capturas

| Efectos visuales | Más efectos |
|:---:|:---:|
| ![Efectos](img/efectos.png) | ![Más efectos](img/efectos2.png) |
| **Karaoke** | **Editor de tags** |
| ![Karaoke](img/Karaoke.png) | ![Editor de tags](img/tags.png) |

<p align="center"><b>Directorio de radio</b><br><img src="img/radio.png" alt="Directorio de radio" width="80%"></p>

## ▸ Cómo está organizado

```mermaid
flowchart LR
    UI["Interfaz<br/>renderer · HTML · CSS"] <-->|preload / contextBridge| MAIN["Proceso principal<br/>Electron"]
    UI --> AUDIO["Audio<br/>ecualizador · crossfade · analizador"]
    UI --> FX["Efectos<br/>canvas 2D · Three.js"]
    MAIN --> LIB[("Biblioteca<br/>y cachés")]
    MAIN --> META["Etiquetas y portadas"]
    MAIN --> WH["Whisper<br/>(Python, local)"]
    MAIN --> FF["ffmpeg"]
    META -.-> NET["MusicBrainz · AcoustID · LRCLIB<br/>Wikipedia · Cover Art Archive"]
    UI -.-> RB["Radio Browser"]
```

Cada responsabilidad vive en su propio módulo (etiquetas, portadas, letras, trivia, huella acústica, radio, mini reproductor, volumen y análisis, claves cifradas…), y el proceso principal y la interfaz solo hablan por un puente con canales controlados.

**Privacidad.** La transcripción de letras se hace en el propio equipo; el audio no se envía a ningún servicio.

## ▸ Tres meses de evolución

```mermaid
timeline
    title De "Radio" a Pistrak (2026)
    Septiembre : Karaoke e información del disco : Ecualizador : Scroll virtual : Editor de tags
    Octubre : Mezcla inteligente : Portadas en alta : Crossfade : Autoetiquetado : Mini reproductor : Vídeo : Nuevos visuales
    Noviembre : Vista por álbumes : Control de versiones con git : Directorio de radio : Edición para compartir
    Diciembre : Cambio de nombre y de imagen : Música continua entre carpetas : Modo solo radio
```

## ▸ Cómo se trabaja

- **Probar con evidencia, no a ojo.** Cada fallo se diagnostica con capturas y trazas de consola antes de tocar nada. Cuando una hipótesis falla, se descarta y se revierte entera, no se acumulan parches.
- **Cambios pequeños y reversibles.** Parches revisados con `git apply --check`, commits con etiqueta tras cada versión estable y copia del historial en un disco externo.
- **No tocar los archivos de música sin necesidad.** Todo lo que se descarga o se mejora va a cachés aparte.
- **Decisiones que cuestan menos de revertir.** Se prueba en solo lectura antes de integrar y se descartan funciones que ensuciaban la interfaz (un mapa de emisoras, una botonera flotante, BPM en la pantalla principal).

## ▸ Sobre el proyecto

Proyecto personal de **Edward Varela**. La dirección del producto, las decisiones y las pruebas son suyas; el código se ha desarrollado con ayuda de asistentes de IA.

> Este repositorio presenta el proyecto y **no incluye el código fuente**.

## ▸ Contacto

¿Te interesa o quieres probarlo? Escríbeme por [LinkedIn](https://www.linkedin.com/in/edward-varela-95a7872a6/).
