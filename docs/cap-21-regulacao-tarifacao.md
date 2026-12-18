---
layout: default
title: "21. Regulação e Tarifação Prática"
nav_order: 22
has_children: false
---

# Capítulo 21 — Regulação Detalhada, Procedimentos de Rede e Tarifação Prática

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 21.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo detalha a estrutura regulatória brasileira: **Procedimentos de Rede (ONS)** e **PRODIST (ANEEL)**, **tarifação prática** (**TUST/TUSD**, **tarifa branca**, modalidades **horárias verde e azul**, **bandeiras tarifárias**), contratos de uso (**CUST/CUSD**), **Parcela Variável (PV)** na transmissão e cortes de geração renovável (***curtailment* / *constrained-off***).

---

## 21.2 Fundamentação Teórica e Modelagem Detalhada

### 21.2.1 Procedimentos de Rede (ONS) e PRODIST (ANEEL)

- **Procedimentos de Rede (ONS):** Normas operacionais e de planejamento aplicáveis à Rede Básica de transmissão e usinas centralmente despachadas (acesso, operação, proteção, medição, telecomunicações).
- **PRODIST (ANEEL):** Conjunto de módulos que regulam planejamento, acesso, medição, perdas, indicadores de continuidade (DEC/FEC) e qualidade da energia elétrica (Módulo 8) na distribuição.

### 21.2.2 Tarifação Prática e Contratos CUST/CUSD

O acesso físico à rede é formalizado pelo **CUST** (Contrato de Uso do Sistema de Transmissão, com o ONS) ou **CUSD** (Contrato de Uso do Sistema de Distribuição, com a distribuidora). As tarifas de fornecimento combinam **TE** (Tarifa de Energia) e **TUSD** (Tarifa de Uso do Sistema de Distribuição):
- **Grupo B (baixa tensão):** Convencional monômia ou **Tarifa Branca** (postos ponta, intermediário e fora de ponta), acrescida das **Bandeiras Tarifárias** (verde, amarela, vermelha P1/P2) conforme custo marginal de geração.
- **Grupo A (média/alta tensão):** Tarifação binômia (demanda em kW + consumo em kWh):
  - **Horária Azul:** Duas tarifas de demanda (ponta e fora de ponta) + energia diferenciada.
  - **Horária Verde:** Única tarifa de demanda + energia muito mais cara na ponta.

### 21.2.3 Parcela Variável (PV) e *Curtailment* (*Constrained-off*)

Transmissoras recebem a **Receita Anual Permitida (RAP)** por disponibilidade, descontada a **Parcela Variável (PV)** quando há indisponibilidade forçada ou programada de linhas/subestações. Já o ***curtailment* (*constrained-off*)** ocorre quando usinas eólicas ou fotovoltaicas têm potencial energético disponível, mas são limitadas pelo ONS por razões de confiabilidade elétrica, escoamento insuficiente de transmissão ou excesso de geração frente à demanda.

---

## 21.3 Diagrama em Blocos — Fluxo Regulatório e Faturamento

```mermaid
flowchart LR
    ONS["ONS<br/>(Procedimentos de Rede)"] --> CUST["CUST / TUST<br/>(RAP e Parcela Variável)"]
    ANEEL["ANEEL<br/>(PRODIST)"] --> CUSD["CUSD / TUSD<br/>(Azul / Verde / Branca)"]
    CCEE["CCEE<br/>(PLD / Bandeiras)"] --> FAT["Fatura / Liquidação<br/>(Demanda + Energia + Encargos)"]
    CUST --> FAT
    CUSD --> FAT
```

---

## 21.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 21.1 (Aplicação Fundamental) — Escolha entre Modalidade Horária Verde e Azul

Uma indústria (Grupo A4, 13,8 kV) apresenta demanda contratada de $400\text{ kW}$ na ponta e $600\text{ kW}$ fora de ponta (sem ultrapassagem), com consumo mensal de $25{,}000\text{ kWh}$ na ponta e $180{,}000\text{ kWh}$ fora de ponta. Considere as tarifas ilustrativas:
- **Verde:** Demanda única R\$ 28/kW; Energia ponta R\$ 1,65/kWh; Energia fora ponta R\$ 0,42/kWh.
- **Azul:** Demanda ponta R\$ 58/kW; Demanda fora ponta R\$ 28/kW; Energia ponta R\$ 0,62/kWh; Energia fora ponta R\$ 0,42/kWh.

Qual modalidade é mais econômica mensalmente?

**Resolução:**
1. **Modalidade Verde** (demanda faturada = maior contratada = $600\text{ kW}$):
   $$C_{\text{verde}} = (600 \times 28) + (25{,}000 \times 1{,}65) + (180{,}000 \times 0{,}42)$$
   $$C_{\text{verde}} = 16{,}800 + 41{,}250 + 75{,}600 = \mathbf{\text{R\$ } 133{,}650/\text{mês}}$$
2. **Modalidade Azul:**
   $$C_{\text{azul}} = (400 \times 58) + (600 \times 28) + (25{,}000 \times 0{,}62) + (180{,}000 \times 0{,}42)$$
   $$C_{\text{azul}} = 23{,}200 + 16{,}800 + 15{,}500 + 75{,}600 = \mathbf{\text{R\$ } 131{,}100/\text{mês}}$$

**Interpretação:** Com alto consumo na ponta, a **Modalidade Azul** economiza $\text{R\$ } 2{,}550/\text{mês}$ ($\text{R\$ } 30{,}600/\text{ano}$).

---

### Exemplo 21.2 (Aplicação Realista / Projeto) — Perda Financeira por *Curtailment*

Um parque eólico de $100\text{ MW}$ estava pronto para gerar $90\text{ MW}$, mas recebeu ordem de *curtailment* para limitar sua saída em $60\text{ MW}$ durante $3{,}5\text{ h}$ por congestionamento na transmissão. Considerando PPA de $\text{R\$ } 220/\text{MWh}$, estime a receita bruta correspondente à energia cortada.

**Resolução:**
1. Energia não gerada (cortada):
   $$E_{\text{cort}} = (90 - 60)\text{ MW} \times 3{,}5\text{ h} = \mathbf{105\text{ MWh}}$$
2. Receita correspondente:
   $$R_{\text{cort}} = 105 \times 220 = \mathbf{\text{R\$ } 23{,}100}$$

**Interpretação:** Em regiões com alta concentração renovável e atraso em linhas de transmissão, eventos frequentes de *curtailment* motivam soluções como BESS, eletrolisadores flexíveis ou reforço de rede com DLR.

---

## 21.5 Boas Práticas, Limitações e Armadilhas

- **Ultrapassagem de demanda:** No Grupo A, superar em mais de $5\%$ a demanda contratada implica cobrança de tarifa de ultrapassagem (tipicamente $2\times$ o valor da demanda normal).
{: .warning }
- **Dados tarifários ilustrativos:** Os valores de R\$/kW e R\$/kWh utilizados nos exemplos têm caráter didático; consulte sempre a Resolução Homologatória vigente da distribuidora local na ANEEL.
{: .note }

---

## 21.6 Exercícios Propostos

1. **(Conceitual)** Diferencie os papéis institucionais de ONS, ANEEL e CCEE no setor elétrico brasileiro.
2. **(Numérico)** No Exemplo 21.1, se a indústria deslocar $10{,}000\text{ kWh}$ da ponta para fora de ponta, qual modalidade passa a ser mais vantajosa?
3. **(Conceitual)** Explique como a Parcela Variável (PV) incentiva as transmissoras a maximizar a disponibilidade das linhas.
