---
layout: default
title: Máquina CNC
nav_order: 7
---

<p class="fer-page-label">Proyecto · Automatización y fabricación</p>

# Máquina CNC

<p class="fer-page-intro">Una máquina de tres ejes adaptada para dibujar con un lápiz 3D, combinando movimiento controlado, electrónica y fabricación.</p>

<div class="fer-project-meta"><span>Arduino</span><span>CNC Shield</span><span>3 ejes</span><span>Motores NEMA 17</span><span>Lápiz 3D</span></div>

## El proyecto

Este proyecto consiste en trabajar con una máquina CNC de tres ejes y adaptarla para utilizar un lápiz 3D en lugar de un lápiz convencional. La idea es aprovechar los movimientos de la máquina para guiar la herramienta y realizar un dibujo, en este caso un corazón.

## ¿Cómo funciona?

La máquina utiliza motores paso a paso para mover sus ejes. El Arduino recibe las instrucciones de movimiento y, junto con la CNC Shield y los controladores de los motores, permite coordinar los desplazamientos.

La modificación principal es sustituir la herramienta de dibujo original por un lápiz 3D con filamento, de manera que la máquina pueda trazar el diseño mientras deposita material.

## Componentes principales

- **Arduino:** recibe y ejecuta las instrucciones de control.
- **CNC Shield:** facilita las conexiones entre la placa, los controladores y los motores.
- **Motores NEMA 17:** generan el movimiento de los ejes.
- **Lápiz 3D:** deposita filamento para realizar el dibujo.
- **Estructura CNC de tres ejes:** sostiene y guía el sistema de movimiento.

## Adaptación de la herramienta

En lugar de utilizar un lápiz para marcar el recorrido, se colocó un lápiz 3D. Esta adaptación requiere sujetarlo firmemente, revisar su posición y considerar que el filamento necesita calentarse y salir de manera constante durante el trazado.

## Pruebas y ajustes

Durante las pruebas es importante revisar que los motores se muevan en la dirección correcta, que los ejes no se traben y que la herramienta esté bien sujeta. También se deben ajustar los parámetros de movimiento y comprobar el recorrido antes de comenzar a extruir filamento.

## Objetivo del dibujo

El propósito es programar un recorrido que permita a la máquina dibujar un corazón, observando cómo se coordinan los tres ejes y cómo las instrucciones digitales se convierten en movimiento físico.

## Lo que estoy aprendiendo

Este proyecto reúne conocimientos de electrónica, programación y mecánica. Me permite entender mejor cómo se controlan los motores paso a paso, cómo se organiza el movimiento de una máquina CNC y cómo una modificación en la herramienta puede cambiar la función de un sistema.
