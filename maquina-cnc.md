---
layout: default
title: Máquina CNC
nav_order: 7.75
permalink: /maquina-cnc/
---

<p class="fer-page-label">Proyecto · Mecatrónica, diseño mecánico y automatización</p>

# Máquina CNC con lápiz 3D

<p class="fer-page-intro">Diseñamos y construimos una estructura cartesiana de tres ejes y la adaptamos para utilizar un lápiz 3D como herramienta de trazado. El proyecto reúne diseño en SolidWorks, fabricación de piezas, ensamble mecánico, motores paso a paso y control electrónico.</p>

<div class="fer-project-meta"><span>3 ejes · X, Y y Z</span><span>Perfiles de aluminio 2020</span><span>SolidWorks</span><span>Arduino UNO</span><span>CNC Shield</span><span>Lápiz 3D</span></div>



## Lo que utilizamos
<p>Para construir y poner en funcionamiento la máquina CNC reunimos componentes mecánicos, electrónicos y herramientas para realizar las pruebas. En esta tabla se muestran los materiales principales, la cantidad utilizada o referencia y su función dentro del proyecto.</p>

<div class="fer-cnc-materials-wrap">
<table class="fer-cnc-materials">
<thead><tr><th scope="col">Material</th><th scope="col">Cantidad</th><th scope="col">Función en la CNC</th></tr></thead>
<tbody>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">🏗️</span><strong>Perfiles de aluminio 2020</strong></td><td>Varios</td><td>Formar el bastidor y la estructura principal de la máquina.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">🔩</span><strong>Escuadras, tuercas tipo T y tornillos</strong></td><td>Varios</td><td>Unir los perfiles y fijar los soportes de la estructura.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">📐</span><strong>Piezas diseñadas en SolidWorks</strong></td><td>Según diseño</td><td>Fabricar soportes, placas y adaptadores para el ensamble.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">⚙️</span><strong>Motores paso a paso NEMA 17</strong></td><td>3 ejes</td><td>Generar el movimiento controlado de los ejes X, Y y Z.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">⛓️</span><strong>Bandas GT2 y poleas</strong></td><td>Según eje</td><td>Transformar el giro de la polea en el desplazamiento lateral del carro del eje X.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">🪛</span><strong>Husillo T8, tuerca y cople</strong></td><td>1 conjunto</td><td>Convertir el giro del motor en el avance lineal de la mesa del eje Y.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">🛞</span><strong>Guías y bloques lineales</strong></td><td>Varios</td><td>Guiar el movimiento y mantener las piezas alineadas.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">🔌</span><strong>Arduino UNO y CNC Shield</strong></td><td>1 de cada uno</td><td>Recibir las instrucciones y distribuir las señales de control a los motores.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">🎛️</span><strong>Drivers A4988</strong></td><td>Según motores</td><td>Convertir las señales de paso y dirección en corriente para las bobinas de cada motor.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">🔋</span><strong>Fuente de alimentación de 12 V</strong></td><td>1</td><td>Proporcionar energía al sistema de movimiento.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">✏️</span><strong>Lápiz 3D y filamento</strong></td><td>1 y varios</td><td>Depositar filamento desde el soporte del eje Z mientras la CNC recorre el trazo.</td></tr>
<tr><td><span class="fer-cnc-material-icon" aria-hidden="true">🧵</span><strong>Cables y conexiones</strong></td><td>Varios</td><td>Conectar la alimentación, la tarjeta de control y los motores.</td></tr>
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

<div class="fer-cnc-gallery">
  <figure><img src="{{ '/assets/img/cnc/pieza-cad-01.webp' | relative_url }}" alt="Primera pieza mecánica modelada en SolidWorks" loading="lazy"><figcaption>Soporte con abertura central y perforaciones de fijación.</figcaption></figure>
  <figure><img src="{{ '/assets/img/cnc/pieza-cad-02.webp' | relative_url }}" alt="Placa mecánica con perforaciones diseñada en SolidWorks" loading="lazy"><figcaption>Placa con perforaciones de montaje.</figcaption></figure>
  <figure><img src="{{ '/assets/img/cnc/pieza-cad-03.webp' | relative_url }}" alt="Placa adaptadora del lápiz 3D modelada en SolidWorks" loading="lazy"><figcaption>Placa adaptadora del lápiz 3D, con ranuras y perforaciones para la sujeción.</figcaption></figure>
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

