---
layout: default
title: "14. Gestão de Ativos e Manutenção"
nav_order: 15
has_children: false
---

# Capítulo 14 — Gestão de Ativos, Manutenção e Confiabilidade

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 14.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo apresenta as estratégias de manutenção (**corretiva, preventiva, preditiva/CBM e centrada em confiabilidade — RCM**), técnicas de diagnóstico de ativos (**DGA em transformadores, termografia, ultrassom e fator de potência de isolamento**) e métricas quantitativas de confiabilidade e continuidade (**MTBF, MTTR, disponibilidade, DEC e FEC**).

---

## 14.2 Fundamentação Teórica e Modelagem Detalhada

### 14.2.1 Estratégias de Manutenção e RCM

- **Corretiva:** Intervenção após falha (aceitável apenas para ativos não críticos de baixo impacto).
- **Preventiva (baseada no tempo):** Intervenção periódica fixa; pode gerar custos excessivos em ativos saudáveis.
- **Preditiva (CBM — *Condition-Based Maintenance*):** Monitora sinais de degradação para intervir antes da falha funcional.
- **RCM (*Reliability-Centered Maintenance*):** Prioriza recursos combinando criticidade do ativo, modos de falha (FMEA) e custo-benefício.

### 14.2.2 Diagnóstico de Ativos

- **DGA (Análise de Gases Dissolvidos em óleo isolante):** Identifica falhas incipientes em transformadores via gases-chave ($\text{H}_2$: descargas parciais; $\text{C}_2\text{H}_2$: arco elétrico; $\text{C}_2\text{H}_4/\text{CH}_4$: sobreaquecimento; $\text{CO}/\text{CO}_2$: degradação de celulose). Métodos clássicos incluem **Triângulo de Duval** e **Razões de Rogers**.
- **Termografia infravermelha:** Detecta pontos quentes em conexões, chaves e buchas.
- **Ultrassom:** Identifica efeito corona, trilhamento elétrico e vazamentos de $\text{SF}_6$.
- **Fator de potência de isolamento ($\tan\delta$):** Avalia umidade e envelhecimento dielétrico.

### 14.2.3 Métricas de Confiabilidade e Continuidade (PRODIST)

$$\text{MTBF} = \frac{\text{Tempo total em operação}}{\text{Número de falhas}}, \qquad \text{MTTR} = \frac{\text{Tempo total de reparo}}{\text{Número de falhas}}$$

$$\text{Disponibilidade } A = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}} = \frac{1}{1 + \lambda/\mu}$$

Para redes de distribuição, a continuidade coletiva é medida por:

$$\text{DEC} = \frac{\sum_{i=1}^{C_t} C_i \cdot t_i}{C_t} \quad [\text{h/ano}], \qquad \text{FEC} = \frac{\sum_{i=1}^{C_t} C_i}{C_t} \quad [\text{interrupções/ano}]$$

---

## 14.3 Diagrama em Blocos — Ciclo de Gestão de Ativos (ISO 55000 / CBM)

```mermaid
flowchart LR
    MON["Monitoramento<br/>(DGA, Termografia, Ultrassom)"] --> DIAG["Diagnóstico<br/>(Índice de Saúde HI)"]
    DIAG --> RCM["Priorização RCM<br/>(Risco = Prob. × Consequência)"]
    RCM --> PLAN["Planejamento de O&M<br/>(Intervenção / Renovação)"]
    PLAN --> KPI["KPIs:<br/>MTBF, MTTR, A, DEC, FEC"]
    KPI -.-> MON
```

---

## 14.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 14.1 (Aplicação Fundamental) — MTBF, MTTR e Disponibilidade

Um conjunto de disjuntores de média tensão acumulou $43{,}800\text{ h}$ de operação ao longo de um período de avaliação, sofrendo $5$ falhas cujo tempo total de reparo e recomposição somou $20\text{ h}$. Calcule MTBF, MTTR e a disponibilidade inerente $A$.

**Resolução:**
1. $\text{MTBF} = \frac{43{,}800}{5} = \mathbf{8{,}760\text{ h}}$ (1 falha/ano em média).
2. $\text{MTTR} = \frac{20}{5} = \mathbf{4{,}0\text{ h}}$.
3. Disponibilidade:
   $$A = \frac{8{,}760}{8{,}760 + 4{,}0} = \frac{8{,}760}{8{,}764} = \mathbf{0{,}99954}\;(99{,}954\%)$$

---

### Exemplo 14.2 (Aplicação Realista / Projeto) — Cálculo de DEC e FEC de um Alimentador

Um alimentador atende $C_t = 4{,}000$ unidades consumidoras. Em um ano, ocorreram três interrupções de longa duração ($\ge 3\text{ min}$):
- Evento 1: $1{,}200$ consumidores por $2{,}5\text{ h}$.
- Evento 2: $4{,}000$ consumidores por $1{,}0\text{ h}$.
- Evento 3: $800$ consumidores por $3{,}0\text{ h}$.

Calcule o DEC e o FEC anuais.

**Resolução:**
1. DEC (duração equivalente):
   $$\text{DEC} = \frac{(1{,}200 \times 2{,}5) + (4{,}000 \times 1{,}0) + (800 \times 3{,}0)}{4{,}000} = \frac{3{,}000 + 4{,}000 + 2{,}400}{4{,}000} = \mathbf{2{,}35\text{ h}}$$
2. FEC (frequência equivalente):
   $$\text{FEC} = \frac{1{,}200 + 4{,}000 + 800}{4{,}000} = \frac{6{,}000}{4{,}000} = \mathbf{1{,}50\text{ interrupções}}$$

**Interpretação:** O Evento 2 afetou todo o alimentador (4.000 clientes), contribuindo sozinho com $42{,}6\%$ do DEC e $66{,}7\%$ do FEC. A instalação de uma chave religadora/FLISR no meio do tronco reduziria significativamente ambos os indicadores.

---

## 14.5 Boas Práticas, Limitações e Armadilhas

- **Taxa de evolução no DGA:** Mais importante do que o valor absoluto de um gás dissolvido é a sua **taxa de crescimento** (ppm/mês) entre coletas consecutivas.
{: .important }
- **DEC/FEC vs. MTTR:** Automação (FLISR) reduz rapidamente o DEC ao isolar o trecho faltoso e recompor os demais em minutos, mesmo antes do reparo definitivo.

---

## 14.6 Exercícios Propostos

1. **(Conceitual)** Associe os gases $\text{H}_2$, $\text{C}_2\text{H}_2$, $\text{C}_2\text{H}_4$ e $\text{CO}$ aos respectivos defeitos incipientes em transformadores imersos em óleo.
2. **(Numérico)** No Exemplo 14.2, se uma chave automática reduzir o Evento 1 para apenas $600$ consumidores por $2{,}5\text{ h}$ (e os outros $600$ ficarem fora por apenas $0{,}05\text{ h}$), qual será o novo DEC?
3. **(Numérico)** Calcule a disponibilidade de um sistema em série composto por dois blocos independentes com disponibilidades $A_1 = 0{,}995$ e $A_2 = 0{,}998$, e compare com a configuração em paralelo.
