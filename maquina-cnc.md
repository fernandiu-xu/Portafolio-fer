---
layout: default
title: Máquina CNC
nav_order: 7
permalink: /maquina-cnc/
---

<p class="fer-page-label">Proyecto · Mecatrónica, diseño mecánico y automatización</p>

# Máquina CNC con lápiz 3D

<p class="fer-page-intro">Diseñamos y construimos una estructura cartesiana de tres ejes y trabajamos en su adaptación para utilizar un lápiz 3D como herramienta de trazado. El proyecto reúne diseño en SolidWorks, fabricación de piezas, ensamble mecánico, motores paso a paso y control electrónico.</p>

<div class="fer-project-meta"><span>3 ejes · X, Y y Z</span><span>Perfiles de aluminio 2020</span><span>SolidWorks</span><span>Arduino UNO</span><span>CNC Shield</span><span>Lápiz 3D</span></div>



## Materiales y componentes utilizados
<p>Para construir y adaptar la máquina reunimos componentes estructurales, piezas de transmisión, elementos electrónicos y la herramienta de impresión. La siguiente tabla resume los materiales y la función que cumplen dentro del proyecto.</p>

<div class="fer-cnc-materials-illustration" role="img" aria-label="Ilustración esquemática de una máquina CNC de tres ejes con lápiz 3D">
  <svg viewBox="0 0 640 260" xmlns="http://www.w3.org/2000/svg" width="100%" height="auto" aria-hidden="true">
    <g fill="none" stroke="currentColor" stroke-width="7" stroke-linecap="round" stroke-linejoin="round">
      <path d="M95 205V48H545V205M95 48H545M95 205H545"/><path d="M145 48V205M495 48V205" opacity=".45"/>
      <path d="M180 105H460M180 105V128M460 105V128"/><path d="M205 128H435V175H205Z" opacity=".7"/>
      <path d="M320 105V145M300 145H340V177H300Z"/><path d="M320 177V215"/>
      <path d="M308 215H332L326 238H314Z"/><path d="M180 87H460" stroke-dasharray="7 9" opacity=".5"/>
    </g>
    <g fill="#e7b83e"><circle cx="145" cy="48" r="9"/><circle cx="495" cy="48" r="9"/><circle cx="205" cy="128" r="7"/><circle cx="435" cy="128" r="7"/><path d="M306 239h28l-5 8h-18z"/></g>
    <g fill="currentColor" font-family="Arial,sans-serif" font-size="13"><text x="320" y="25" text-anchor="middle" font-weight="bold">Estructura cartesiana · X / Y / Z</text><text x="320" y="257" text-anchor="middle">Lápiz 3D en el cabezal</text></g>
  </svg>
</div>

<div class="fer-cnc-materials-wrap">
<table class="fer-cnc-materials">
<thead><tr><th>Material o componente</th><th>¿Para qué se utilizó?</th></tr></thead>
<tbody>
<tr><td><strong>Perfiles de aluminio 2020</strong></td><td>Formar el bastidor y la estructura modular de la máquina.</td></tr>
<tr><td><strong>Escuadras, tuercas tipo T y tornillería</strong></td><td>Unir los perfiles y fijar los soportes.</td></tr>
<tr><td><strong>Piezas diseñadas en SolidWorks</strong></td><td>Crear soportes, placas y adaptadores con las medidas necesarias.</td></tr>
<tr><td><strong>Motores paso a paso NEMA 17</strong></td><td>Proporcionar el movimiento controlado de los ejes.</td></tr>
<tr><td><strong>Banda GT2 y polea</strong></td><td>Transmitir el movimiento lineal del eje correspondiente.</td></tr>
<tr><td><strong>Husillo Acme T8, tuerca y cople</strong></td><td>Convertir el giro del motor en desplazamiento lineal.</td></tr>
<tr><td><strong>Varillas y bloques lineales</strong></td><td>Guiar y mantener alineado el desplazamiento.</td></tr>
<tr><td><strong>Arduino UNO, CNC Shield y drivers A4988</strong></td><td>Conectar y controlar los motores de la máquina.</td></tr>
<tr><td><strong>Fuente de alimentación de 12 V</strong></td><td>Alimentar el sistema de movimiento según la configuración utilizada.</td></tr>
<tr><td><strong>Lápiz 3D y filamento</strong></td><td>Depositar material y realizar los trazos o figuras de prueba.</td></tr>
</tbody>
</table>
</div>

