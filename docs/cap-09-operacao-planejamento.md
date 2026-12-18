---
layout: default
title: "9. Operação e Planejamento"
nav_order: 10
has_children: false
---

# Capítulo 9 — Operação e Planejamento de Sistemas de Geração

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 9.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo integra as ferramentas de centros de controle em tempo real (**SCADA, estimação de estado e recomposição**) com o planejamento operativo (**previsão de carga, despacho econômico, coordenação hidrotérmica, CAG e Fluxo de Potência Ótimo — FPO**) e o **planejamento da expansão** da geração e transmissão sob incerteza.

---

## 9.2 Fundamentação Teórica e Modelagem Detalhada

### 9.2.1 Estimação de Estado (WLS)

Medidas SCADA ($z$) contêm ruído aleatório ($\varepsilon$). O estimador por Mínimos Quadrados Ponderados (WLS) estima o vetor de estado $\mathbf{x} = [\boldsymbol{\theta}, \mathbf{V}]^T$ minimizando:

$$J(\mathbf{x}) = \sum_{i=1}^{m} \frac{(z_i - h_i(\mathbf{x}))^2}{\sigma_i^2} = [\mathbf{z} - \mathbf{h}(\mathbf{x})]^T \mathbf{R}^{-1} [\mathbf{z} - \mathbf{h}(\mathbf{x})]$$

Para detectar erros grosseiros (*bad data*), utilizam-se testes estatísticos como o teste do qui-quadrado ($\chi^2$) e a análise dos resíduos normalizados $r_i^N$.

### 9.2.2 Controle Automático de Geração (CAG)

Em sistemas interligados divididos em áreas de controle, o CAG zera o **Erro de Controle de Área (ACE)**:

$$\text{ACE} = (P_{\text{interc,med}} - P_{\text{interc,prog}}) + B(f_{\text{med}} - f_{\text{nom}})$$

onde $B$ (MW/0,1 Hz ou MW/Hz) é o fator de polarização de frequência da área.

### 9.2.3 Fluxo de Potência Ótimo (FPO) e Planejamento sob Incerteza

O FPO estende o despacho econômico adicionando equações de rede e limites físicos:

$$\min \sum_i C_i(P_{gi}) \quad \text{s.a.} \quad \begin{cases} g(\mathbf{x}, \mathbf{u}) = 0 & (\text{balanço nodal}) \\ V_{\min} \le V_k \le V_{\max} \\ |F_{km}| \le F_{km,\max} \\ P_{gi,\min} \le P_{gi} \le P_{gi,\max} \end{cases}$$

No planejamento da expansão sob incerteza (hidrologia, demanda, renováveis), empregam-se otimização estocástica em dois estágios, programação dinâmica e otimização robusta.

---

## 9.3 Diagrama em Blocos — Ciclo de Operação SCADA/EMS

```mermaid
flowchart LR
    RTU["RTUs / PMUs<br/>(Medidas V, I, P, Q)"] --> SCADA["SCADA<br/>(Coleta + Topologia)"]
    SCADA --> SE["Estimação de Estado<br/>(WLS + Bad Data)"]
    SE --> FPO["FPO / Despacho<br/>(Análise de Segurança)"]
    FPO --> CAG["CAG / Setpoints<br/>(Controle de Área ACE)"]
    CAG --> USINAS["Usinas / BESS / VPPs<br/>(Execução em Tempo Real)"]
    USINAS -.-> RTU
```

---

## 9.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 9.1 (Aplicação Fundamental) — Cálculo do ACE no CAG

Uma área de controle possui fator de polarização $B = 120\text{ MW/Hz}$, intercâmbio programado de exportação $P_{\text{prog}} = 500\text{ MW}$ (positivo = exportação), intercâmbio medido $P_{\text{med}} = 460\text{ MW}$ e frequência medida $f_{\text{med}} = 59{,}90\text{ Hz}$ ($f_{\text{nom}} = 60{,}00\text{ Hz}$). Calcule o ACE e interprete o resultado.

**Resolução:**
$$\text{ACE} = (460 - 500) + 120(59{,}90 - 60{,}00) = -40 + 120(-0{,}10) = -40 - 12 = \mathbf{-52\text{ MW}}$$

**Interpretação:** O $\text{ACE} = -52\text{ MW}$ indica déficit de geração na própria área (não apenas apoio ao intercâmbio). O CAG deve comandar o **aumento de geração** de $52\text{ MW}$ nas unidades participantes da regulação secundária.

---

### Exemplo 9.2 (Aplicação Realista / Projeto) — Estimação de Estado Linear (WLS)

Em uma barra com tensão verdadeira desconhecida $V$, há duas medições independentes: $z_1 = 1{,}020\text{ pu}$ (medidor preciso, $\sigma_1 = 0{,}005$) e $z_2 = 0{,}990\text{ pu}$ (medidor menos preciso, $\sigma_2 = 0{,}020$). Calcule a estimativa ótima $\hat{V}$ por WLS.

**Resolução:**
Os pesos são $w_i = 1/\sigma_i^2$:
- $w_1 = 1 / 0{,}005^2 = 40{,}000$
- $w_2 = 1 / 0{,}020^2 = 2{,}500$

Estimativa ótima:
$$\hat{V} = \frac{w_1 z_1 + w_2 z_2}{w_1 + w_2} = \frac{40{,}000(1{,}020) + 2{,}500(0{,}990)}{42{,}500} = \frac{43{,}275}{42{,}500} = \mathbf{1{,}0182\text{ pu}}$$

**Interpretação:** Como $w_1$ é 16 vezes maior que $w_2$, a estimativa fica fortemente ancorada na medição mais confiável, demonstrando a essência do método WLS.

---

## 9.5 Boas Práticas, Limitações e Armadilhas

- **Observabilidade:** Antes de rodar o WLS, o sistema precisa ser observável (posto completo da matriz Jacobiana $\mathbf{H}$); falta de redundância pode inviabilizar a detecção de erros grosseiros.
{: .important }
- **Previsão probabilística:** Em sistemas com alta penetração eólica/FV, previsões pontuais são insuficientes; recomenda-se previsão probabilística (quantis/cenários) para dimensionar reservas girantes.

---

## 9.6 Exercícios Propostos

1. **(Conceitual)** Diferencie as etapas de recomposição fluente e recomposição coordenada em um plano de restauração pós-*blackout*.
2. **(Numérico)** No Exemplo 9.1, se $P_{\text{med}} = 488\text{ MW}$ e $f_{\text{med}} = 59{,}90\text{ Hz}$, qual o valor do ACE? A área deve alterar sua geração? Explique.
3. **(Numérico)** Repita o Exemplo 9.2 supondo que ambos os medidores tenham a mesma precisão ($\sigma_1 = \sigma_2 = 0{,}01$). Qual o valor estimado?