<div class="fer-cnc-gallery">
  <figure><img src="{{ '/assets/img/cnc/armado-estructura.webp' | relative_url }}" alt="Estructura de la máquina CNC armada con perfiles de aluminio" loading="lazy"><figcaption>Bastidor y uniones de aluminio.</figcaption></figure>
  <figure><img src="{{ '/assets/img/cnc/ensamble-estructura.webp' | relative_url }}" alt="Vista lateral del ensamble de la estructura CNC" loading="lazy"><figcaption>Vista del ensamble y sus soportes.</figcaption></figure>
</div>

<p>Durante el ensamble fuimos colocando y ajustando los perfiles para formar una base estable y los soportes superiores. También se integraron elementos de transmisión y sujeción. La alineación es importante: si los perfiles quedan inclinados o las uniones tienen juego, el movimiento puede perder precisión o presentar resistencia.</p>

<div class="fer-cnc-gallery">
<figure>
  <img src="{{ '/assets/img/cnc/base-husillo.webp' | relative_url }}" alt="Vista superior de la base de aluminio con el husillo y el cople" loading="lazy">
  <figcaption>Montaje de la base. El husillo atraviesa los apoyos y el cople lo une al motor.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/cnc/soportes-husillo.webp' | relative_url }}" alt="Rodamiento central y soportes laterales atornillados al perfil" loading="lazy">
  <figcaption>Detalle del rodamiento del husillo y de los soportes de las guías de la mesa.</figcaption>
</figure>
</div>

### Cómo se mueve cada eje
<p>Tomamos como referencia el diseño mecánico de la CNC documentada por Huber Giron. La máquina utiliza tres ejes cartesianos, pero cada uno tiene un mecanismo de transmisión diferente:</p>
<div class="fer-cnc-cards">
  <article><span class="fer-cnc-number">EJE X</span><h3>Banda dentada GT2</h3><p>Este eje desplaza el carro a lo largo de la estructura mediante una polea de 20 dientes y una banda GT2. Las ruedas tipo V ayudan a guiar el recorrido. Es un sistema ligero y adecuado para un movimiento fluido.</p>
    <figure class="fer-cnc-figure fer-cnc-figure--small"><img src="{{ '/assets/img/cnc/banda-eje-x.webp' | relative_url }}" alt="Banda dentada y polea montadas en el perfil del eje X" loading="lazy"><figcaption>La banda y la polea transmiten el movimiento al carro del eje X.</figcaption></figure>
  </article>
  <article><span class="fer-cnc-number">EJE Y</span><h3>Husillo Acme T8</h3><p>El motor hace girar el husillo y la tuerca convierte ese giro en desplazamiento lineal. El diseño de referencia usa varillas lisas de 8 mm como guías laterales. Como no encontramos varillas lisas adecuadas, reutilizamos dos tramos roscados que nos sobraron del husillo para guiar la mesa, uno a cada lado.</p>
    <figure class="fer-cnc-figure fer-cnc-figure--small"><img src="{{ '/assets/img/cnc/husillo-guias-eje-y.webp' | relative_url }}" alt="Husillo central y dos tramos roscados a los lados del eje Y" loading="lazy"><figcaption>El husillo central mueve la mesa. Los tramos roscados laterales sirven como guías.</figcaption></figure>
  </article>
  <article><span class="fer-cnc-number">EJE Z</span><h3>Piñón y cremallera</h3><p>Este es el movimiento vertical: el piñón engrana con la cremallera para subir o bajar el soporte donde va sujeto el lápiz 3D. En el diseño de referencia, estas piezas se fabrican mediante impresión 3D.</p></article>
</div>
<aside class="fer-cnc-axis-note"><strong>Importante:</strong> X, Y y Z nombran las direcciones de movimiento, no significan por sí solos “el eje de abajo” o “el de arriba”. En nuestro montaje, el eje Z es el que sube y baja el lápiz 3D; X e Y permiten el desplazamiento horizontal en dos direcciones perpendiculares. La posición física de cada mecanismo se entiende mejor observando la máquina desde el mismo lado.</aside>

