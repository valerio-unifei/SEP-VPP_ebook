---
layout: default
title: "18. Grid-Forming e Baixa Inércia"
nav_order: 19
has_children: false
---

# Capítulo 18 — *Grid-Forming*, *Black Start* com Renováveis e Baixa Inércia

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 18.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo aborda a física da **baixa inércia** e a **taxa de variação da frequência (RoCoF)**, a diferença fundamental entre inversores ***grid-following* (GFL)** e ***grid-forming* (GFM)**, conceitos de **inércia sintética** e **máquina síncrona virtual (VSM)**, procedimentos de ***black start* com sistemas BESS** e interações subsíncronas de controle (**SSCI**).

---

## 18.2 Fundamentação Teórica e Modelagem Detalhada

### 18.2.1 Física da Baixa Inércia e RoCoF

Em uma perda súbita de geração $\Delta P$, antes que os reguladores de velocidade reajam, o desequilíbrio é absorvido exclusivamente pela energia cinética rotacional armazenada nas máquinas síncronas. A taxa inicial de variação da frequência (**RoCoF** — *Rate of Change of Frequency*) é:

$$\text{RoCoF} = \left.\frac{df}{dt}\right|_{t=0^+} = \frac{\Delta P}{2 H_{\text{sys}} S_{\text{sys}}}\,f_n \quad [\text{Hz/s}]$$

onde $H_{\text{sys}}$ é a constante de inércia equivalente do sistema (s) e $S_{\text{sys}}$ a capacidade síncrona girante (MVA). Quanto menor a inércia equivalente, maior o $|\text{RoCoF}|$ e mais profundo o *nadir* de frequência.

![Resposta dinâmica de frequência: SG vs GFL vs GFM]({{ '/assets/images/fig-cap18-inercia-gfm.svg' | relative_url }}){: .tech-figure }
*Figura 18.1 — Resposta dinâmica de frequência pós-contingência comparando sistema clássico (alta inércia), predomínio de inversores GFL (baixa inércia) e inversor Grid-Forming / VSM acoplado a BESS.*
{: .fig-caption }

### 18.2.2 Controle *Grid-Following* (GFL) vs. *Grid-Forming* (GFM)

| Característica | *Grid-Following* (GFL) | *Grid-Forming* (GFM) |
|---|---|---|
| Comportamento equivalente | Fonte de corrente controlada | Fonte de tensão controlada |
| Sincronismo | Depende de PLL e rede forte | Autosincronismo (*droop* / VSM) |
| Operação em ilha / *black start* | Não suporta sozinho | Suporta integralmente |
| Estabilidade em baixo SCR | Pode oscilar/instabilizar | Estável mesmo em redes muito fracas |

Na **Máquina Síncrona Virtual (VSM)**, o inversor emula a equação de oscilação de um gerador síncrono no software de controle:

$$J_v\frac{d\omega_v}{dt} = P_{\text{ref}} - P_e - D_v(\omega_v - \omega_n)$$

### 18.2.3 *Black Start* com BESS e Interações Subsíncronas (SSCI)

Baterias (BESS) com inversores GFM conseguem energizar transformadores e cabos gradualmente (*soft-start* / rampa de tensão) para evitar correntes de *inrush* excessivas durante um *black start*. Por outro lado, o acoplamento rápido entre controles de inversores/PLL e linhas compensadas em série pode gerar **SSCI (*Sub-Synchronous Control Interaction*)** em frequências abaixo da fundamental (tipicamente $5\text{–}45\text{ Hz}$).

---

## 18.3 Diagrama em Blocos — Controle *Grid-Forming* (VSM) em BESS

```mermaid
flowchart LR
    REF["Pref, Qref, Vref<br/>(Despacho / VPP)"] --> VSM["Emulador VSM<br/>(Inércia Virtual Jv + Droop Dv)"]
    VSM -->|"θv, Eref"| VCTRL["Malhas Internas<br/>(Tensão + Corrente + Limitação)"]
    VCTRL --> PWM["Inversor VSC<br/>(BESS / Renováveis)"]
    PWM --> GRID["Rede / Microgrid<br/>(Conectada ou Ilhada)"]
    GRID -->|"P, Q medidos"| VSM
```

