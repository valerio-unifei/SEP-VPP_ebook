---
layout: default
title: "4. Estabilidade e Dinâmica II"
nav_order: 5
has_children: false
---

# Capítulo 4 — Estabilidade e Dinâmica de Sistemas Elétricos II

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 4.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo expande a análise dinâmica para **sistemas multimáquina**, formulando o problema como um sistema **diferencial-algébrico (DAE)**, aplicando linearização e análise modal (**autovalores**), apresentando modelos padronizados de máquinas síncronas e turbinas, **regulação de frequência** (estatismo e modo isócrono), o impacto de fontes baseadas em inversores (**IBR** — eólica e fotovoltaica) e a **estabilidade de tensão** por meio das curvas **P–V** e **Q–V**.

---

## 4.2 Fundamentação Teórica e Modelagem Detalhada

### 4.2.1 Sistemas Multimáquina, Modelo DAE e Autovalores

Um sistema elétrico com múltiplos geradores e cargas é descrito por um sistema diferencial-algébrico não linear:

$$\dot{\mathbf{x}} = \mathbf{f}(\mathbf{x}, \mathbf{y}), \qquad \mathbf{0} = \mathbf{g}(\mathbf{x}, \mathbf{y})$$

onde $\mathbf{x}$ contém as variáveis de estado dinâmicas (ângulos $\delta$, velocidades $\omega$, fluxos internos, estados de AVR/PSS/turbinas) e $\mathbf{y}$ contém as variáveis algébricas da rede (tensões $V$ e ângulos $\theta$ das barras).

Linearizando em torno de um ponto de equilíbrio $(\mathbf{x}_0, \mathbf{y}_0)$ e eliminando $\Delta\mathbf{y}$ (assumindo $\mathbf{g}_y$ não singular), obtém-se a matriz de estado reduzida:

$$\Delta\dot{\mathbf{x}} = \mathbf{A}_{\text{sys}}\,\Delta\mathbf{x}, \qquad \mathbf{A}_{\text{sys}} = \mathbf{f}_x - \mathbf{f}_y\mathbf{g}_y^{-1}\mathbf{g}_x$$

Para cada par complexo de autovalores $\lambda = \sigma \pm j\omega_d$:
- **Estabilidade de pequenos sinais:** todos os modos devem ter $\sigma < 0$.
- **Frequência de oscilação (Hz):** $f = \frac{\omega_d}{2\pi}$.
- **Taxa de amortecimento:** $\zeta = \frac{-\sigma}{\sqrt{\sigma^2 + \omega_d^2}}$ (em sistemas de potência, busca-se tipicamente $\zeta \ge 5\%$).

### 4.2.2 Regulação Primária de Frequência (Estatismo e Modo Isócrono)

No modo de **estatismo (*droop*)** com regulação $R$ (tipicamente $4\%$ a $5\%$), múltiplas máquinas compartilham variações de carga de forma estável:

$$\Delta P_m = -\frac{1}{R}\,\Delta f \quad [\text{pu}]$$

No **modo isócrono**, o regulador integra o erro de frequência até restaurar $\Delta f = 0$; apenas uma unidade ou sistema equivalente de referência deve operar em modo isócrono em uma ilha elétrica para evitar disputa de carga.

### 4.2.3 Estabilidade de Tensão: Curvas P–V e Q–V

Para uma linha puramente reativa ($X$) ligando uma fonte $E$ a uma carga com fator de potência constante ($\tan\phi = Q/P$), a máxima potência ativa transferível ocorre no **ponto de nariz** da curva P–V:

$$P_{\max} = \frac{E^2}{2X}\left(\sqrt{1+\tan^2\phi} - \tan\phi\right)$$

Aumentar a potência reativa capacitiva local (ou compensar via STATCOM/banco de capacitores) desloca o ponto de nariz para a direita, elevando a margem de estabilidade de tensão.

![Curvas P-V para Diferentes Fatores de Potência]({{ '/assets/images/fig-cap04-curva-pv.svg' | relative_url }}){: .tech-figure }
*Figura 4.1 — Curvas P–V (nariz) mostrando o aumento da máxima transferibilidade $P_{\max}$ com fator de potência capacitivo.*
{: .fig-caption }

---

## 4.3 Diagrama em Blocos — Análise Modal e Estabilidade de Tensão

```mermaid
flowchart LR
    A["Modelo DAE Multimáquina<br/>(Geradores, Turbinas, IBR, Rede)"] --> B["Ponto de Equilíbrio<br/>(Fluxo de Potência)"]
    B --> C["Linearização<br/>(Asys = fx - fy gy⁻¹ gx)"]
    C --> D["Autovalores λ = σ ± jωd<br/>(Amortecimento ζ)"]
    B --> E["Continuação CPF<br/>(Curvas P–V e Q–V)"]
    D --> F["Ajuste de PSS /<br/>Controles de IBR"]
    E --> G["Margem de Carregamento e<br/>Compensação Reativa"]
```