<div class="fer-cnc-gallery">
<figure>
  <img src="{{ '/assets/img/cnc/ensamble-eje-x.webp' | relative_url }}" alt="Vista frontal del puente con el motor, la banda y el carro del eje X" loading="lazy">
  <figcaption>Ensamble del eje X. La banda transmite el movimiento del motor al carro.</figcaption>
</figure>
<figure>
  <img src="{{ '/assets/img/cnc/detalle-carro-x.webp' | relative_url }}" alt="Tres ruedas alrededor del perfil de aluminio en el carro del eje X" loading="lazy">
  <figcaption>Detalle del carro. Las tres ruedas lo guían sobre el perfil al desplazarse.</figcaption>
</figure>
</div>

## 05 · Motores y transmisión
<p>Los motores paso a paso permiten dividir el movimiento en pequeños incrementos. Se consideran motores paso a paso NEMA 17. De acuerdo con el diseño mecánico de referencia, el eje X utiliza una banda GT2 de 6 mm con polea de 20 dientes; el eje Y utiliza un husillo Acme T8 con tuerca y cople; y el eje Z utiliza un mecanismo de piñón-cremallera para elevar o bajar el soporte de la herramienta.</p>

<figure class="fer-cnc-figure fer-cnc-figure--small">
  <img src="{{ '/assets/img/cnc/motor-paso-a-paso.webp' | relative_url }}" alt="Motor paso a paso con su soporte, ruedas y cableado" loading="lazy">
  <figcaption>Motor paso a paso montado en su placa, con ruedas guía y cableado.</figcaption>
</figure>

<p>Para que los ejes se desplacen de forma uniforme, los mecanismos deben estar alineados y firmes. También se debe comprobar que no existan obstáculos en el recorrido y que los soportes no se aflojen durante el funcionamiento.</p>

## 06 · Adaptación para el lápiz 3D
<p>Adaptamos el carro del eje Z para sujetar un lápiz 3D mediante una placa adaptadora. X e Y trazan el recorrido sobre la superficie y Z ajusta la altura de la boquilla. El lápiz deposita el filamento a lo largo del recorrido. La sujeción debe evitar que el lápiz gire o se deslice, pero sin bloquear los botones, la ventilación ni la entrada del filamento. La boquilla caliente debe quedar libre y alejada de las piezas impresas.</p>

<p>El lápiz conserva su alimentación y regulación originales. El controlador de la CNC no debe alimentar directamente el calentador ni el motor interno del lápiz: la activación de la extrusión necesita una interfaz compatible y validada.</p>

## 07 · Electrónica y control
<p id="electronica">La propuesta de control utiliza un <strong>Arduino UNO</strong>, una <strong>CNC Shield</strong> y controladores <strong>A4988</strong> para manejar los motores paso a paso. La presentación plantea GRBL 1.1 para interpretar los movimientos y OpenBuilds CONTROL para enviar las trayectorias a la máquina.</p>

<div class="fer-cnc-cards fer-cnc-cards--three">
  <article><span class="fer-cnc-number">01</span><h3>Arduino UNO</h3><p>Recibe las instrucciones y coordina el control de los movimientos.</p>
    <figure class="fer-cnc-figure fer-cnc-figure--small"><img src="{{ '/assets/img/cnc/arduino-uno.webp' | relative_url }}" alt="Arduino UNO conectado por USB" loading="lazy"><figcaption>El Arduino UNO recibe las instrucciones de movimiento desde la computadora.</figcaption></figure>
  </article>
  <article><span class="fer-cnc-number">02</span><h3>CNC Shield y A4988</h3><p>Organizan las conexiones y permiten controlar los motores paso a paso.</p>
    <figure class="fer-cnc-figure fer-cnc-figure--small"><img src="{{ '/assets/img/cnc/cnc-shield-cableada.webp' | relative_url }}" alt="CNC Shield con tres controladores y cables de los motores" loading="lazy"><figcaption>CNC Shield con los controladores y el cableado de los motores de los ejes X, Y y Z.</figcaption></figure>
  </article>
  <article><span class="fer-cnc-number">03</span><h3>GRBL y OpenBuilds CONTROL</h3><p>Permiten enviar trayectorias y comprobar los desplazamientos de los ejes.</p></article>