---

## 18.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 18.1 (Aplicação Fundamental) — Cálculo do RoCoF Inicial

Um sistema de $60\text{ Hz}$ possui capacidade síncrona online $S_{\text{sys}} = 20{,}000\text{ MVA}$ com inércia média $H_{\text{sys}} = 4{,}0\text{ s}$. Ocorre o desligamento intempestivo de uma usina gerando $\Delta P = -1{,}200\text{ MW}$. Calcule o RoCoF inicial. Se metade das usinas síncronas for substituída por inversores GFL (caindo $H_{\text{sys}}$ efetivo para $2{,}0\text{ s}$), qual será o novo RoCoF?

**Resolução:**
1. Cenário original ($H = 4{,}0\text{ s}$):
   $$\text{RoCoF}_1 = \frac{-1{,}200}{2 \times 4{,}0 \times 20{,}000} \times 60 = \mathbf{-0{,}45\text{ Hz/s}}$$
2. Cenário de baixa inércia ($H = 2{,}0\text{ s}$):
   $$\text{RoCoF}_2 = \frac{-1{,}200}{2 \times 2{,}0 \times 20{,}000} \times 60 = \mathbf{-0{,}90\text{ Hz/s}}$$

**Interpretação:** O RoCoF dobra em módulo, podendo disparar relés anti-ilhamento (81R) ajustados em $-0{,}5\text{ Hz/s}$ e causar desligamento em cascata de GD.

---

### Exemplo 18.2 (Aplicação Realista / Projeto) — Energia e Potência de BESS para Reserva de Inércia Rápida

Um sistema precisa limitar o afundamento de frequência fornecendo $\Delta P_{\text{BESS}} = 100\text{ MW}$ durante uma janela transitória de $60\text{ s}$ após contingências. Considerando rendimento de descarga do inversor/bateria de $92\%$ e faixa útil de estado de carga (SoC) de $80\%$, estime a capacidade energética mínima nominal do BESS (em MWh) dedicada a essa função.

**Resolução:**
1. Energia útil entregue à rede no evento:
   $$E_{\text{útil}} = 100\text{ MW} \times \frac{60}{3{,}600}\text{ h} = 1{,}667\text{ MWh}$$
2. Capacidade nominal mínima (considerando rendimento e SoC):
   $$E_{\text{nom}} = \frac{1{,}667}{0{,}92 \times 0{,}80} = \mathbf{2{,}26\text{ MWh}}$$

**Interpretação:** Em projetos reais, o BESS é dimensionado para serviços múltiplos (arbitragem, *peak shaving*, regulação de frequência), resultando normalmente em razão energia/potência de 1h a 4h ($100\text{–}400\text{ MWh}$), embora a função de inércia pura exija apenas poucos MWh com **altíssima capacidade de potência instantânea**.

---

## 18.5 Boas Práticas, Limitações e Armadilhas

- **Limitação térmica de corrente em inversores:** Diferente de geradores síncronos (que suportam $5\text{–}8\text{ pu}$ de corrente de falta por curtos instantes), inversores GFM geralmente limitam a corrente em $1{,}1\text{–}1{,}5\text{ pu}$, exigindo algoritmos cuidadosos de limitação virtual de impedância durante faltas.
{: .important }
- **Proteção contra RoCoF:** Deve ser revisada e compatibilizada com os novos limites de suportabilidade da rede (*fault ride-through*).

---

## 18.6 Exercícios Propostos

1. **(Conceitual)** Por que um inversor *grid-following* (GFL) típico não consegue executar *black start* de uma rede desenergizada?
2. **(Numérico)** No Exemplo 18.1, qual valor mínimo de $H_{\text{sys}}$ é necessário para manter $|\text{RoCoF}| \le 0{,}30\text{ Hz/s}$ na perda de $1{,}200\text{ MW}$?
3. **(Conceitual)** Explique o risco de interação subsíncrona (SSCI) entre parques eólicos tipo 3 (DFIG) e linhas compensadas em série.
