# Retro Online Hub — Releases

Este repositorio **solo publica instaladores firmados** del launcher Retro Online Hub
(nombre provisional) y el archivo `latest.json` que usa su actualizador automático.
No contiene código fuente, juegos, ROM, BIOS ni recursos de terceros.

## Estado

Todavía no hay versiones publicadas.

## Verificación

- Cada instalador va acompañado de un archivo `.sig`. El launcher instalado comprueba esa
  firma con la clave pública incluida en su binario **antes** de aplicar una actualización;
  una actualización sin firma válida se rechaza.
- Los paquetes de juegos que gestione el launcher usan firmas Ed25519 independientes
  y se verifican archivo por archivo (SHA-256).

## Qué no se publica aquí

Nada que requiera copias de juegos: cada jugador aporta su propia copia legítima cuando
un juego la necesita. El launcher es gratuito, sin anuncios ni compras.
