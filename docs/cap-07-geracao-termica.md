---
layout: default
title: "7. Geração Termelétrica"
nav_order: 8
has_children: false
---

# Capítulo 7 — Geração Termelétrica

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 7.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo aborda os ciclos termodinâmicos de geração (**Rankine, Brayton e Ciclo Combinado**), turbinas a gás e a vapor, caldeiras de recuperação de calor (**HRSG**), **cogeração** e alocação de custos/**exergoeconomia**, instrumentação, controle, operação e impactos ambientais (emissões de $\text{CO}_2$, $\text{NO}_x$, $\text{SO}_x$ e uso de água).

---

## 7.2 Fundamentação Teórica e Modelagem Detalhada

### 7.2.1 Ciclos Termodinâmicos Fundamentais

- **Ciclo Rankine (vapor):** Composto por bomba, caldeira, turbina a vapor e condensador. Eficiência térmica típica: $32\%\text{–}42\%$ (até $\sim 46\%$ em supercríticas).
- **Ciclo Brayton (gás):** Compressor, câmara de combustão e turbina a gás. Resposta rápida e menor CAPEX, com eficiência em ciclo aberto de $35\%\text{–}42\%$.
- **Ciclo Combinado (CCGT):** Gases de exaustão da turbina a gás ($500\text{–}620^\circ\text{C}$) alimentam uma caldeira de recuperação (**HRSG**) que gera vapor para uma turbina a vapor. O rendimento combinado supera $60\%$:

$$\eta_{\text{CC}} = \eta_B + \eta_R - \eta_B\eta_R$$

*(forma idealizada considerando aproveitamento integral do calor rejeitado; na prática, inclui-se a efetividade da HRSG $\varepsilon_{\text{HRSG}}$: $\eta_{\text{CC}} = \eta_B + \varepsilon_{\text{HRSG}}(1 - \eta_B)\eta_R$).*

### 7.2.2 Heat Rate e Eficiência

No setor elétrico, o consumo específico de energia térmica é expresso pelo *Heat Rate* ($HR$):

$$HR = \frac{3{,}600}{\eta} \quad [\text{kJ/kWh}]$$

### 7.2.3 Cogeração e Exergoeconomia

Na cogeração (CHP — *Combined Heat and Power*), o mesmo combustível gera simultaneamente potência elétrica ($W_e$) e calor útil de processo ($Q_u$), elevando o **Fator de Utilização de Energia (FUE)**:

$$\text{FUE} = \frac{W_e + Q_u}{Q_{\text{comb}}}$$

A **exergoeconomia** combina a Segunda Lei da Termodinâmica (exergia, capacidade de realizar trabalho útil) com análise de custos para alocar de maneira justa o custo do combustível entre eletricidade e vapor industrial.

---

## 7.3 Diagrama em Blocos — Usina de Ciclo Combinado (CCGT)

```mermaid
flowchart LR
    AIR["Ar + Combustível<br/>(Gás Natural)"] --> GT["Turbina a Gás<br/>(Ciclo Brayton)"]
    GT -->|"Trabalho Mecânico"| GEN1["Gerador 1"]
    GT -->|"Gases Quentes ~580 °C"| HRSG["Caldeira de Recuperação<br/>(HRSG)"]
    HRSG -->|"Vapor Superaquecido"| ST["Turbina a Vapor<br/>(Ciclo Rankine)"]
    ST -->|"Trabalho Mecânico"| GEN2["Gerador 2"]
    ST --> COND["Condensador /<br/>Torre de Resfriamento"]
    COND --> HRSG
    HRSG -->|"Gases ~95 °C"| CHIM["Chaminé / Controle<br/>de Emissões (SCR)"]
```

---

## 7.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 7.1 (Aplicação Fundamental) — Eficiência e *Heat Rate* de Ciclo Combinado

Uma usina de ciclo combinado possui turbina a gás com eficiência $\eta_B = 38\%$, ciclo a vapor com $\eta_R = 34\%$ e efetividade da HRSG $\varepsilon_{\text{HRSG}} = 0{,}88$. Determine a eficiência global $\eta_{\text{CC}}$ e o *Heat Rate* em kJ/kWh.

**Resolução:**
1. Eficiência global:
   $$\eta_{\text{CC}} = 0{,}38 + 0{,}88(1 - 0{,}38)(0{,}34) = 0{,}38 + 0{,}1855 = \mathbf{56{,}55\%}$$
2. *Heat Rate*:
   $$HR = \frac{3{,}600}{0{,}5655} = \mathbf{6{,}366\text{ kJ/kWh}}$$

**Interpretação:** Em comparação a uma usina em ciclo aberto ($\eta = 38\%$, $HR = 9{,}474\text{ kJ/kWh}$), o ciclo combinado economiza cerca de $32{,}8\%$ de combustível por megawatt-hora gerado.

---

### Exemplo 7.2 (Aplicação Realista / Projeto) — Cogeração Industrial (FUE)

Uma planta industrial consome $Q_{\text{comb}} = 120\text{ MW}_{\text{th}}$ de gás natural (base PCI) para produzir $W_e = 48\text{ MW}_e$ de eletricidade e $Q_u = 45\text{ MW}_{\text{th}}$ de vapor saturado para processo. Calcule o Fator de Utilização de Energia (FUE) e a economia relativa de combustível frente à geração separada ($\eta_e = 50\%$ e $\eta_{\text{cald}} = 85\%$).

**Resolução:**
1. FUE da cogeração:
   $$\text{FUE} = \frac{48 + 45}{120} = \frac{93}{120} = \mathbf{77{,}5\%}$$
2. Combustível necessário na geração separada:
   $$Q_{\text{sep}} = \frac{48}{0{,}50} + \frac{45}{0{,}85} = 96{,}0 + 52{,}94 = 148{,}94\text{ MW}_{\text{th}}$$
3. Economia relativa de combustível:
   $$\text{Econ.} = \frac{148{,}94 - 120}{148{,}94} = \mathbf{19{,}4\%}$$

**Interpretação:** Além de reduzir custos operacionais, a cogeração diminui diretamente a pegada de carbono da planta industrial.

---

## 7.5 Boas Práticas, Limitações e Armadilhas

- **PCI vs. PCS:** Em turbinas a gás e projetos europeus/brasileiros costuma-se usar Poder Calorífico Inferior (PCI); já em contratos de gás natural e catálogos americanos pode aparecer o PCS (que é $\sim 10\%$ maior para metano). Nunca misture as bases!
{: .warning }
- **Operação flexível:** Com o avanço de renováveis, termelétricas sofrem mais partidas e paradas (*cycling*), acelerando fadiga térmica em rotores e tubos da HRSG.

---

## 7.6 Exercícios Propostos

1. **(Conceitual)** Explique por que a análise exergética é mais justa do que a análise puramente energética (1ª Lei) para precificar vapor de baixa pressão em cogeração.
2. **(Numérico)** Se uma usina a gás natural tem $HR = 7{,}200\text{ kJ/kWh}$ e o gás custa R\$ 0,12/MJ, qual é o custo variável unitário de combustível (R\$/MWh)?
3. **(Numérico)** Calcule a emissão específica de $\text{CO}_2$ (kg $\text{CO}_2$/MWh) para uma usina com $\eta = 58\%$ usando gás natural ($0{,}202\text{ kg CO}_2/\text{kWh}_{\text{th}}$).
