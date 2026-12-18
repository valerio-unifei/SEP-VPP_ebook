---
layout: default
title: "12. Qualidade da Energia (QEE) e Transitórios"
nav_order: 13
has_children: false
---

# Capítulo 12 — Qualidade da Energia Elétrica (QEE) e Transitórios Eletromagnéticos

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 12.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo classifica distúrbios de **QEE** em regime permanente e transitório, abordando **harmônicos** e distorção harmônica total ($\text{DHT}_V$), variações de tensão de curta duração (**VTCDs — *sags* e *swells***), flutuação de tensão (***flicker* — $P_{st}$ e $P_{lt}$**), **desequilíbrio de tensão**, além de **transitórios eletromagnéticos** (descargas atmosféricas e manobras), **coordenação de isolamento (NBI/NSI)** e para-raios de óxido de zinco (**ZnO**).

---

## 12.2 Fundamentação Teórica e Modelagem Detalhada

### 12.2.1 Harmônicos e Distorção Harmônica Total ($\text{DHT}_V$)

Uma onda periódica não senoidal pode ser expandida em série de Fourier. A Distorção Harmônica Total de tensão é:

$$\text{DHT}_V = \frac{\sqrt{\sum_{h=2}^{h_{\max}} V_h^2}}{V_1} \times 100\%$$

O valor eficaz verdadeiro (True RMS) é $V_{\text{rms}} = V_1 \sqrt{1 + (\text{DHT}_V/100)^2}$. Cargas não lineares (retificadores, inversores, fornos a arco) injetam correntes harmônicas que elevam perdas em transformadores (efeito *skin* e correntes parasitas) e podem excitar ressonâncias com bancos de capacitores.

![Espectro harmônico e forma de onda distorcida]({{ '/assets/images/fig-cap12-harmonicos.svg' | relative_url }}){: .tech-figure }
*Figura 12.1 — Forma de onda com harmônicos de 5ª (18%) e 7ª (10%) ordens e respectivo espectro de amplitudes ($\text{DHT}_V = 20{,}6\%$).*
{: .fig-caption }

### 12.2.2 VTCDs, *Flicker* e Desequilíbrio

- **VTCDs (PRODIST Módulo 8):** Afundamentos (*sags*, $0{,}1\text{–}0{,}9\text{ pu}$), elevações (*swells*, $> 1{,}1\text{ pu}$) e interrupções ($< 0{,}1\text{ pu}$) com duração entre $1$ ciclo e $3$ minutos.
- **Flutuação de tensão (*flicker*):** Severidade de curta duração $P_{st}$ (janela de 10 min) e longa duração $P_{lt}$ (calculado a partir de 12 valores consecutivos de $P_{st}$):
  $$P_{lt} = \sqrt[3]{\frac{1}{12}\sum_{i=1}^{12} P_{st,i}^3}$$
- **Desequilíbrio de tensão (FD):** Razão entre a componente de sequência negativa ($V_2$) e positiva ($V_1$): $\text{FD} = (V_2/V_1)\times 100\%$.

### 12.2.3 Transitórios, Coordenação de Isolamento (NBI/NSI) e Para-raios de ZnO

Sobretensões transitórias incluem impulsos atmosféricos ($1{,}2/50\ \mu\text{s}$) e de manobra ($250/2500\ \mu\text{s}$). A coordenação de isolamento garante que o nível suportável do equipamento (**NBI** — Nível Básico de Isolamento) supere a tensão residual do para-raios de ZnO ($V_{\text{res}}$) com margem de proteção adequada:

$$M_p = \frac{\text{NBI} - V_{\text{res}}}{V_{\text{res}}} \times 100\% \ge 20\%$$

---

## 12.3 Diagrama em Blocos — Fluxo de Diagnóstico de QEE e Proteção contra Sobretensões

```mermaid
flowchart LR
    DIST["Fontes de Distúrbio<br/>(Cargas Não Lineares, Faltas, Raios)"] --> MEAS["Monitoramento QEE<br/>(Analisador Classe A / Oscilografia)"]
    MEAS --> STAT["Cálculo de Indicadores<br/>(DHTv, VTCD, Pst/Plt, FD)"]
    STAT --> COMP["Verificação Normativa<br/>(PRODIST Módulo 8 / IEEE 519)"]
    COMP --> MIT["Mitigação:<br/>Filtros, STATCOM, ZnO"]
```