---

## 4.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 4.1 (Aplicação Fundamental) — Análise de Autovalor Eletromecânico

Um estudo linearizado em um sistema interligado identificou um modo interárea com autovalor $\lambda = -0{,}22 \pm j3{,}80\text{ s}^{-1}$. Determine a frequência de oscilação, a taxa de amortecimento $\zeta$ e o tempo necessário para a amplitude cair a $5\%$ do valor inicial.

**Resolução:**
1. Frequência de oscilação:
   $$f = \frac{\omega_d}{2\pi} = \frac{3{,}80}{2\pi} = \mathbf{0{,}605\text{ Hz}}$$
2. Taxa de amortecimento:
   $$|\lambda| = \sqrt{(-0{,}22)^2 + (3{,}80)^2} = 3{,}806\text{ s}^{-1}$$
   $$\zeta = \frac{-(-0{,}22)}{3{,}806} = 0{,}0578 = \mathbf{5{,}78\%}$$
3. Decaimento da envoltória ($e^{\sigma t} = 0{,}05$):
   $$t = \frac{\ln(0{,}05)}{-0{,}22} = \frac{-2{,}9957}{-0{,}22} = \mathbf{13{,}62\text{ s}}$$

**Interpretação:** Trata-se de um modo interárea típico ($0{,}1\text{–}0{,}8\text{ Hz}$). Embora $\zeta = 5{,}78\%$ atenda ao critério mínimo usual de $5\%$, a margem é modesta; reforços de PSS ou controle de amortecimento em dispositivos FACTS/VSC são recomendáveis.

---

### Exemplo 4.2 (Aplicação Realista / Projeto) — Divisão de Carga por Estatismo

Dois geradores operam em paralelo em uma rede de $60\text{ Hz}$:
- Gerador 1: $S_{n1} = 200\text{ MVA}$, estatismo $R_1 = 4\%$.
- Gerador 2: $S_{n2} = 100\text{ MVA}$, estatismo $R_2 = 5\%$.

Se ocorrer um aumento súbito de carga de $\Delta P_L = 45\text{ MW}$, determine a variação de frequência em regime permanente $\Delta f$ e a parcela assumida por cada unidade.

**Resolução:**
1. Em pu na própria base de cada máquina, $\Delta P_{m1} = -\frac{S_{n1}}{R_1}\frac{\Delta f}{f_n}$ e $\Delta P_{m2} = -\frac{S_{n2}}{R_2}\frac{\Delta f}{f_n}$.
2. Somando as contribuições para atender $+45\text{ MW}$:
   $$45 = -\left(\frac{200}{0{,}04} + \frac{100}{0{,}05}\right)\frac{\Delta f}{60} = -(5{,}000 + 2{,}000)\frac{\Delta f}{60}$$
   $$\Delta f = -\frac{45 \times 60}{7{,}000} = \mathbf{-0{,}3857\text{ Hz}} \implies f = 59{,}61\text{ Hz}$$
3. Parcela de cada gerador:
   $$\Delta P_1 = 5{,}000 \times \frac{0{,}3857}{60} = \mathbf{32{,}14\text{ MW}}, \qquad \Delta P_2 = 2{,}000 \times \frac{0{,}3857}{60} = \mathbf{12{,}86\text{ MW}}$$

**Verificação:** $32{,}14 + 12{,}86 = 45{,}00\text{ MW}$. O gerador 1 assume $71{,}4\%$ da carga adicional porque possui maior potência nominal e menor estatismo ($4\%$ vs. $5\%$).

---

## 4.5 Boas Práticas, Limitações e Armadilhas

- **Ponto de nariz e singularidade:** Na curva P–V, a matriz Jacobiana torna-se singular exatamente em $P_{\max}$, exigindo métodos de fluxo de potência continuado (CPF) para traçar o ramo inferior instável.
{: .important }
- **Penetração de IBRs:** Inversores seguem a rede (*grid-following*) via PLL e não fornecem inércia natural, podendo degradar tanto a estabilidade angular quanto o amortecimento em redes fracas (baixo SCR).

---

## 4.6 Exercícios Propostos

1. **(Conceitual)** Diferencie estabilidade angular, estabilidade de frequência e estabilidade de tensão segundo a classificação clássica IEEE/CIGRÉ.
2. **(Numérico)** Calcule $P_{\max}$ para o sistema da Figura 4.1 ($E = 1{,}0\text{ pu}$, $X = 0{,}5\text{ pu}$) nos fatores de potência $1{,}0$, $0{,}95$ indutivo e $0{,}95$ capacitivo.
3. **(Numérico)** No Exemplo 4.2, se houver um terceiro gerador de $150\text{ MVA}$ com estatismo $R_3 = 4\%$, qual será a nova queda de frequência $\Delta f$?
