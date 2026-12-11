---
title: Pedal de boost baseado no MXR MicroAmp
slug: boost-microamp
ordem: 1
status: Em andamento
inicio: dezembro de 2026
resumo: Boost limpo com um amplificador operacional, projetado como plataforma para overdrive e distorção na mesma PCB.
ferramentas: [KiCad, LTspice, TL071, PCB 2 camadas]
repositorio: "https://github.com/EricFellip/boost-microamp"
# imagem: /assets/img/boost-render.png   # descomente quando tiver o render 3D
---

## Objetivo

Construir um boost limpo baseado no MXR MicroAmp, documentado do esquemático à placa testada. A PCB tem footprints opcionais para diodos de ceifamento e filtros, então a mesma placa vira um overdrive ou uma distorção.

## Especificações de projeto

| Parâmetro | Valor calculado | Valor medido |
| --- | --- | --- |
| Ganho máximo | 20,8× (26,4 dB) | — |
| Ganho mínimo | 1,06× (0,5 dB) | — |
| Impedância de entrada | ≈ 6,8 MΩ | — |
| Impedância de saída | ≈ 539 Ω | — |
| Resposta em frequência | Plana de 20 Hz a 20 kHz | — |
| Alimentação | 9 V, centro negativo | — |

A coluna "Valor medido" é preenchida depois dos testes.

## Etapas

1. Esquemático e simulação
2. Layout da PCB
3. Fabricação
4. Montagem e testes
5. Gabinete
6. Versão overdrive

## Referências

- [Análise do MXR MicroAmp, ElectroSmash](https://www.electrosmash.com/mxr-microamp)
- [Análise do Tube Screamer, ElectroSmash](https://www.electrosmash.com/tube-screamer-analysis)
