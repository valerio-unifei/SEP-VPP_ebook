---
layout: default
title: "5. Eletrônica de Potência Aplicada a SEP"
nav_order: 6
has_children: false
---

# Capítulo 5 — Eletrônica de Potência Aplicada a Sistemas Elétricos

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 5.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo aborda os dispositivos semicondutores de potência (**diodos, tiristores, GTO, IGCT, MOSFET e IGBT**), topologias de conversores (retificadores, inversores, **PWM** e **multiníveis**), aplicações em geração fotovoltaica, eólica e armazenamento, além de controladores **FACTS** (**SVC, STATCOM, TCSC, UPFC**) e transmissão em corrente contínua **HVDC** (**LCC** e **VSC**).

---

## 5.2 Fundamentação Teórica e Modelagem Detalhada

### 5.2.1 Semicondutores de Potência e Conversores

A escolha do semicondutor depende da tensão de bloqueio, corrente nominal e frequência de chaveamento:
- **Diodos e tiristores (SCR):** alta capacidade de potência (kV / kA), comutação natural pela rede (baixa frequência, 50/60 Hz).
- **GTO e IGCT:** desligáveis por porta, usados em acionamentos industriais de média tensão e conversores de grande porte.
- **IGBT:** combina entrada MOS (baixa potência de disparo) com saída bipolar (baixa queda em condução), dominando inversores FV, eólicos, STATCOM e HVDC-VSC (faixa de 1–20 kHz).
- **MOSFET (SiC / GaN):** altíssima frequência de chaveamento com perdas reduzidas, em franca expansão em carregadores rápidos e sistemas BESS.

Para um inversor trifásico de dois níveis com modulação **SPWM** (índice de modulação $m_a \le 1$) e barramento CC $V_{dc}$, a tensão eficaz de linha fundamental é:

$$V_{LL,1} = \frac{\sqrt{3}}{2\sqrt{2}}\,m_a\,V_{dc} \approx 0{,}612\,m_a\,V_{dc}$$

Conversores **multiníveis** (NPC, *Flying Capacitor* e MMC — *Modular Multilevel Converter*) sintetizam tensões em múltiplos degraus, reduzindo drasticamente $dv/dt$ e distorção harmônica.

### 5.2.2 Dispositivos FACTS e Sistemas HVDC

| Tecnologia | Tipo | Função Principal | Vantagem-Chave |
|---|---|---|---|
| **SVC** | Shunt (TCR/TSC) | Controle rápido de tensão/reativos | Custo competitivo em AT |
| **STATCOM** | Shunt (VSC) | Injeção de corrente reativa independente de $V$ | Desempenho superior em afundamentos |
| **TCSC** | Série | Controle de impedância efetiva da linha | Amortecimento e aumento de fluxo |
| **UPFC** | Série + Shunt | Controle simultâneo de $P$, $Q$ e $V$ | Máxima flexibilidade |
| **HVDC-LCC** | Corrente (SCR) | Longas distâncias ponto a ponto | Altíssima potência e baixas perdas |
| **HVDC-VSC** | Tensão (IGBT/MMC) | *Offshore*, redes fracas, *black start* | Controle independente de $P$ e $Q$ |

Para transmissão CC de longa distância em HVDC-LCC, a tensão CC média de uma ponte de 6 pulsos é:

$$V_{dc} = \frac{3\sqrt{2}}{\pi}V_{LL}\cos\alpha - \frac{3}{\pi}\omega L_c I_{dc}$$

onde $\alpha$ é o ângulo de disparo e $L_c$ é a indutância de comutação por fase.

---

## 5.3 Diagrama em Blocos — Elo HVDC-VSC e Controle Desacoplado

```mermaid
flowchart LR
    AC1["Rede CA 1<br/>(Ex.: Parque Eólico Offshore)"] --> CONV1["Retificador MMC/VSC<br/>(Controle Vdc / Q)"]
    CONV1 -->|"V_dc, I_dc"| LINK["Cabo / Linha CC<br/>(±320 kV a ±525 kV)"]
    LINK --> CONV2["Inversor MMC/VSC<br/>(Controle P / Q ou V/f)"]
    CONV2 --> AC2["Rede CA 2<br/>(Sistema Interligado)"]
    CTRL["Controle dq<br/>(PLL + Malhas de Corrente)"] -.-> CONV1
    CTRL -.-> CONV2
```

