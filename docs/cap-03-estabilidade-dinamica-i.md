---
layout: default
title: "3. Estabilidade e Dinâmica I"
nav_order: 4
has_children: false
---

# Capítulo 3 — Estabilidade e Dinâmica de Sistemas Elétricos I

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 3.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo trata dos fundamentos da dinâmica eletromecânica de uma máquina síncrona conectada a um barramento infinito (modelo SMIB — *Single-Machine Infinite Bus*). São estudados os conceitos básicos de estabilidade, a modelagem da máquina síncrona em coordenadas de fase ($abc$) e via **transformação de Park ($dq0$)**, a **equação de oscilação** (*swing equation*), a estabilidade angular de pequenas e grandes perturbações (**critério das áreas iguais**) e os controles primários de excitação (**AVR**) e amortecimento (**PSS**).

---

## 3.2 Fundamentação Teórica e Modelagem Detalhada

### 3.2.1 Transformação de Park ($dq0$)

As indutâncias mútuas entre estator e rotor de uma máquina síncrona variam periodicamente com a posição angular do rotor $\theta_r$. A transformação de Park projeta as variáveis de fase ($abc$) em um referencial girante solidário ao rotor ($dq0$), tornando as indutâncias constantes:

$$\begin{bmatrix}f_d \\ f_q \\ f_0\end{bmatrix} = \frac{2}{3} \begin{bmatrix} \cos\theta_r & \cos(\theta_r - 120^\circ) & \cos(\theta_r + 120^\circ) \\ -\operatorname{sen}\theta_r & -\operatorname{sen}(\theta_r - 120^\circ) & -\operatorname{sen}(\theta_r + 120^\circ) \\ \frac{1}{2} & \frac{1}{2} & \frac{1}{2} \end{bmatrix} \begin{bmatrix}f_a \\ f_b \\ f_c\end{bmatrix}$$

### 3.2.2 Equação de Oscilação (*Swing Equation*)

A segunda lei de Newton para rotação expressa o equilíbrio entre torque mecânico ($T_m$), torque elétrico ($T_e$) e inércia. Em valores por unidade, com constante de inércia $H$ (em segundos, energia cinética armazenada à velocidade síncrona dividida por $S_n$):

$$\frac{2H}{\omega_s}\frac{d^2\delta}{dt^2} = P_m - P_e - D\frac{d\delta}{dt}$$

onde $\delta$ é o ângulo do rotor em relação ao referencial síncrono (rad), $\omega_s = 2\pi f_s$ (rad/s) e $D$ é o coeficiente de amortecimento.

### 3.2.3 Estabilidade de Grandes Perturbações — Critério das Áreas Iguais