</div>

<p>El control de movimiento y la extrusión son dos tareas distintas. GRBL estándar no controla un eje E de extrusor como lo haría el firmware de una impresora 3D. Por eso, la activación del lápiz requiere una solución eléctrica independiente y segura, además de pruebas para coordinar el movimiento con la salida del filamento.</p>

<figure class="fer-cnc-figure fer-cnc-figure--small">
  <img src="{{ '/assets/img/cnc/componentes-control.webp' | relative_url }}" alt="Arduino UNO conectado por USB, CNC Shield y finales de carrera" loading="lazy">
  <figcaption>Componentes del control antes del montaje. Se ven el Arduino UNO, la CNC Shield y los interruptores de fin de carrera.</figcaption>
</figure>

### Cambio de motores y CNC Shield

<p>Durante las pruebas tuvimos problemas con los conectores de los motores originales. Los sustituimos por otros motores paso a paso NEMA con un cableado diferente y también cambiamos la CNC Shield. Después de ajustar las conexiones, volvimos a probar el montaje y la CNC funcionó correctamente.</p>

<figure class="fer-cnc-figure fer-cnc-figure--small">
  <img src="{{ '/assets/img/cnc/motor-nema-nuevo.webp' | relative_url }}" alt="Motor paso a paso NEMA de reemplazo con su conector y cableado" loading="lazy">
  <figcaption>Uno de los motores NEMA nuevos, con el conector y el cableado que usamos en el montaje final.</figcaption>
</figure>

### Trayectoria de prueba en OpenBuilds CONTROL

<p>En el editor de G-code se programó un cuadrado de prueba. Los movimientos en X y en Y forman el contorno y el movimiento en Z cambia la altura entre capas. La vista 3D muestra el recorrido antes de enviarlo a la máquina y permite revisar el orden de los movimientos.</p>

<div class="fer-cnc-gallery">
  <figure><img src="{{ '/assets/img/cnc/openbuilds-editor.webp' | relative_url }}" alt="Editor de G-code con los movimientos X, Y y Z de tres capas de prueba" loading="lazy"><figcaption>Editor de G-code. Los desplazamientos de X y Y forman cada cuadrado y Z separa las capas.</figcaption></figure>
  <figure><img src="{{ '/assets/img/cnc/openbuilds-simulacion.webp' | relative_url }}" alt="Vista 3D de OpenBuilds con tres recorridos cuadrados" loading="lazy"><figcaption>Simulación de los recorridos cuadrados en la vista 3D de OpenBuilds CONTROL.</figcaption></figure>
</div>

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

### Pruebas adicionales de la CNC

<p>Estas dos grabaciones documentan otras pruebas de funcionamiento que hicimos durante el proyecto.</p>

<figure class="fer-cnc-video">
  <video controls playsinline muted preload="metadata" aria-label="Prueba adicional de la CNC, grabación 44">
    <source src="{{ '/assets/videos/cnc/prueba-adicional-44.mp4' | relative_url }}" type="video/mp4">
    Tu navegador no puede reproducir este video.
  </video>
  <figcaption>Prueba adicional de la CNC · grabación 44 · sin sonido.</figcaption>
</figure>

<figure class="fer-cnc-video">
  <video controls playsinline muted preload="metadata" aria-label="Prueba adicional de la CNC, grabación 45">
    <source src="{{ '/assets/videos/cnc/prueba-adicional-45.mp4' | relative_url }}" type="video/mp4">
    Tu navegador no puede reproducir este video.
  </video>
  <figcaption>Prueba adicional de la CNC · grabación 45 · sin sonido.</figcaption>
</figure>

### Prueba previa de tiempo por vuelta

<p>Antes del resultado final, cronometramos cuánto tardaba la máquina en completar cada vuelta. El cronómetro mostró un tiempo total de <strong>1 minuto y 18,32 segundos</strong>.</p>

| Vuelta | Tiempo registrado |
| --- | ---: |
| 1 | 31,10 s |
| 2 | 19,34 s |
| 3 | 14,59 s |
| 4 | 13,27 s |

