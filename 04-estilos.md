
<style>
.fer-cubo-materials-wrap{overflow-x:auto;margin:1.2rem 0 2rem;border:1px solid #eadfe3;border-radius:14px;background:#fff}
.fer-cubo-materials{width:100%;border-collapse:collapse;font-size:.96rem}
.fer-cubo-materials th{background:#f2b4c5;color:#513b45;text-align:left;padding:.9rem 1rem}
.fer-cubo-materials td{padding:.9rem 1rem;border-top:1px solid #eee5e8;vertical-align:middle}
.fer-cubo-materials tbody tr:nth-child(even){background:#fff9fb}
.fer-cubo-material-icon{display:inline-flex;align-items:center;justify-content:center;width:48px;height:48px;margin-right:.7rem;border:1px solid #f0dce3;border-radius:12px;background:#fff3f7;font-size:1.45rem;vertical-align:middle}
@media(max-width:650px){.fer-cubo-materials{min-width:620px}}
</style>
---
layout: default
title: Cubo en SolidWorks
nav_order: 5
---

<p class="fer-page-label">Proyecto 03 · Diseño y fabricación</p>

# Cubo en SolidWorks

<p class="fer-page-intro">Del diseño de las piezas al corte láser de un cubo en madera MDF.</p>

<div class="fer-project-meta"><span>SolidWorks</span><span>DXF y PDF</span><span>Glowforge</span><span>Corte láser</span><span>Madera MDF</span></div>


## Lo que utilizamos
<p>Para realizar el cubo utilizamos materiales, herramientas y programas que nos permitieron pasar del diseño digital a la fabricación física. Aquí se muestra cada elemento y la función que tuvo durante la práctica.</p>

<div class="fer-cubo-materials-wrap">
<table class="fer-cubo-materials">
<thead><tr><th>Material</th><th>Cantidad</th><th>Uso</th></tr></thead>
<tbody>
<tr><td><span class="fer-cubo-material-icon" aria-hidden="true">🪵</span><strong>Madera MDF</strong></td><td>Según las piezas</td><td>Material utilizado para cortar las caras y formar el cubo.</td></tr>
<tr><td><span class="fer-cubo-material-icon" aria-hidden="true">💻</span><strong>Computadora</strong></td><td>1</td><td>Diseñar las caras del cubo y preparar los archivos para fabricación.</td></tr>
<tr><td><span class="fer-cubo-material-icon" aria-hidden="true">📐</span><strong>SolidWorks</strong></td><td>1 programa</td><td>Crear los diseños de las caras con sus medidas y uniones.</td></tr>
<tr><td><span class="fer-cubo-material-icon" aria-hidden="true">📄</span><strong>Archivos DXF y PDF</strong></td><td>2 formatos</td><td>Exportar y convertir el diseño para utilizarlo en el proceso de corte.</td></tr>
<tr><td><span class="fer-cubo-material-icon" aria-hidden="true">✂️</span><strong>Cortadora láser Glowforge</strong></td><td>1</td><td>Seguir los contornos del archivo y cortar las piezas en MDF.</td></tr>
</tbody>
</table>
</div>

## El propósito de la práctica

En esta práctica utilizamos SolidWorks para diseñar las piezas de un cubo que después se fabricó con una cortadora láser. El objetivo fue aprender a trabajar con el programa, preparar un archivo para corte y conocer cómo un diseño digital puede convertirse en un objeto físico.

Para fabricar las caras del cubo usamos madera MDF, un material que se utiliza en este tipo de trabajos porque permite obtener cortes definidos y piezas con buena precisión. Además de dibujar la forma, era importante considerar las medidas y la manera en que cada pieza se uniría con las demás.

## El diseño de las piezas

Primero realizamos en SolidWorks el diseño de las caras que formarían el cubo, tomando como referencia las medidas de 50 × 50 mm indicadas para la actividad. En cada dibujo se definieron el contorno y las partes necesarias para unir las piezas entre sí.

Este proceso me ayudó a entender que diseñar una pieza no consiste solamente en darle una forma. Las dimensiones y las uniones también influyen en cómo quedará el objeto al fabricarlo, por eso deben pensarse desde el inicio y no hasta el momento de armarlo.

<div class="fer-gallery fer-cubo-designs">
<figure class="fer-cubo-figure ">
  <a href="{{ '/assets/img/cubo/diseno-cara-1.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/cubo/diseno-cara-1.png' | relative_url }}" alt="Croquis de una cara del cubo con sus medidas en SolidWorks" loading="lazy"></a>
  <figcaption>Diseño de la primera cara y sus uniones.</figcaption>
</figure>
<figure class="fer-cubo-figure ">
  <a href="{{ '/assets/img/cubo/diseno-cara-2.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/cubo/diseno-cara-2.png' | relative_url }}" alt="Diseño de otra cara del cubo con medidas y ajustes para las uniones" loading="lazy"></a>
  <figcaption>Diseño de otra cara para completar el ensamble.</figcaption>
</figure>
</div>

Una vez terminado el diseño, lo exportamos en formato **DXF** y después lo convertimos a **PDF** con un convertidor. De esta manera obtuvimos un archivo compatible con **Glowforge**, el programa que utilizamos para enviar el diseño a la cortadora láser.

Antes de realizar el corte, revisamos que las medidas, las líneas y la escala del archivo fueran correctas. Esta revisión nos ayudó a comprobar que el diseño conservara las dimensiones previstas y a evitar errores al fabricar las piezas.

<div class="fer-gallery fer-cubo-designs">
<figure class="fer-cubo-figure ">
  <a href="{{ '/assets/img/cubo/contorno-corte.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/cubo/contorno-corte.png' | relative_url }}" alt="Contorno de una cara del cubo preparado para corte" loading="lazy"></a>
  <figcaption>Contorno de la pieza en el archivo para corte.</figcaption>
</figure>
<figure class="fer-cubo-figure ">
  <a href="{{ '/assets/img/cubo/preparacion-glowforge.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/cubo/preparacion-glowforge.png' | relative_url }}" alt="Caras del cubo y configuración del trabajo en Glowforge" loading="lazy"></a>
  <figcaption>Preparación del diseño en Glowforge antes de cortar.</figcaption>
</figure>
</div>

## La fabricación en MDF

Después de preparar el archivo, las piezas se fabricaron con ayuda de la cortadora láser. El equipo siguió los contornos del diseño para cortar las caras del cubo en la madera MDF.

Durante esta parte de la práctica conocimos el funcionamiento de la máquina y la relación entre el archivo digital y el material. También comprendí que la precisión del diseño y el grosor del MDF son aspectos importantes para que las piezas puedan unirse de la manera prevista.

<figure class="fer-cubo-figure fer-cubo-wide">
  <a href="{{ '/assets/img/cubo/piezas-mdf.png' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/img/cubo/piezas-mdf.png' | relative_url }}" alt="Caras del cubo cortadas en madera MDF" loading="lazy"></a>
  <figcaption>Las caras del cubo después del corte láser.</figcaption>
</figure>

### El corte en video

En este video se puede observar cómo la cortadora láser sigue el contorno de una de las piezas sobre la madera MDF.

<figure class="fer-cubo-figure fer-cubo-video">
  <video controls playsinline preload="metadata" poster="{{ '/assets/img/cubo/corte-laser.jpg' | relative_url }}">
    <source src="{{ '/assets/videos/cubo-corte-laser.mp4' | relative_url }}" type="video/mp4">
    Tu navegador no permite reproducir este video. Puedes abrirlo con el enlace de abajo.
  </video>
  <figcaption>Proceso de corte de las piezas del cubo.</figcaption>
</figure>

[Abrir el video del corte láser]({{ '/assets/videos/cubo-corte-laser.mp4' | relative_url }})

## El cubo terminado

Después del corte, unimos las caras de MDF para formar el cubo. En la fotografía se aprecia el resultado final y cómo las uniones de los bordes permiten ensamblar las piezas.

<figure class="fer-cubo-figure fer-cubo-final">
  <a href="{{ '/assets/img/cubo/cubo-terminado.png' | relative_url }}" target="_blank" rel="noopener"><span class="fer-cube-crop"><img src="{{ '/assets/img/cubo/cubo-terminado.png' | relative_url }}" alt="Cubo terminado y ensamblado en madera MDF" loading="lazy"></span></a>
  <figcaption>Resultado final: el cubo de MDF armado.</figcaption>
</figure>

## Lo que aprendí

Esta actividad me permitió conocer el proceso completo, desde el diseño de una pieza hasta su fabricación. Aprendí a utilizar SolidWorks y a preparar el diseño en DXF y PDF para trabajarlo en Glowforge. También vi cómo la cortadora láser transforma los contornos del dibujo en piezas reales.

Lo que más me dejó esta práctica fue entender que cada etapa depende de la anterior. Un diseño con medidas claras y un archivo bien preparado ayudan a que el trabajo de fabricación sea más ordenado.
