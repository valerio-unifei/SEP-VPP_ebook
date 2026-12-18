---
layout: default
title: "16. Perdas Técnicas e Não Técnicas"
nav_order: 17
has_children: false
---

# Capítulo 16 — Perdas Técnicas, Não Técnicas e Combate a Furtos

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 16.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo apresenta o **balanço energético** entre energia injetada, faturada e perdas globais, o cálculo de **perdas técnicas** por efeito Joule e pelo **fator de perdas (Buller-Woodrow)**, além de tecnologias e estratégias de detecção e combate às **perdas não técnicas** (redes compactas/isoladas, medição inteligente **AMI** e inteligência analítica).

---

## 16.2 Fundamentação Teórica e Modelagem Detalhada

### 16.2.1 Balanço Energético

$$E_{\text{injetada}} = E_{\text{faturada}} + E_{\text{perdas,técnicas}} + E_{\text{perdas,não técnicas}}$$

Percentualmente:

$$P_{\text{global}}\% = \frac{E_{\text{injetada}} - E_{\text{faturada}}}{E_{\text{injetada}}} \times 100\%$$

As **perdas técnicas** decorrem de leis físicas inevitáveis (efeito Joule $RI^2$ em condutores, perdas no ferro e cobre em transformadores, fuga e corona). As **perdas não técnicas** incluem furtos (ligações clandestinas), fraudes em medidores, erros de leitura/faturamento e ligações não cadastradas.

### 16.2.2 Fator de Carga e Fator de Perdas (Buller-Woodrow)

Como as perdas ôhmicas variam com o quadrado da corrente ($P_{\text{perda}} \propto I^2$), a energia perdida em um período $T$ não é proporcional ao fator de carga ($FC$), mas ao **fator de perdas ($FP_{\text{perda}}$)**, estimado empiricamente pela relação de **Buller-Woodrow**:

$$FP_{\text{perda}} = k\,FC + (1 - k)\,FC^2$$

Na prática de distribuição, adota-se comumente $k \in [0{,}15;\ 0{,}30]$ (valor clássico: $k = 0{,}30$ ou $k = 0{,}20$). A energia perdida em $T$ horas é então:

$$E_{\text{perda}} = P_{\text{perda,máx}} \cdot FP_{\text{perda}} \cdot T$$

---

## 16.3 Diagrama em Blocos — Detecção e Combate a Perdas Não Técnicas

```mermaid
flowchart LR
    INJ["Medição de Fronteira<br/>(Alimentador / Trafo BT)"] --> BAL["Balanço Energético<br/>(Macro / Microárea)"]
    AMI["Medição Inteligente<br/>(AMI / Clientes)"] --> BAL
    BAL --> MOD["Inteligência Analítica<br/>(Anomalias / Machine Learning)"]
    MOD --> INSP["Inspeção em Campo<br/>(Ordens Direcionadas)"]
    INSP --> HARD["Blindagem de Rede<br/>(Rede Compacta / Caixa Protegida)"]
```

---

## 16.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 16.1 (Aplicação Fundamental) — Perdas Anuais por Efeito Joule (Buller-Woodrow)

Um alimentador trifásico de distribuição possui perdas de pico $P_{\text{perda,máx}} = 180\text{ kW}$ e fator de carga anual $FC = 0{,}60$. Usando a fórmula de Buller-Woodrow com $k = 0{,}30$, estime a energia perdida em um ano ($8{,}760\text{ h}$) e seu custo financeiro a R\$ 350/MWh.

**Resolução:**
1. Fator de perdas:
   $$FP_{\text{perda}} = 0{,}30(0{,}60) + 0{,}70(0{,}60)^2 = 0{,}180 + 0{,}252 = \mathbf{0{,}432}$$
2. Energia perdida no ano:
   $$E_{\text{perda}} = 180\text{ kW} \times 0{,}432 \times 8{,}760\text{ h} = 681{,}178\text{ kWh/ano} \approx \mathbf{681{,}2\text{ MWh/ano}}$$
3. Custo anual das perdas:
   $$C = 681{,}2 \times 350 = \mathbf{\text{R\$ } 238{,}420/\text{ano}}$$

---

### Exemplo 16.2 (Aplicação Realista / Projeto) — Balanço Energético e Impacto de Desequilíbrio

Uma distribuidora injetou $1{,}200\text{ GWh/ano}$ em sua área de concessão e faturou $1{,}008\text{ GWh/ano}$. Estudos técnicos (fluxo de potência em todos os alimentadores) apontaram perdas técnicas de $7{,}5\%$ sobre a energia injetada. Calcule as perdas globais e não técnicas (em GWh e %).

**Resolução:**
1. Perdas globais:
   $$E_{\text{glob}} = 1{,}200 - 1{,}008 = 192\text{ GWh} \implies \frac{192}{1{,}200} = \mathbf{16{,}0\%}$$
2. Perdas técnicas:
   $$E_{\text{téc}} = 0{,}075 \times 1{,}200 = \mathbf{90\text{ GWh}}\;(7{,}5\%)$$
3. Perdas não técnicas:
   $$E_{\text{não téc}} = 192 - 90 = \mathbf{102\text{ GWh}} \implies \frac{102}{1{,}200} = \mathbf{8{,}5\%}$$

**Interpretação:** Sobre o mercado de baixa tensão, as perdas não técnicas frequentemente superam a média global, exigindo segmentação por transformador de distribuição com medidores de balanço.

---

## 16.5 Boas Práticas, Limitações e Armadilhas

- **Desequilíbrio de fases e reativos:** Baixo fator de potência e cargas mal distribuídas entre fases elevam quadraticamente as perdas técnicas ($I^2 R$), especialmente no condutor neutro.
{: .note }
- **Reincidência de furtos:** Fiscalização isolada sem blindagem física (rede isolada/compacta e medição centralizada) gera efeito temporário.

---

## 16.6 Exercícios Propostos

1. **(Conceitual)** Por que o fator de perdas é sempre menor ou igual ao fator de carga ($FP_{\text{perda}} \le FC$)?
2. **(Numérico)** Calcule o fator de perdas no Exemplo 16.1 usando $k = 0{,}20$ e compare a energia anual perdida com $k = 0{,}30$.
3. **(Projeto)** Proponha três *features* (atributos de série temporal) para um modelo de *machine learning* detectar fraude em medidores inteligentes AMI.