<figure class="fer-cnc-figure fer-cnc-figure--small">
  <img src="{{ '/assets/img/cnc/cronometro-vueltas.webp' | relative_url }}" alt="Cronómetro de la prueba previa con cuatro vueltas y un total de 1 minuto y 18,32 segundos" loading="lazy">
  <figcaption>Registro del cronómetro durante la prueba de tiempo por vuelta.</figcaption>
</figure>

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

<aside class="fer-cnc-closing">
  <p class="fer-cnc-kicker">Cierre del proyecto</p>
  <h2>De una idea a una máquina construida por etapas</h2>
  <p>La CNC reúne diseño, mecánica, electrónica y programación. Cada etapa permitió comprender mejor cómo se conectan estas áreas para transformar instrucciones digitales en movimientos reales y cómo las pruebas ayudan a mejorar un prototipo.</p>
</aside>

<p class="fer-cnc-source"><strong>Referencia de la propuesta:</strong> presentación “CNC + Lápiz 3D” y diseño mecánico de referencia de Huber Giron y Alexandro Lopez-Gonzalez, <a href="https://hubergiron.github.io/cnc/diseno-mecanico-cnc/" target="_blank" rel="noopener">Diseño mecánico CNC</a> (CC BY 4.0). La presentación describe una propuesta de adaptación y señala que el montaje conceptual del lápiz requiere validación con el modelo real.</p>

## 10 · Resultado final
<p id="resultado">En el resultado final se ve la CNC con el lápiz 3D instalado y el montaje en funcionamiento.</p>

<figure class="fer-cnc-figure fer-cnc-figure--small">
  <img src="{{ '/assets/img/cnc/primera-figura.webp' | relative_url }}" alt="Pieza morada de filamento obtenida con el lápiz 3D" loading="lazy">
  <figcaption>Pieza de filamento morado obtenida en la prueba del resultado final.</figcaption>
</figure>

<figure class="fer-cnc-video fer-cnc-video--final">
  <video controls playsinline muted preload="metadata">
    <source src="{{ '/assets/videos/cnc/resultado-final.mp4' | relative_url }}" type="video/mp4">
    Tu navegador no puede reproducir este video.
  </video>
  <figcaption>Registro final del proyecto · 1:02 · sin sonido.</figcaption>
</figure>

<style>
.fer-cnc-materials-wrap{overflow-x:auto;margin:1.2rem 0 2rem;border:1px solid #e9a9c4;border-radius:14px;background:#fff4f8}
.fer-cnc-materials{width:100%;border-collapse:collapse;font-size:.96rem}
.fer-cnc-materials th{background:#ec9abd;color:#441b32;text-align:left;padding:.9rem 1rem}
.fer-cnc-materials td{padding:.85rem 1rem;border-top:1px solid #f2c9dc;vertical-align:middle;color:#49263a;background:#fff4f8}
.fer-cnc-materials tbody tr:nth-child(even) td{background:#fce2ed}
.fer-cnc-material-icon{display:inline-grid;place-items:center;width:42px;height:42px;margin-right:.65rem;border:1px solid #e9b0c8;border-radius:10px;background:#fff;font-size:1.35rem;vertical-align:middle}
.fer-cnc-gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr));gap:1rem;margin:1.2rem 0}
.fer-cnc-gallery figure,.fer-cnc-figure,.fer-cnc-video{margin:0 0 1.25rem}
.fer-cnc-gallery img,.fer-cnc-figure img,.fer-cnc-video video{display:block;width:100%;height:auto;border-radius:10px}
.fer-cnc-gallery img,.fer-cnc-figure img{max-height:410px;object-fit:contain}
.fer-cnc-figure--small{max-width:430px}
.fer-cnc-video{max-width:760px}
.fer-cnc-video video{aspect-ratio:16/9;background:#161218}
.fer-cnc-gallery figcaption,.fer-cnc-figure figcaption,.fer-cnc-video figcaption{margin-top:.55rem;font-size:.9rem}
.fer-cnc-axis-note{margin:1rem 0 1.5rem;padding:1rem 1.2rem;border-left:4px solid #e7b83e;border-radius:8px;background:#fff9e9;color:#51462e;line-height:1.65}
@media(max-width:650px){.fer-cnc-materials{min-width:580px}}
</style>