<nav class="fer-jump-nav" aria-label="Contenido del proyecto">
  <a href="#objetivo">Objetivo</a><a href="#diseno">Diseño 3D</a><a href="#fabricacion">Fabricación</a><a href="#ensamble">Ensamble</a><a href="#electronica">Electrónica</a><a href="#primera-prueba">Primera prueba</a><a href="#aprendizajes">Aprendizajes</a><a href="#resultado">Video final</a>
</nav>

<section class="fer-cnc-highlight">
  <p class="fer-cnc-kicker">01 · La idea</p>
  <h2 id="objetivo">¿Qué queríamos construir?</h2>
  <p>El propósito fue aprovechar el movimiento coordinado de una máquina CNC para guiar una herramienta capaz de depositar material. La propuesta fue sustituir el lápiz convencional por un lápiz 3D, de modo que el recorrido controlado pudiera convertirse en trazos de filamento y, posteriormente, en relieves sencillos.</p>
  <p>La máquina trabaja con tres movimientos cartesianos: <strong>X</strong> desplaza el cabezal lateralmente, <strong>Y</strong> mueve la mesa y <strong>Z</strong> ajusta la altura de la herramienta. Esta distribución permite ubicar la boquilla en distintos puntos del área de trabajo.</p>
</section>

## 02 · Diseño de piezas en SolidWorks
<p id="diseno">Antes de armar la máquina, modelamos soportes y placas en SolidWorks para entender su forma, perforaciones y puntos de unión. El diseño CAD permitió visualizar cómo se relacionarían las piezas con los perfiles y con los mecanismos de movimiento.</p>

<figure class="fer-cnc-figure">
  <img src="{{ '/assets/img/cnc/diseno-solidworks.webp' | relative_url }}" alt="Tres modelos de piezas mecánicas diseñadas en SolidWorks para el proyecto CNC" loading="lazy">
  <figcaption>Modelos CAD de soportes y placas. Las perforaciones permiten fijar las piezas y unirlas con otros elementos del ensamble.</figcaption>
</figure>

<div class="fer-cnc-gallery">
  <figure><img src="{{ '/assets/img/cnc/pieza-cad-01.webp' | relative_url }}" alt="Primera pieza mecánica modelada en SolidWorks" loading="lazy"><figcaption>Soporte diseñado en CAD.</figcaption></figure>
  <figure><img src="{{ '/assets/img/cnc/pieza-cad-02.webp' | relative_url }}" alt="Placa mecánica con perforaciones diseñada en SolidWorks" loading="lazy"><figcaption>Placa con perforaciones de montaje.</figcaption></figure>
  <figure><img src="{{ '/assets/img/cnc/pieza-cad-03.webp' | relative_url }}" alt="Pieza mecánica adicional diseñada en SolidWorks" loading="lazy"><figcaption>Geometría de una pieza complementaria.</figcaption></figure>
</div>

<p>En los modelos se trabajaron geometrías con bordes redondeados, perforaciones de fijación, aberturas centrales y zonas de apoyo. Cada forma responde a una necesidad mecánica: sujetar, unir, permitir el paso de un eje o mantener una pieza en su posición.</p>

### ¿Por qué diseñar antes de fabricar?
<ul>
  <li>Para revisar la forma general y detectar interferencias antes de imprimir.</li>
  <li>Para ubicar orificios y puntos de montaje de acuerdo con la estructura.</li>
  <li>Para poder modificar dimensiones y volver a fabricar una pieza si el primer ajuste no funciona.</li>
</ul>

## 03 · Fabricación y preparación de componentes
<p id="fabricacion">Una parte importante del proyecto fue preparar los elementos que permitirían unir la estructura y montar los mecanismos. La presentación de la propuesta contempló piezas comerciales y piezas diseñadas o adaptadas: perfiles de aluminio 2020, escuadras, tuercas tipo T, tornillería, soportes, bases y adaptadores.</p>

<p>Los modelos de SolidWorks sirvieron como referencia para las piezas que necesitaban una geometría específica. Antes de fabricar una versión definitiva, es importante comprobar las medidas reales, el espesor, los diámetros de los orificios y las holguras necesarias para que cada unión encaje correctamente.</p>

## 04 · Armado de la estructura
<p id="ensamble">Comenzamos a formar el bastidor con perfiles de aluminio ranurados. Estos perfiles permiten construir una estructura modular: las escuadras y las tuercas tipo T se deslizan en las ranuras y ayudan a sujetar los elementos sin tener que modificar el perfil.</p>