Para um gerador clássico ($E' = \text{cte}$) conectado a um barramento infinito ($V = \text{cte}$) através de reatância total $X$, a potência elétrica transferida é:

$$P_e(\delta) = P_{\max}\operatorname{sen}\delta, \qquad P_{\max} = \frac{E'V}{X}$$

Multiplicando a equação de oscilação (sem amortecimento) por $d\delta/dt$ e integrando, obtém-se que o sistema é transitoriamente estável se a **área de aceleração** $A_1$ (entre $\delta_0$ e $\delta_{cr}$) for menor ou igual à **área máxima de desaceleração** $A_2$ (entre $\delta_{cr}$ e $\delta_{\max}$):

$$A_1 = \int_{\delta_0}^{\delta_{cr}} (P_m - P_{e,\text{falta}})\,d\delta \le \int_{\delta_{cr}}^{\delta_{\max}} (P_{e,\text{pós}} - P_m)\,d\delta = A_2$$

![Curva Potência–Ângulo e Critério das Áreas Iguais]({{ '/assets/images/fig-cap03-areas-iguais.svg' | relative_url }}){: .tech-figure }
*Figura 3.1 — Representação gráfica do critério das áreas iguais: equilíbrio entre energia cinética acumulada durante a falta ($A_1$) e energia recuperável no pós-falta ($A_2$).*
{: .fig-caption }

### 3.2.4 Controles de Excitação: AVR e PSS

- **AVR (Regulador Automático de Tensão):** Atua sobre a tensão de campo $E_{fd}$ para manter a tensão terminal $V_t$ no valor de referência, aumentando o torque sincronizante e a estabilidade transitória.
- **PSS (Estabilizador de Sistema de Potência):** AVRs de alto ganho podem introduzir amortecimento negativo em oscilações eletromecânicas locais ($0{,}7\text{–}2{,}0\text{ Hz}$). O PSS injeta um sinal estabilizante auxiliar (geralmente baseado em $\Delta\omega$ ou $\Delta P_e$) através de filtro *washout* e blocos de avanço de fase para restaurar torque de amortecimento positivo.

---

## 3.3 Diagrama em Blocos — Malha SMIB com AVR e PSS

```mermaid
flowchart LR
    Vref["Vref"] --> SUM1(("Σ"))
    PSS["PSS<br/>(Washout + Avanço)"] --> SUM1
    SUM1 --> AVR["AVR / Excitatriz"]
    AVR -->|"Efd"| SG["Máquina Síncrona<br/>(Modelo dq0)"]
    Pm["Pm (Turbina)"] --> SG
    SG -->|"Pe, Vt"| NET["Rede Externa<br/>(Barramento Infinito)"]
    SG -->|"Δω"| PSS
    NET -->|"Vt"| SUM1
```

---

## 3.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 3.1 (Aplicação Fundamental) — Aceleração Angular Inicial

Um gerador síncrono de $60\text{ Hz}$ com $H = 4{,}0\text{ s}$ opera em regime permanente com $P_m = P_e = 0{,}85\text{ pu}$. Um curto-circuito trifásico próximo aos terminais derruba $P_e$ para $0{,}15\text{ pu}$. Calcule a aceleração angular inicial $\alpha_0$ (em $\text{rad/s}^2$ e graus/s²).

**Resolução:**
1. Velocidade angular síncrona: $\omega_s = 2\pi \times 60 = 376{,}99\text{ rad/s}$.
2. Potência acelerante inicial: $P_a = P_m - P_e = 0{,}85 - 0{,}15 = 0{,}70\text{ pu}$.
3. Da equação de oscilação (desprezando $D$):
   $$\alpha_0 = \frac{d^2\delta}{dt^2} = \frac{\omega_s}{2H} P_a = \frac{376{,}99}{2 \times 4{,}0} \times 0{,}70 = \mathbf{32{,}99\text{ rad/s}^2}$$
4. Conversão para graus/s²:
   $$\alpha_0 = 32{,}99 \times \frac{180}{\pi} = \mathbf{1{,}890\text{ graus/s}^2}$$

**Interpretação:** Em apenas $0{,}1\text{ s}$ (6 ciclos em 60 Hz), o avanço angular $\Delta\delta \approx \frac{1}{2}\alpha_0 t^2 = 9{,}45^\circ$. Isso reforça a necessidade de relés rápidos e disjuntores com tempo de abertura de 2 a 5 ciclos.

---

### Exemplo 3.2 (Aplicação Realista / Projeto) — Ângulo Crítico de Eliminação de Falta

Um gerador alimenta um barramento infinito com $P_m = 0{,}90\text{ pu}$. As curvas potência-ângulo são: pré-falta $P_{e1} = 1{,}8\operatorname{sen}\delta$; durante falta trifásica franca $P_{e2} = 0$; pós-falta $P_{e3} = 1{,}5\operatorname{sen}\delta$. Determine o ângulo crítico de eliminação $\delta_{cr}$.

**Resolução:**
1. Ângulo inicial de operação:
   $$\delta_0 = \operatorname{arcsen}\left(\frac{0{,}90}{1{,}80}\right) = 30{,}0^\circ = 0{,}5236\text{ rad}$$
2. Ângulo máximo permissível pós-falta:
   $$\delta_{\max} = 180^\circ - \operatorname{arcsen}\left(\frac{0{,}90}{1{,}50}\right) = 180^\circ - 36{,}87^\circ = 143{,}13^\circ = 2{,}4981\text{ rad}$$
3. Igualando $A_1 = A_2$ para $P_{e2} = 0$:
   $$P_m(\delta_{cr} - \delta_0) = P_{\max,3}(\cos\delta_{cr} - \cos\delta_{\max}) - P_m(\delta_{\max} - \delta_{cr})$$
   Simplificando:
   $$\cos\delta_{cr} = \frac{P_m(\delta_{\max} - \delta_0) + P_{\max,3}\cos\delta_{\max}}{P_{\max,3}}$$
4. Substituindo os valores:
   $$\cos\delta_{cr} = \frac{0{,}90(2{,}4981 - 0{,}5236) + 1{,}50\cos(143{,}13^\circ)}{1{,}50} = \frac{1{,}7771 - 1{,}2000}{1{,}50} = 0{,}3847$$
   $$\delta_{cr} = \arccos(0{,}3847) = \mathbf{67{,}37^\circ}\;(1{,}1759\text{ rad})$$

**Interpretação:** O sistema de proteção deve eliminar a falta antes que o rotor atinja $67{,}37^\circ$; caso contrário, a máquina perderá sincronismo no primeiro balanço.

---

## 3.5 Boas Práticas, Limitações e Armadilhas

- **Unidades angulares na equação das áreas iguais:** O termo $P_m(\delta_{\max}-\delta_0)$ exige $\delta$ obrigatoriamente em **radianos**. Misturar graus e radianos é o erro mais comum.
{: .warning }
- **Validade do critério:** O critério das áreas iguais aplica-se exatamente apenas a sistemas SMIB ou dois subsistemas equivalentes; sistemas multimáquina requerem integração numérica no tempo ou funções de energia de Lyapunov.
{: .note }

---

## 3.6 Exercícios Propostos

1. **(Conceitual)** Explique o compromisso entre ganho elevado do AVR (bom para estabilidade de primeira oscilação) e amortecimento de oscilações eletromecânicas locais.
2. **(Numérico)** Repita o Exemplo 3.2 assumindo que, durante a falta, ainda é transferida $P_{e2} = 0{,}6\operatorname{sen}\delta$ (conforme Figura 3.1). Verifique se $\delta_{cr}$ aumenta ou diminui e justifique fisicamente.
3. **(Numérico)** Para o gerador do Exemplo 3.1, estime o tempo crítico de eliminação $t_{cr}$ para o ângulo crítico obtido no Exemplo 3.2 usando integração numérica simples (passo de $0{,}01\text{ s}$).
