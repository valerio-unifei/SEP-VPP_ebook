---
layout: default
title: "17. Comissionamento e Diagnóstico Pós-Falta"
nav_order: 18
has_children: false
---

# Capítulo 17 — Comissionamento, Ensaios e Diagnóstico Pós-Falta

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 17.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo descreve as etapas de **comissionamento** (**FAT — Teste de Aceitação em Fábrica, SAT — Teste de Aceitação em Campo e testes de injeção secundária em relés**), ensaios elétricos em **TCs, TPs e disjuntores**, e a análise de **oscilografias (COMTRADE / IEEE C37.111)** e **sequência de eventos (SOE)** para elaboração de **Relatório de Análise de Perturbação (RAP)**.

---

## 17.2 Fundamentação Teórica e Modelagem Detalhada

### 17.2.1 Etapas de Comissionamento (FAT → SAT → Energização)

- **FAT (*Factory Acceptance Test*):** Verificação funcional e de integração em fábrica antes do embarque de painéis, IEDs, transformadores e sistemas SCADA/IEC 61850.
- **SAT (*Site Acceptance Test*):** Testes após instalação física em campo (continuidade, resistência de isolamento, relação e polaridade de TCs/TPs, tempos de operação de disjuntores, injeção secundária em relés e testes ponta a ponta até o centro de operação).

### 17.2.2 Ensaios em TCs, TPs e Disjuntores

- **TCs:** Relação de transformação, polaridade, resistência de enrolamento e curva de saturação (ponto de joelho — *knee point*, onde $+10\%$ na tensão eleva a corrente de excitação em $+50\%$).
- **TPs:** Relação, polaridade, fator de potência de isolamento e resposta transitória (em TPs capacitivos).
- **Disjuntores:** Resistência de contato ($\mu\Omega$), tempos de abertura/fechamento, simultaneidade entre polos (tipicamente $\le 2\text{–}3\text{ ms}$) e umidade/pureza do $\text{SF}_6$.

### 17.2.3 Análise Pós-Falta: COMTRADE, SOE e RAP

O padrão **COMTRADE (IEEE C37.111)** armazena registros oscilográficos em arquivos `.cfg` (configuração), `.dat` (amostras digitais/analógicas) e `.hdr`/`.inf` (metadados). Combinado ao **SOE** (*Sequence of Events*, resolução de $1\text{ ms}$), permite reconstruir a cronologia exata da falta para o **Relatório de Análise de Perturbação (RAP)**: causa raiz, atuação esperada vs. real das proteções e ações corretivas.

---

## 17.3 Diagrama em Blocos — Do Comissionamento ao Diagnóstico Pós-Falta

```mermaid
flowchart LR
    FAT["FAT<br/>(Fábrica)"] --> SAT["SAT<br/>(TC/TP, Disjuntor, Injeção Sec.)"]
    SAT --> ENERG["Energização e<br/>Operação Assistida"]
    ENERG --> DIST["Ocorrência /<br/>Perturbação"]
    DIST --> REC["Coleta COMTRADE<br/>+ SOE (1 ms)"]
    REC --> RAP["RAP:<br/>Causa Raiz + Ações Corretivas"]
```

---

## 17.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 17.1 (Aplicação Fundamental) — Verificação de Polaridade/Erro de Relação de TC

Em um ensaio de comissionamento de um TC nominal $1{,}000/5\text{ A}$ (RTC nominal $= 200$), injetou-se $I_p = 400\text{ A}$ no primário e mediu-se $I_s = 1{,}988\text{ A}$ no secundário. Calcule o erro percentual de relação e verifique se atende à classe de proteção ($5\text{P}$) ou medição ($0{,}6$).

**Resolução:**
1. Corrente secundária ideal: $I_{s,\text{ideal}} = \frac{400}{200} = 2{,}000\text{ A}$.
2. Erro percentual de relação:
   $$e\% = \frac{I_s \cdot \text{RTC}_{\text{nom}} - I_p}{I_p} \times 100\% = \frac{1{,}988 \times 200 - 400}{400} \times 100\% = \frac{397{,}6 - 400}{400} \times 100\% = \mathbf{-0{,}60\%}$$

**Interpretação:** O erro de $-0{,}60\%$ atende folgadamente à classe de proteção (limite típico de $\pm 1\%$ em regime normal e $\pm 5\%$ no fator limite de exatidão), mas está no limite da classe de medição $0{,}6$ — devendo ser verificado em vários pontos da curva com a carga (*burden*) nominal.

---

### Exemplo 17.2 (Aplicação Realista / Projeto) — Cronologia SOE e Tempo Total de Eliminação de Falta

Um registro SOE de uma falta fase-terra em linha de 230 kV apresentou:
- `14:22:05.100`: Início do afundamento de tensão (início da falta)
- `14:22:05.128`: Pickup da função 21 Zona 1
- `14:22:05.134`: Emissão do comando de *trip* ao disjuntor
- `14:22:05.184`: Abertura dos polos e extinção da corrente de arco

Determine o tempo de atuação do relé, o tempo de abertura do disjuntor e o tempo total de eliminação da falta (em ms e ciclos de 60 Hz).

**Resolução:**
1. Tempo de atuação do relé: $134 - 100 = \mathbf{34\text{ ms}}$ ($2{,}04\text{ ciclos}$).
2. Tempo de operação do disjuntor (incluindo arco): $184 - 134 = \mathbf{50\text{ ms}}$ ($3{,}00\text{ ciclos}$).
3. Tempo total de eliminação da falta: $184 - 100 = \mathbf{84\text{ ms}}$ ($5{,}04\text{ ciclos}$).

**Interpretação:** Desempenho típico e satisfatório para linhas de transmissão de AT (faixa típica de 4 a 6 ciclos em proteção principal sem teleproteção).

---

## 17.5 Boas Práticas, Limitações e Armadilhas

- **Secundário de TC aberto:** Jamais abra o circuito secundário de um TC energizado — tensões perigosas de vários quilovolts podem surgir nos terminais, causando choque letal ou destruição do isolamento.
{: .warning }
- **Sincronização temporal no RAP:** Sem GPS/PTP nos relés e registradores de perturbação, é impossível ordenar corretamente eventos milimétricos entre duas subestações distantes.

---

## 17.6 Exercícios Propostos

1. **(Conceitual)** Quais informações mínimas devem constar em um Relatório de Análise de Perturbação (RAP) completo?
2. **(Numérico)** Em um ensaio de disjuntor de 138 kV, os polos A, B e C abriram em $42{,}1\text{ ms}$, $43{,}4\text{ ms}$ e $46{,}0\text{ ms}$. A simultaneidade atende a um critério de $\le 3{,}0\text{ ms}$?
3. **(Conceitual)** Explique o papel de cada arquivo (`.cfg` e `.dat`) no formato COMTRADE.