---

## 12.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 12.1 (Aplicação Fundamental) — Cálculo de $\text{DHT}_V$ e Tensão True RMS

Uma barra de $13{,}8\text{ kV}$ apresenta fundamental $V_1 = 7{,}967\text{ V}$ (fase-neutro) e harmônicos $V_5 = 350\text{ V}$, $V_7 = 220\text{ V}$ e $V_{11} = 110\text{ V}$. Determine $\text{DHT}_V$ e $V_{\text{rms}}$.

**Resolução:**
1. Raiz da soma quadrática das harmônicas:
   $$V_H = \sqrt{350^2 + 220^2 + 110^2} = \sqrt{122{,}500 + 48{,}400 + 12{,}100} = 427{,}78\text{ V}$$
2. Distorção harmônica total:
   $$\text{DHT}_V = \frac{427{,}78}{7{,}967} \times 100\% = \mathbf{5{,}37\%}$$
3. Tensão eficaz verdadeira:
   $$V_{\text{rms}} = \sqrt{7{,}967^2 + 427{,}78^2} = \mathbf{7{,}978{,}5\text{ V}}$$

**Interpretação:** Apesar do impacto pequeno no valor RMS ($+0{,}14\%$), o valor de $\text{DHT}_V = 5{,}37\%$ já merece atenção em barramentos de média tensão frente aos limites típicos de referência ($5\%$ a $6\%$, dependendo da classe de tensão no PRODIST/IEEE 519).

---

### Exemplo 12.2 (Aplicação Realista / Projeto) — Margem de Proteção com Para-raios de ZnO

Um transformador de $230\text{ kV}$ possui $\text{NBI} = 900\text{ kV}$. Um para-raios de ZnO instalado próximo à bucha de AT apresenta tensão residual de $V_{\text{res}} = 590\text{ kV}$ para surto atmosférico de $10\text{ kA}$ ($8/20\ \mu\text{s}$). Considere uma elevação de $80\text{ kV}$ devido ao comprimento dos cabos de conexão ($L\,di/dt$). Verifique a margem de proteção.

**Resolução:**
1. Tensão efetiva imposta ao transformador:
   $$V_{\text{ef}} = V_{\text{res}} + \Delta V_{\text{cabo}} = 590 + 80 = 670\text{ kV}$$
2. Margem de proteção:
   $$M_p = \frac{900 - 670}{670} \times 100\% = \mathbf{34{,}3\%}$$

**Interpretação:** A margem de $34{,}3\%$ supera confortavelmente o mínimo usual de $20\%$, mas evidencia a importância de manter os cabos de ligação do para-raios o mais curtos e retos possível para reduzir $\Delta V_{\text{cabo}}$.

---

## 12.5 Boas Práticas, Limitações e Armadilhas

- **Ressonância paralela com capacitores:** Bancos de capacitores instalados apenas para correção de fator de potência podem entrar em ressonância com a indutância da rede na frequência da 5ª ou 7ª harmônica.
{: .warning }
- **Medidores não True RMS:** Instrumentos comuns subestimam correntes fortemente distorcidas e podem mascarar sobrecarga de condutores de neutro por harmônicas triplas (3ª, 9ª, 15ª).

---

## 12.6 Exercícios Propostos

1. **(Conceitual)** Explique por que harmônicas de ordem tripla ($3, 9, 15\dots$) se somam aritmeticamente no condutor neutro de sistemas trifásicos a quatro fios.
2. **(Numérico)** Calcule $P_{lt}$ sabendo que, em 12 intervalos de 10 minutos, 8 intervalos tiveram $P_{st} = 0{,}6$ e 4 intervalos tiveram $P_{st} = 1{,}2$.
3. **(Numérico)** No Exemplo 12.2, qual seria o máximo comprimento/indutância adicional permitido ($\Delta V_{\text{cabo}}$) para manter a margem de proteção em exatamente $20\%$?
