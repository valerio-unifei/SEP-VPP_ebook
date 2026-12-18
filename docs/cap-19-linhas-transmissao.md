---
layout: default
title: "19. Linhas de Transmissão"
nav_order: 20
has_children: false
---

# Capítulo 19 — Estabilidade e Projeto de Linhas de Transmissão (Mecânico, Elétrico e Faixa de Servidão)

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 19.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo trata dos parâmetros elétricos distribuídos (**$R, L, C$**), **efeito pelicular** e **transposição**, cálculo mecânico de **flecha e tração** (**catenária e aproximação parabólica**) e distâncias de segurança, **efeito corona**, rádio-interferência, **campos eletromagnéticos (EMF)** e faixa de servidão, além da comparação entre limite térmico estático (**SLR**) e dinâmico (**DLR — *Dynamic Line Rating***).

---

## 19.2 Fundamentação Teórica e Modelagem Detalhada

### 19.2.1 Parâmetros Elétricos Distribuídos

Para uma linha trifásica transposta com distância média geométrica (DMG) entre fases e raio médio geométrico (RMG) do condutor (ou feixe):

$$L = 2 \times 10^{-7} \ln\left(\frac{\text{DMG}}{\text{RMG}_L}\right) \quad [\text{H/m}], \qquad C = \frac{2\pi\varepsilon_0}{\ln\left(\frac{\text{DMG}}{\text{RMG}_C}\right)} \quad [\text{F/m}]$$

A resistência CA é maior que a resistência CC devido ao **efeito pelicular (*skin effect*)**, que concentra a corrente na periferia do condutor em 50/60 Hz.

### 19.2.2 Catenária, Flecha e Tração Mecânica

Para um condutor de peso unitário $w$ (N/m) submetido à tração horizontal $H$ (N) em vão nivelado de comprimento $L$ (m), a curva exata é a **catenária** ($a = H/w$):

$$y(x) = a\left[\cosh\left(\frac{x}{a}\right) - 1\right], \qquad f_{\text{cat}} = a\left[\cosh\left(\frac{L}{2a}\right) - 1\right]$$

Para vãos onde $f/L < 0{,}05$, a **aproximação parabólica** é muito precisa:

$$f_{\text{par}} \approx \frac{w L^2}{8 H}$$

![Perfil mecânico do condutor — Catenária vs Parábola]({{ '/assets/images/fig-cap19-catenaria.svg' | relative_url }}){: .tech-figure }
*Figura 19.1 — Comparação entre catenária exata e aproximação parabólica para vão nivelado ($L = 400\text{ m}$, $w = 12\text{ N/m}$, $H = 30\text{ kN}$).*
{: .fig-caption }

### 19.2.3 Efeito Corona, Faixa de Servidão e Limite Térmico (SLR vs. DLR)

O **efeito corona** ocorre quando o gradiente de campo elétrico superficial do condutor supera a rigidez dielétrica do ar ($\sim 21{,}1\text{ kV}_{\text{rms}}/\text{cm}$ ao nível do mar), gerando perdas, ruído audível e rádio-interferência; o uso de **condutores em feixe** (*bundle*) reduz esse gradiente. A largura da **faixa de servidão** garante distâncias seguras contra toque, incêndios e exposição a EMF (limites ICNIRP/ABNT).

No **SLR** (*Static Line Rating*), a ampacidade é fixada por piores condições ambientais conservadoras (ex.: vento $0{,}6\text{ m/s}$, sol pleno, $T_{\text{amb}} = 40^\circ\text{C}$). O **DLR** (*Dynamic Line Rating*) mede em tempo real vento, temperatura e/ou flecha, liberando frequentemente $10\%\text{–}30\%$ de capacidade adicional sem obras civis.

---

## 19.3 Diagrama em Blocos — Monitoramento DLR em Linha de Transmissão

