---
layout: default
title: "8. Geração: Energias Renováveis"
nav_order: 9
has_children: false
---

# Capítulo 8 — Geração: Energias Renováveis

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 8.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo reúne as principais fontes renováveis e vetores de armazenamento modernos: **biomassa e biogás**, **energia eólica** (limite de Betz e aerogeradores), **energia heliotérmica (CSP)**, **solar fotovoltaica** (células, curvas I–V/P–V e algoritmos **MPPT**), **geotermia**, **energia oceânica**, **hidrogênio verde** e tecnologias de armazenamento.

---

## 8.2 Fundamentação Teórica e Modelagem Detalhada

### 8.2.1 Energia Eólica e Limite de Betz

A potência contida em um fluxo de ar de densidade $\rho$ atravessando uma área varrida $A = \pi R^2$ à velocidade $v$ é:

$$P_{\text{vento}} = \frac{1}{2}\rho A v^3$$

Um aerogerador não pode extrair $100\%$ da energia cinética (o ar precisaria parar). Pelo **limite de Betz**, o máximo coeficiente de potência teórico é:

$$C_{p,\max} = \frac{16}{27} \approx 0{,}5926 \;(59{,}3\%)$$

Aerogeradores modernos atingem $C_p \approx 0{,}45\text{–}0{,}50$ no ponto ótimo da razão de velocidade de ponta $\lambda = \omega R / v$.

### 8.2.2 Solar Fotovoltaica: Modelo de 1 Diodo e MPPT

A corrente de uma célula fotovoltaica em função da tensão terminal $V$ é descrita pelo modelo de um diodo:

$$I = I_{ph} - I_0\left[\exp\left(\frac{V + IR_s}{n V_T}\right) - 1\right] - \frac{V + IR_s}{R_{sh}}$$

Como a potência $P = V \cdot I$ apresenta um único pico (ponto de máxima potência — **MPP**) que varia com irradiância $G$ e temperatura $T$, inversores utilizam algoritmos de **MPPT** (*Maximum Power Point Tracking*), como *Perturb & Observe* (P&O) e *Incremental Conductance* (IncCond).

![Curvas I-V e P-V de módulo fotovoltaico]({{ '/assets/images/fig-cap08-fv-curvas.svg' | relative_url }}){: .tech-figure }
*Figura 8.1 — Curvas I–V e P–V de um módulo fotovoltaico de 72 células para diferentes níveis de irradiância solar ($G$).*
{: .fig-caption }

### 8.2.3 Biomassa, Heliotérmica, Geotermia, Oceânica e Hidrogênio

- **Biomassa e biogás:** Fontes despacháveis e renováveis (ciclo fechado de carbono), destacando-se a cogeração sucroenergética no Brasil.
- **Heliotérmica (CSP):** Concentradores parabólicos ou torre solar associados a armazenamento térmico em sal fundido.
- **Geotermia e oceânica:** Aproveitamento de calor crustal, marés e ondas.
- **Hidrogênio verde ($\text{H}_2\text{V}$):** Produzido por eletrólise da água alimentada por fontes renováveis ($2\text{H}_2\text{O} \to 2\text{H}_2 + \text{O}_2$), útil para descarbonização industrial e armazenamento sazonal.

---

## 8.3 Diagrama em Blocos — Sistema Fotovoltaico com MPPT e Armazenamento

```mermaid
flowchart LR
    SUN["Irradiância G (W/m²)<br/>Temperatura T (°C)"] --> PV["Arranjo Fotovoltaico<br/>(Curvas I–V / P–V)"]
    PV -->|"Vcc, Icc"| DCDC["Conversor CC–CC<br/>(Controle MPPT)"]
    DCDC --> BUS["Barramento CC<br/>(com BESS opcional)"]
    BUS --> INV["Inversor CC–CA<br/>(Controle PQ / Filtro LCL)"]
    INV --> GRID["Rede Elétrica CA<br/>(MT/BT ou Subestação)"]
```

---