<figure class="fer-cnc-figure">
  <img src="{{ '/assets/img/cnc/proceso-armado.webp' | relative_url }}" alt="Collage del armado de la estructura CNC con perfiles de aluminio, husillo y motor" loading="lazy">
  <figcaption>Proceso de armado: perfiles, escuadras, uniones, husillo y montaje del motor.</figcaption>
</figure>

<div class="fer-cnc-gallery">
  <figure><img src="{{ '/assets/img/cnc/armado-estructura.webp' | relative_url }}" alt="Estructura de la máquina CNC armada con perfiles de aluminio" loading="lazy"><figcaption>Bastidor y uniones de aluminio.</figcaption></figure>
  <figure><img src="{{ '/assets/img/cnc/ensamble-estructura.webp' | relative_url }}" alt="Vista lateral del ensamble de la estructura CNC" loading="lazy"><figcaption>Vista del ensamble y sus soportes.</figcaption></figure>
</div>

<p>Durante el ensamble fuimos colocando y ajustando los perfiles para formar una base estable y los soportes superiores. También se integraron elementos de transmisión y sujeción. La alineación es importante: si los perfiles quedan inclinados o las uniones tienen juego, el movimiento puede perder precisión o presentar resistencia.</p>

### Elementos mecánicos y función de cada eje
<div class="fer-cnc-cards">
  <article><span class="fer-cnc-number">EJE X</span><h3>Banda GT2 y polea</h3><p>La polea del motor arrastra la banda dentada para desplazar el carro a lo largo del perfil. Las ruedas tipo V guían el movimiento y se debe mantener una tensión adecuada.</p></article>
  <article><span class="fer-cnc-number">EJE Y</span><h3>Husillo Acme T8</h3><p>El motor hace girar el husillo y la tuerca transforma ese giro en desplazamiento lineal de la mesa. Las varillas y bloques lineales ayudan a mantener el recorrido guiado.</p></article>
  <article><span class="fer-cnc-number">EJE Z</span><h3>Piñón y cremallera</h3><p>El piñón engrana con la cremallera y produce el movimiento vertical del soporte de la herramienta. Es necesario revisar el juego y que pueda soportar el peso del lápiz.</p></article>
</div>

## 05 · Motores y transmisión
<p>Los motores paso a paso permiten dividir el movimiento en pequeños incrementos. En la propuesta se consideran motores NEMA 17 para mover los ejes. En el eje Y se utiliza un husillo T8 con tuerca bridada y un cople para transmitir el giro del motor. En el eje X se plantea una banda GT2 de 6 mm con polea de 20 dientes.</p>

<figure class="fer-cnc-figure fer-cnc-figure--small">
  <img src="{{ '/assets/img/cnc/motor-y-husillo.webp' | relative_url }}" alt="Motor paso a paso y husillo del mecanismo CNC" loading="lazy">
  <figcaption>Vista del motor y del mecanismo de transmisión montado en la estructura.</figcaption>
</figure>

<figure class="fer-cnc-figure fer-cnc-figure--small">
  <img src="{{ '/assets/img/cnc/primera-figura.webp' | relative_url }}" alt="Primera figura de prueba realizada con filamento 3D" loading="lazy">
  <figcaption>Primera figura de filamento: evidencia de las pruebas iniciales con la herramienta.</figcaption>
</figure>

<p>Para que los ejes se desplacen de forma uniforme, los mecanismos deben estar alineados y firmes. También se debe comprobar que no existan obstáculos en el recorrido y que los soportes no se aflojen durante el funcionamiento.</p>

## 06 · Adaptación para el lápiz 3D
<p>La herramienta propuesta es un lápiz 3D sujeto al carro del eje Z mediante una placa adaptadora y dos abrazaderas separadas. La sujeción debe evitar que el lápiz gire o se deslice, pero sin bloquear los botones, la ventilación ni la entrada del filamento. La boquilla caliente debe quedar libre y alejada de las piezas impresas.</p>

<p>El lápiz conserva su alimentación y regulación originales. El controlador de la CNC no debe alimentar directamente el calentador ni el motor interno del lápiz: la activación de la extrusión necesita una interfaz compatible y validada.</p>

## 07 · Electrónica y control
<p id="electronica">La propuesta de control utiliza un <strong>Arduino UNO</strong>, una <strong>CNC Shield</strong> y controladores <strong>A4988</strong> para manejar los motores paso a paso. La presentación plantea GRBL 1.1 para interpretar los movimientos y OpenBuilds CONTROL para enviar las trayectorias a la máquina.</p>

