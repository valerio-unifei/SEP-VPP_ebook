---
layout: default
title: "13. Aterramento, SPDA e Segurança"
nav_order: 14
has_children: false
---

# Capítulo 13 — Aterramento, SPDA e Segurança Elétrica

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 13.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo aborda a **modelagem de resistividade do solo** (método de Wenner) e o projeto de **malhas de aterramento** em subestações (**GPR, potencial de toque, de passo e tensão de transferência**), sistemas de proteção contra descargas atmosféricas (**SPDA** — Franklin, gaiola de Faraday e esfera rolante), **energia incidente de arco elétrico (*arc flash* / IEEE Std 1584)**, **NR-10** e procedimentos de bloqueio e etiquetagem (**LOTO**).

---

## 13.2 Fundamentação Teórica e Modelagem Detalhada

### 13.2.1 Resistividade do Solo e Malhas de Aterramento (IEEE Std 80)

A resistividade aparente medida pelo arranjo de **Wenner** (quatro hastes igualmente espaçadas de $a$):

$$\rho = 2\pi\,a\,R \quad [\Omega\cdot\text{m}]$$

Para uma malha enterrada de área $A$ e comprimento total de condutores $L_T$, a resistência aproximada (fórmula de Sverak) é:

$$R_g = \rho\left[\frac{1}{L_T} + \frac{1}{\sqrt{20 A}}\left(1 + \frac{1}{1 + h\sqrt{20/A}}\right)\right]$$

onde $h$ é a profundidade de enterramento (m). A **Elevação de Potencial de Terra (GPR)** é $\text{GPR} = I_G R_g$.

Os limites toleráveis de tensão de toque ($E_{\text{toque}}$) e de passo ($E_{\text{passo}}$) para uma pessoa de $50\text{ kg}$ com camada superficial de brita ($\rho_s$, fator de redução $C_s$) e tempo de eliminação de falta $t_s$ (s) são:

$$E_{\text{toque50}} = \left(1{,}000 + 1{,}5\,C_s\,\rho_s\right)\frac{0{,}116}{\sqrt{t_s}} \quad [\text{V}]$$

$$E_{\text{passo50}} = \left(1{,}000 + 6{,}0\,C_s\,\rho_s\right)\frac{0{,}116}{\sqrt{t_s}} \quad [\text{V}]$$

### 13.2.2 SPDA (ABNT NBR 5419)

O projeto de captores emprega três métodos complementares:
- **Ângulo de proteção (Franklin):** Adequado a estruturas de baixa altura.
- **Malha / Gaiola de Faraday:** Cobertura de grandes áreas horizontais.
- **Esfera rolante (modelo eletrogeométrico):** Raio da esfera $R$ depende do nível de proteção (NP I: $20\text{ m}$; NP II: $30\text{ m}$; NP III: $45\text{ m}$; NP IV: $60\text{ m}$).

### 13.2.3 Arco Elétrico (*Arc Flash*), NR-10 e LOTO

A energia incidente $E$ ($\text{cal/cm}^2$) em um painel depende da corrente de falta em arco, distância de trabalho e tempo de abertura do disjuntor/fusível. Valores acima de $1{,}2\text{ cal/cm}^2$ podem causar queimadura de 2º grau (limite de fronteira de arco elétrico), determinando a categoria de vestimenta resistente a chama (ATP/EPI) exigida pela **NR-10**. O procedimento **LOTO (*Lockout/Tagout*)** garante desenergização efetiva: seccionamento, impedimento de reenergização, constatação de ausência de tensão, aterramento temporário e sinalização.

---

## 13.3 Diagrama em Blocos — Fluxo de Projeto de Aterramento e Segurança

```mermaid
flowchart LR
    SOIL["Medição de Solo<br/>(Wenner → ρ)"] --> GRID["Projeto de Malha<br/>(Sverak / IEEE 80)"]
    FAULT["Corrente de Falta<br/>(IG, ts)"] --> GRID
    GRID --> CHECK{"E_toque ≤ E_lim?<br/>E_passo ≤ E_lim?"}
    CHECK -->|"Não"| REF["Reforçar Malha /<br/>Brita / Hastes"]
    REF --> GRID
    CHECK -->|"Sim"| SAFE["Aterramento Aprovado<br/>+ SPDA + Estudo Arc Flash"]
```