---

## 5.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 5.1 (Aplicação Fundamental) — Dimensionamento do Barramento CC de Inversor Trifásico

Um inversor trifásico PWM senoidal (SPWM) deve alimentar um barramento de $V_{LL,1} = 380\text{ V}_{\text{rms}}$ em região linear com índice de modulação $m_a = 0{,}90$. Calcule a tensão CC mínima necessária no barramento $V_{dc}$.

**Resolução:**
$$V_{dc} = \frac{V_{LL,1}}{0{,}612\,m_a} = \frac{380}{0{,}612 \times 0{,}90} = \frac{380}{0{,}5508} = \mathbf{689{,}9\text{ V}}$$

**Interpretação:** Na prática, projeta-se o barramento em torno de $700\text{–}750\text{ V}_{dc}$ para compensar quedas nos filtros LCL e permitir pequena margem de regulação sem entrar em sobremodulação (que elevaria harmônicos de baixa ordem).

---

### Exemplo 5.2 (Aplicação Realista / Projeto) — Tensão CC em Elo HVDC-LCC de 6 Pulsos

Uma ponte retificadora HVDC de 6 pulsos é alimentada por transformador com $V_{LL} = 200\text{ kV}$, opera com ângulo de disparo $\alpha = 15^\circ$, reatância de comutação $X_c = \omega L_c = 12\ \Omega$ e conduz $I_{dc} = 1{,}5\text{ kA}$. Calcule $V_{dc}$ e a potência CC transmitida $P_{dc}$.

**Resolução:**
1. Tensão CC a vazio:
   $$V_{dc0} = \frac{3\sqrt{2}}{\pi}(200)\cos(15^\circ) = 1{,}3505 \times 200 \times 0{,}9659 = 260{,}9\text{ kV}$$
2. Queda por comutação:
   $$\Delta V_c = \frac{3}{\pi} X_c I_{dc} = \frac{3}{\pi}(12)(1{,}5) = 17{,}19\text{ kV}$$
3. Tensão e potência efetivas:
   $$V_{dc} = 260{,}9 - 17{,}19 = \mathbf{243{,}7\text{ kV}}$$
   $$P_{dc} = V_{dc}\,I_{dc} = 243{,}7 \times 1{,}5 = \mathbf{365{,}6\text{ MW}}$$

**Interpretação:** Em estações reais de 12 pulsos, duas pontes de 6 pulsos (ligadas a trafos $\text{Y}\text{–Y}$ e $\text{Y}\text{–}\Delta$) são colocadas em série para dobrar a tensão CC e cancelar os harmônicos de 5ª e 7ª ordens no lado CA.

---

## 5.5 Boas Práticas, Limitações e Armadilhas

- **STATCOM vs. SVC em subtensão:** A potência reativa de um SVC cai com $V^2$ ($Q \propto V^2$), enquanto um STATCOM entrega corrente nominal mesmo em tensões muito baixas ($Q \propto V$), sendo muito mais eficaz contra colapso de tensão.
{: .important }
- **Falha de comutação em HVDC-LCC:** Afundamentos de tensão no lado inversor podem provocar falha de comutação; HVDC-VSC elimina esse problema por utilizar IGBTs com desligamento controlado.

---

## 5.6 Exercícios Propostos

1. **(Conceitual)** Compare as perdas e a complexidade de filtro harmônico entre um inversor de 2 níveis e um conversor multinível modular (MMC).
2. **(Numérico)** Calcule a tensão CC de um retificador de 12 pulsos composto por duas pontes idênticas às do Exemplo 5.2, e a potência total transmitida.
3. **(Numérico)** Qual seria a corrente reativa injetada por um STATCOM de $\pm 100\text{ Mvar}$ operando em uma barra cuja tensão caiu para $0{,}70\text{ pu}$? Compare com um SVC de mesma potência nominal.