## 8.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 8.1 (Aplicação Fundamental) — Potência de um Aerogerador

Um aerogerador possui rotor de diâmetro $D = 120\text{ m}$ e opera em região com massa específica do ar $\rho = 1{,}20\text{ kg/m}^3$ e velocidade média instantânea do vento $v = 10\text{ m/s}$. Considerando $C_p = 0{,}45$ e eficiência eletromecânica $\eta_{em} = 0{,}94$, calcule a potência elétrica gerada e compare com o limite de Betz.

**Resolução:**
1. Área varrida: $A = \frac{\pi D^2}{4} = \frac{\pi(120)^2}{4} = 11{,}309{,}7\text{ m}^2$.
2. Potência disponível no vento:
   $$P_{\text{vento}} = \frac{1}{2}(1{,}20)(11{,}309{,}7)(10^3) = 6{,}785{,}8\text{ kW} = 6{,}79\text{ MW}$$
3. Limite teórico de Betz:
   $$P_{\text{Betz}} = 0{,}5926 \times 6{,}785{,}8 = 4{,}021\text{ kW} = 4{,}02\text{ MW}$$
4. Potência elétrica real:
   $$P_e = 6{,}785{,}8 \times 0{,}45 \times 0{,}94 = \mathbf{2{,}870\text{ kW}} \approx \mathbf{2{,}87\text{ MW}}$$

**Interpretação:** Como $P \propto v^3$, um aumento de apenas $10\%$ na velocidade do vento (para $11\text{ m/s}$) eleva a potência disponível em $33{,}1\%$.

---

### Exemplo 8.2 (Aplicação Realista / Projeto) — Produção e Eficiência de Eletrolisador de Hidrogênio

Um eletrolisador PEM de $10\text{ MW}$ opera com consumo específico de $52\text{ kWh/kg H}_2$ aproveitando excedentes renováveis durante $4{,}000\text{ h/ano}$. Calcule a produção anual de $\text{H}_2$ (em toneladas) e a eficiência energética baseada no PCI do hidrogênio ($33{,}3\text{ kWh/kg}$).

**Resolução:**
1. Energia consumida por ano:
   $$E = 10{,}000\text{ kW} \times 4{,}000\text{ h} = 40{,}000{,}000\text{ kWh/ano}\;(40\text{ GWh})$$
2. Massa de hidrogênio produzida:
   $$m_{\text{H}_2} = \frac{40{,}000{,}000}{52} = 769{,}231\text{ kg/ano} \approx \mathbf{769{,}2\text{ t/ano}}$$
3. Eficiência energética (base PCI):
   $$\eta_{\text{PEM}} = \frac{33{,}3}{52} = \mathbf{64{,}0\%}$$

---

## 8.5 Boas Práticas, Limitações e Armadilhas

- **Efeito da temperatura na FV:** Embora irradiância elevada aumente a corrente $I_{sc}$, o aumento de temperatura reduz a tensão $V_{oc}$ (coeficiente típico de $-0{,}3\%/^\circ\text{C}$ a $-0{,}4\%/^\circ\text{C}$), podendo causar queda de potência em dias muito quentes.
{: .note }
- **Sombreamento parcial em strings FV:** Pode gerar múltiplos picos na curva P–V; algoritmos simples de P&O podem travar em um máximo local.

---

## 8.6 Exercícios Propostos

1. **(Conceitual)** Explique por que o limite de Betz ($59{,}3\%$) não pode ser atingido na prática por aerogeradores reais.
2. **(Numérico)** Se o vento do Exemplo 8.1 cair para $7\text{ m/s}$, qual será o novo valor de $P_e$ (assumindo mesmo $C_p$ e $\eta_{em}$)?
3. **(Numérico)** Um arranjo FV tem $1{,}000$ módulos de $550\text{ Wp}$. Considerando HSP médio de $5{,}2\text{ h/dia}$ e taxa de desempenho (*Performance Ratio*) $PR = 0{,}80$, estime a geração média anual (MWh/ano).