<div class="fer-cnc-cards fer-cnc-cards--three">
  <article><span class="fer-cnc-number">01</span><h3>Arduino UNO</h3><p>Recibe las instrucciones y coordina el control de los movimientos.</p></article>
  <article><span class="fer-cnc-number">02</span><h3>CNC Shield y A4988</h3><p>Organizan las conexiones y permiten controlar los motores paso a paso.</p></article>
  <article><span class="fer-cnc-number">03</span><h3>GRBL y OpenBuilds CONTROL</h3><p>Permiten enviar trayectorias y comprobar los desplazamientos de los ejes.</p></article>
</div>

<p>El control de movimiento y la extrusión son dos tareas distintas. GRBL estándar no controla un eje E de extrusor como lo haría el firmware de una impresora 3D. Por eso, la activación del lápiz requiere una solución eléctrica independiente y segura, además de pruebas para coordinar el movimiento con la salida del filamento.</p>

## 08 · Primera prueba: detectar qué faltaba
<p id="primera-prueba">Esta grabación corresponde a la <strong>primera prueba</strong> del proyecto. Fue una etapa inicial para observar el comportamiento del montaje y comprobar qué aspectos todavía necesitaban trabajo. No era aún la versión terminada: faltaban ajustes y elementos para completar la integración y conseguir un proceso más estable.</p>

<figure class="fer-cnc-video">
  <video controls playsinline muted preload="metadata">
    <source src="{{ '/assets/videos/cnc/primera-prueba.mp4' | relative_url }}" type="video/mp4">
    Tu navegador no puede reproducir este video.
  </video>
  <figcaption>Primera prueba de la CNC · video sin sonido. Se muestra como evidencia del primer intento, no como resultado definitivo.</figcaption>
</figure>

<p>Después de esta etapa, el trabajo debía continuar con la revisión de la estructura, el ajuste de los mecanismos, la comprobación de los sentidos de giro y la integración del sistema de control. También era necesario comprobar que la herramienta quedara firmemente sujeta y que el recorrido no provocara choques.</p>

## 09 · Qué aprendimos y qué se debe validar
<p id="aprendizajes">Este proyecto nos permitió relacionar el diseño digital con la construcción física. No basta con que una pieza se vea correcta en CAD: también debe coincidir con las medidas reales, ensamblarse sin interferencias y soportar las fuerzas y movimientos para los que fue diseñada.</p>

<ul>
  <li><strong>Diseño mecánico:</strong> modelar soportes, perforaciones y uniones en SolidWorks.</li>
  <li><strong>Ensamble:</strong> construir un bastidor modular y cuidar la escuadra y la alineación.</li>
  <li><strong>Movimiento:</strong> comprender cómo una banda, un husillo y un piñón-cremallera convierten el giro del motor en desplazamiento lineal.</li>
  <li><strong>Electrónica:</strong> relacionar Arduino, CNC Shield, drivers y motores paso a paso.</li>
  <li><strong>Pruebas:</strong> detectar detalles pendientes, corregirlos y validar cada eje antes de trabajar con la herramienta caliente.</li>
</ul>

<p>Como validación, se debe comprobar primero el movimiento sin extrusión; después, la firmeza del soporte y la altura del lápiz; posteriormente, la deposición de líneas y contornos; y finalmente, la adherencia y el enfriamiento de relieves de pocas capas.</p>

## 10 · Video del resultado
<p id="resultado">Al final se muestra el segundo video, como registro del avance del montaje. Está colocado al cierre del proyecto para que se pueda observar después de conocer el diseño, el armado y las primeras pruebas. Se dejó sin sonido y se recortó a <strong>1 minuto con 2 segundos</strong>, porque después de ese punto ya no se aprecia actividad relevante.</p>

<figure class="fer-cnc-video fer-cnc-video--final">
  <video controls playsinline muted preload="metadata">
    <source src="{{ '/assets/videos/cnc/resultado-final.mp4' | relative_url }}" type="video/mp4">
    Tu navegador no puede reproducir este video.
  </video>
  <figcaption>Registro final del proyecto · 1:02 · sin sonido.</figcaption>
</figure>

<aside class="fer-cnc-closing">
  <p class="fer-cnc-kicker">Cierre del proyecto</p>
  <h2>De una idea a una máquina construida por etapas</h2>
  <p>La CNC reúne diseño, mecánica, electrónica y programación. Cada etapa permitió comprender mejor cómo se conectan estas áreas para transformar instrucciones digitales en movimientos reales y cómo las pruebas ayudan a mejorar un prototipo.</p>
