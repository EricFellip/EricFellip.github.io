---
title: "Anatomia de um boost: como funciona o MXR MicroAmp"
resumo: O circuito que serve de base para quase todo pedal com amplificador operacional, bloco por bloco.
serie: Eletrônica analógica com pedais de guitarra
projeto: boost-microamp
math: true
---

<!--
RASCUNHO. Esta pasta (_drafts) não é publicada.
Para publicar: reescreva com as suas palavras, troque os TODO pelas suas
imagens e medições e mova o arquivo para _posts/ com a data no nome,
por exemplo _posts/2027-01-12-anatomia-de-um-boost.md
-->

TODO: abertura com as suas palavras. Por que começar por um boost?

## O circuito em quatro blocos

TODO: imagem do esquemático (exportada do KiCad para assets/img/).

1. **Alimentação:** R7 e R8 dividem os 9 V em 4,5 V, que funciona como terra virtual do sinal.
2. **Entrada:** R2 polariza a entrada não inversora em 4,5 V, e R1 evita o estalo ao ligar.
3. **Ganho:** um amplificador operacional em configuração não inversora.
4. **Saída:** R9 e R10 limitam a corrente e C5 bloqueia a componente contínua.

## O ganho

$$
G_v = \left(1 + \frac{R_4}{R_5 + R_6}\right) \cdot \frac{R_{10}}{R_9 + R_{10}}
$$

Com R4 = 56 kΩ, R6 = 2,7 kΩ, R9 = 470 Ω e R10 = 10 kΩ, o ganho vai de cerca de 1,06× (potenciômetro no máximo) a 20,8× (potenciômetro em zero).

TODO: gráfico do ganho em função da posição de R5 e a explicação do potenciômetro log reverso.

## Por que a resposta é plana

TODO: tabela dos filtros e o resultado da simulação no LTspice.

## O que medi na bancada

TODO: medições comparadas com o calculado.

## O que vem depois

TODO: como esta mesma placa vira um overdrive.