---

## 13.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 13.1 (Aplicação Fundamental) — Resistência de Malha e GPR

Uma subestação possui malha quadrada de $40\text{ m} \times 40\text{ m}$ ($A = 1{,}600\text{ m}^2$), enterrada a $h = 0{,}6\text{ m}$, com comprimento total de condutores $L_T = 800\text{ m}$, em solo homogêneo de $\rho = 150\ \Omega\cdot\text{m}$. Para uma corrente máxima de falta para a malha $I_G = 4{,}0\text{ kA}$, determine $R_g$ e a GPR.

**Resolução:**
1. Termo auxiliar $\sqrt{20 A} = \sqrt{20 \times 1{,}600} = 178{,}89\text{ m}$.
2. Razão $h\sqrt{20/A} = 0{,}6\sqrt{20/1{,}600} = 0{,}6 \times 0{,}1118 = 0{,}0671$.
3. Resistência da malha (Sverak):
   $$R_g = 150\left[\frac{1}{800} + \frac{1}{178{,}89}\left(1 + \frac{1}{1 + 0{,}0671}\right)\right]$$
   $$R_g = 150\left[0{,}00125 + 0{,}00559 \times 1{,}9371\right] = 150 \times 0{,}01208 = \mathbf{1{,}81\ \Omega}$$
4. Elevação de Potencial de Terra (GPR):
   $$\text{GPR} = 4{,}000 \times 1{,}81 = \mathbf{7{,}240\text{ V}} \;(7{,}24\text{ kV})$$

---

### Exemplo 13.2 (Aplicação Realista / Projeto) — Tensões Toleráveis de Toque e Passo

Para a subestação do Exemplo 13.1, aplica-se camada de brita limpa com $\rho_s = 3{,}000\ \Omega\cdot\text{m}$ e fator $C_s = 0{,}72$. Se a proteção elimina a falta em $t_s = 0{,}5\text{ s}$, calcule $E_{\text{toque50}}$ e $E_{\text{passo50}}$.

**Resolução:**
1. Fator $\frac{0{,}116}{\sqrt{0{,}5}} = \frac{0{,}116}{0{,}7071} = 0{,}1640\text{ V}$.
2. Tensão de toque tolerável:
   $$E_{\text{toque50}} = (1{,}000 + 1{,}5 \times 0{,}72 \times 3{,}000) \times 0{,}1640 = 4{,}240 \times 0{,}1640 = \mathbf{695{,}4\text{ V}}$$
3. Tensão de passo tolerável:
   $$E_{\text{passo50}} = (1{,}000 + 6{,}0 \times 0{,}72 \times 3{,}000) \times 0{,}1640 = 13{,}960 \times 0{,}1640 = \mathbf{2{,}289{,}4\text{ V}}$$

**Interpretação:** A camada de brita eleva drasticamente a resistência de contato dos pés, tornando a subestação segura mesmo quando a GPR alcança vários quilovolts — desde que a malha seja bem projetada para controlar potenciais de malha e transferidos.

---

## 13.5 Boas Práticas, Limitações e Armadilhas

- **Tensão de transferência:** Trilhos, tubulações metálicas ou cercas ligadas à malha podem exportar a GPR para fora da subestação, criando risco fatal fora da área britada.
{: .warning }
- **Tempo de abertura na proteção:** Reduzir $t_s$ (ex.: via relé diferencial de barra ou manutenção seletiva de arco) é uma das formas mais econômicas de reduzir tanto a energia incidente de *arc flash* quanto os requisitos de malha.

---

## 13.6 Exercícios Propostos

1. **(Conceitual)** Descreva os passos obrigatórios de desenergização segura segundo a NR-10 (incluindo LOTO).
2. **(Numérico)** No Exemplo 13.2, qual seria a tensão de toque tolerável se não houvesse camada de brita ($\rho_s = \rho = 150\ \Omega\cdot\text{m}$ e $C_s = 1{,}0$)?
3. **(Numérico)** Um ensaio de Wenner com espaçamento $a = 4\text{ m}$ mediu resistência $R = 3{,}5\ \Omega$. Qual a resistividade aparente $\rho$?