```mermaid
flowchart LR
    SENS["Sensores em Campo<br/>(Vento, Temp. Amb., Flecha, T_cond)"] --> EQ["Balanço Térmico<br/>(IEEE 738 / CIGRÉ TB 601)"]
    EQ --> AMP["Ampacidade Dinâmica<br/>(DLR em A / MVA)"]
    AMP --> EMS["EMS / SCADA<br/>(Alívio de Congestionamento)"]
    EMS --> CLR["Verificação de Altura<br/>Segura ao Solo (ABNT NBR 5422)"]
```

---

## 19.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 19.1 (Aplicação Fundamental) — Flecha por Catenária vs. Parábola

Um vão nivelado de linha de transmissão possui $L = 400\text{ m}$, peso unitário do condutor $w = 12\text{ N/m}$ e tração horizontal $H = 30{,}000\text{ N}$. Calcule a flecha máxima pela equação da catenária e pela aproximação parabólica.

**Resolução:**
1. Parâmetro da catenária: $a = \frac{H}{w} = \frac{30{,}000}{12} = 2{,}500\text{ m}$.
2. **Catenária exata:**
   $$f_{\text{cat}} = 2{,}500\left[\cosh\left(\frac{200}{2{,}500}\right) - 1\right] = 2{,}500\left[\cosh(0{,}08) - 1\right] = 2{,}500(0{,}0032017) = \mathbf{8{,}004\text{ m}}$$
3. **Aproximação parabólica:**
   $$f_{\text{par}} = \frac{12 \times 400^2}{8 \times 30{,}000} = \frac{1{,}920{,}000}{240{,}000} = \mathbf{8{,}000\text{ m}}$$

**Interpretação:** Como $f/L = 0{,}02$, o erro da parábola é inferior a $0{,}06\%$, plenamente aceitável em pré-projeto.

---

### Exemplo 19.2 (Aplicação Realista / Projeto) — Reatância Indutiva de Linha Trifásica de 230 kV

Uma linha trifásica transposta de $60\text{ Hz}$ tem fases em disposição horizontal espaçadas de $d_{ab} = 7\text{ m}$, $d_{bc} = 7\text{ m}$ e $d_{ac} = 14\text{ m}$. Cada fase usa um único condutor com $\text{RMG}_L = 0{,}012\text{ m}$. Calcule a reatância indutiva por quilômetro ($X_L$, em $\Omega/\text{km}$).

**Resolução:**
1. Distância média geométrica (DMG):
   $$\text{DMG} = \sqrt[3]{7 \times 7 \times 14} = \sqrt[3]{686} = 8{,}819\text{ m}$$
2. Indutância por quilômetro:
   $$L = 0{,}2 \ln\left(\frac{8{,}819}{0{,}012}\right) = 0{,}2 \ln(734{,}9) = 0{,}2 \times 6{,}600 = 1{,}320\text{ mH/km}$$
3. Reatância indutiva em $60\text{ Hz}$:
   $$X_L = 2\pi(60)(1{,}320 \times 10^{-3}) = \mathbf{0{,}498\ \Omega/\text{km}}$$

---

## 19.5 Boas Práticas, Limitações e Armadilhas

- **Aumento da flecha com temperatura:** Em dias de alta carga e pouco vento, o aquecimento dilata o condutor, aumentando a flecha e reduzindo a distância de segurança ao solo — principal causa de desligamentos por contato com vegetação ou queimadas.
{: .warning }
- **DLR não substitui limite de estabilidade:** Em linhas longas ($> 200\text{ km}$), a capacidade costuma ser limitada por estabilidade angular ou queda de tensão (SIL), e não pelo limite térmico.

---

## 19.6 Exercícios Propostos

1. **(Conceitual)** Explique por que linhas de EAT ($\ge 345\text{ kV}$) utilizam feixes de condutores (2, 3 ou 4 subcondutores por fase).
2. **(Numérico)** Repita o Exemplo 19.1 aumentando o vão para $L = 600\text{ m}$ e compare o erro relativo entre catenária e parábola.
3. **(Numérico)** Se a corrente máxima de uma linha subir de $800\text{ A}$ (SLR) para $960\text{ A}$ (DLR) em 230 kV, qual o ganho de capacidade aparente em MVA?