</aside>

<p class="fer-cnc-source"><strong>Referencia de la propuesta:</strong> presentación “CNC + Lápiz 3D” y diseño mecánico de referencia de Huber Giron y Alexandro Lopez-Gonzalez, <a href="https://hubergiron.github.io/cnc/diseno-mecanico-cnc/" target="_blank" rel="noopener">Diseño mecánico CNC</a> (CC BY 4.0). La presentación describe una propuesta de adaptación y señala que el montaje conceptual del lápiz requiere validación con el modelo real.</p>

<style>
.fer-cnc-highlight,.fer-cnc-closing{padding:1.4rem 1.6rem;margin:1.5rem 0 2rem;border:1px solid #f0dfa0;border-radius:18px;background:linear-gradient(135deg,#fff9dc,#fffdf4)}
.fer-cnc-kicker{margin:0 0 .45rem!important;color:#94701c!important;font-size:.72rem!important;font-weight:750;letter-spacing:.12em;text-transform:uppercase}
.fer-cnc-highlight h2,.fer-cnc-closing h2{margin:.2rem 0 .8rem!important;padding:0!important;border:0!important;color:#514329}
.fer-cnc-highlight p:last-child,.fer-cnc-closing p:last-child{margin-bottom:0}
.fer-cnc-figure,.fer-cnc-video{margin:1.5rem 0;padding:.85rem;border:1px solid #eadfe3;border-radius:16px;background:#fff;box-shadow:0 7px 22px #49303b0a}
.fer-cnc-figure img{display:block;width:100%;height:auto;max-height:600px;object-fit:contain;border-radius:10px}
.fer-cnc-figure figcaption,.fer-cnc-video figcaption{margin-top:.7rem;color:#71626a;font-size:.82rem;line-height:1.55}
.fer-cnc-figure--small{max-width:680px}
.fer-cnc-video video{width:100%;max-height:70vh;object-fit:contain;background:#171717;border-radius:10px}
.fer-cnc-gallery{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:1rem;margin:1.5rem 0}
.fer-cnc-gallery figure{margin:0;padding:.7rem;border:1px solid #eadfe3;border-radius:14px;background:#fff}
.fer-cnc-gallery img{display:block;width:100%;height:auto;max-height:420px;object-fit:contain;border-radius:9px}
.fer-cnc-gallery figcaption{margin-top:.55rem;color:#71626a;font-size:.8rem;line-height:1.5}
.fer-cnc-cards{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:1rem;margin:1.5rem 0}
.fer-cnc-cards article{padding:1rem 1.1rem;border:1px solid #efe2b9;border-radius:14px;background:#fffdf5}
.fer-cnc-cards h3{margin:.35rem 0 .45rem!important;color:#765b1f!important;font-size:1rem!important}
.fer-cnc-cards p{margin:0;font-size:.88rem;line-height:1.65}
.fer-cnc-number{font-size:.68rem;font-weight:800;letter-spacing:.12em;color:#a17b23}
.fer-cnc-cards--three article{background:#fff9e8}
.fer-cnc-source{margin-top:2rem;padding-top:1rem;border-top:1px solid #eadfe3;color:#766b70;font-size:.78rem;line-height:1.6}
@media(max-width:700px){.fer-cnc-gallery{grid-template-columns:1fr}.fer-cnc-cards{grid-template-columns:1fr}.fer-cnc-highlight,.fer-cnc-closing{padding:1.1rem}.fer-cnc-figure,.fer-cnc-video{padding:.55rem}}

<style>
.fer-cnc-materials-illustration{max-width:640px;margin:1.2rem auto;padding:1rem 1.4rem;border:1px solid #eadfe3;border-radius:16px;background:linear-gradient(135deg,#fffaf0,#fff);color:#4b4650}
.fer-cnc-materials-wrap{overflow-x:auto;margin:1rem 0 2rem;border:1px solid #eadfe3;border-radius:14px;background:#fff}
.fer-cnc-materials{width:100%;border-collapse:collapse;font-size:.94rem}
.fer-cnc-materials th{background:#f4c94f;color:#3e3520;text-align:left;padding:.85rem 1rem}
.fer-cnc-materials td{padding:.8rem 1rem;border-top:1px solid #eee5e8;vertical-align:top}
.fer-cnc-materials tbody tr:nth-child(even){background:#fffaf1}
@media(max-width:650px){.fer-cnc-materials{min-width:560px}}
</style>
</style>
