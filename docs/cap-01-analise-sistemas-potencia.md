---
layout: default
title: "1. Análise de Sistemas de Potência"
nav_order: 2
has_children: false
---

# Capítulo 1 — Análise de Sistemas de Potência

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo estabelece a base matemática e computacional para a análise em regime permanente senoidal de Sistemas Elétricos de Potência (SEP). Os temas cobertos incluem modelos equivalentes de linhas, transformadores e cargas, o sistema **por unidade (pu)**, formulação das matrizes de admitância ($Y_{\text{bus}}$) e impedância de barra ($Z_{\text{bus}}$), técnicas de esparsidade, solução do **fluxo de potência** pelos métodos de Newton-Raphson e desacoplado rápido (FDLF), cálculo de curto-circuito por **componentes simétricas**, equivalentes estáticos (Ward/Thévenin) e análise de contingências ($N-1$).

Ao concluir este capítulo, você será capaz de:
- Converter parâmetros de rede multi-tensão para o sistema pu em uma base comum.
- Montar $Y_{\text{bus}}$ e interpretar sua estrutura esparsa e propriedades topológicas.
- Formular e executar uma iteração do fluxo de potência por Newton-Raphson e pelo método desacoplado rápido.
- Calcular correntes de falta simétricas e assimétricas usando componentes simétricas.
- Avaliar o impacto de contingências simples e aplicar equivalentes estáticos para redução de rede.

---

## 1.2 Fundamentação Teórica e Modelagem Detalhada

### 1.2.1 Sistema Por Unidade (pu)

O sistema por unidade normaliza grandezas elétricas em relação a valores-base de potência aparente trifásica ($S_{\text{base}}$, em MVA) e tensão de linha ($V_{\text{base}}$, em kV). Para um sistema trifásico equilibrado:

$$I_{\text{base}} = \frac{S_{\text{base}}}{\sqrt{3}\,V_{\text{base}}} \quad [\text{kA}], \qquad Z_{\text{base}} = \frac{V_{\text{base}}^2}{S_{\text{base}}} \quad [\Omega]$$

Para converter uma impedância $Z_{\text{pu,velha}}$ expressa em $(S_{\text{velha}}, V_{\text{velha}})$ para uma nova base $(S_{\text{nova}}, V_{\text{nova}})$:

$$Z_{\text{pu,nova}} = Z_{\text{pu,velha}} \left(\frac{V_{\text{velha}}}{V_{\text{nova}}}\right)^2 \left(\frac{S_{\text{nova}}}{S_{\text{velha}}}\right)$$

A grande vantagem do sistema pu é eliminar relações de transformação ideais dos transformadores quando as tensões-base respeitam a relação nominal de espiras, simplificando a modelagem de redes interligadas.

### 1.2.2 Modelos em Regime Permanente e Matrizes $Y_{\text{bus}}$ e $Z_{\text{bus}}$

Linhas de transmissão são modeladas pelo circuito $\pi$ equivalente, com impedância série $z_{km} = r_{km} + jx_{km}$ e susceptância capacitiva total $j b_{km}^{\text{sh}}$ dividida igualmente entre os terminais ($j b_{km}^{\text{sh}}/2$). Transformadores com *tap* fora da nominal ($a : 1$) introduzem assimetria nas admitâncias equivalentes.

A lei de Kirchhoff das correntes em forma matricial define a matriz de admitância de barra $Y_{\text{bus}} \in \mathbb{C}^{N \times N}$:

$$\mathbf{I} = \mathbf{Y}_{\text{bus}}\,\mathbf{V}$$

onde os elementos são dados por:

$$Y_{kk} = y_{k0} + \sum_{m \neq k} y_{km}, \qquad Y_{km} = -y_{km} \quad (k \neq m)$$

Em redes reais com $N \gg 100$ barras, cada barra conecta-se em média a $2$–$4$ vizinhas, tornando $Y_{\text{bus}}$ **altamente esparsa** (mais de 95% de elementos nulos). Técnicas de esparsidade — armazenamento comprimido (CSR/CSC), fatoração $LU$ e ordenação mínima (ex.: algoritmo de Tinney / *Minimum Degree*) — reduzem o custo computacional de $O(N^3)$ para próximo de $O(N)$.

A inversa $\mathbf{Z}_{\text{bus}} = \mathbf{Y}_{\text{bus}}^{-1}$ é cheia e não deve ser calculada explicitamente para fluxo de potência, sendo útil sobretudo em estudos de curto-circuito, pois $Z_{kk}$ representa a impedância de Thévenin vista da barra $k$.

### 1.2.3 Fluxo de Potência: Newton-Raphson e Desacoplado Rápido (FDLF)

As equações de injeção de potência líquida na barra $k$ são:

$$P_k = V_k \sum_{m=1}^{N} V_m \left( G_{km}\cos\theta_{km} + B_{km}\operatorname{sen}\theta_{km} \right)$$

$$Q_k = V_k \sum_{m=1}^{N} V_m \left( G_{km}\operatorname{sen}\theta_{km} - B_{km}\cos\theta_{km} \right)$$

com $\theta_{km} = \theta_k - \theta_m$ e $Y_{km} = G_{km} + jB_{km}$. Classificam-se as barras em: **Slack ($V\theta$)**, **PV (geração)** e **PQ (carga)**. O método de Newton-Raphson lineariza os resíduos $(\Delta\mathbf{P}, \Delta\mathbf{Q})$ via matriz Jacobiana $\mathbf{J}$:

$$\begin{bmatrix} \Delta\mathbf{P} \\ \Delta\mathbf{Q} \end{bmatrix} = \begin{bmatrix} \mathbf{H} & \mathbf{N} \\ \mathbf{M} & \mathbf{L} \end{bmatrix} \begin{bmatrix} \Delta\boldsymbol{\theta} \\ \Delta\mathbf{V}/\mathbf{V} \end{bmatrix}$$

No **Fluxo de Potência Desacoplado Rápido (FDLF)**, em redes de transmissão com $X \gg R$ e pequenos ângulos $\theta_{km}$, desprezam-se os blocos cruzados $\mathbf{N}$ e $\mathbf{M}$, resultando em duas matrizes constantes de susceptância ($\mathbf{B}'$ e $\mathbf{B}''$):

$$\frac{\Delta\mathbf{P}}{\mathbf{V}} = \mathbf{B}'\,\Delta\boldsymbol{\theta}, \qquad \frac{\Delta\mathbf{Q}}{\mathbf{V}} = \mathbf{B}''\,\Delta\mathbf{V}$$

### 1.2.4 Componentes Simétricas e Curto-Circuito

Pelo teorema de Fortescue, qualquer conjunto trifásico desequilibrado $(\dot{I}_a, \dot{I}_b, \dot{I}_c)$ é decomposto nas sequências positiva ($1$), negativa ($2$) e zero ($0$):

$$\begin{bmatrix}\dot{I}_a \\ \dot{I}_b \\ \dot{I}_c\end{bmatrix} = \begin{bmatrix} 1 & 1 & 1 \\ 1 & \alpha^2 & \alpha \\ 1 & \alpha & \alpha^2 \end{bmatrix} \begin{bmatrix}\dot{I}_0 \\ \dot{I}_1 \\ \dot{I}_2\end{bmatrix}, \qquad \alpha = 1\angle 120^\circ$$

Para uma falta **fase-terra (FT)** sólida na barra $k$ com tensão pré-falta $V_f$ (pu), as redes de sequência ficam em série:

$$\dot{I}_{k1} = \dot{I}_{k2} = \dot{I}_{k0} = \frac{V_f}{Z_{kk}^{(1)} + Z_{kk}^{(2)} + Z_{kk}^{(0)}}, \qquad \dot{I}_{fa} = 3\dot{I}_{k0}$$

Para uma falta **trifásica (3F)** equilibrada, apenas a sequência positiva atua: $\dot{I}_{k1} = V_f / Z_{kk}^{(1)}$.

### 1.2.5 Equivalentes Estáticos e Análise de Contingências

O equivalente de **Ward** reduz uma área externa ($E$) retendo apenas as barras de interesse interno ($I$) via eliminação de Gauss (complemento de Schur):

$$\mathbf{Y}_{\text{eq}} = \mathbf{Y}_{II} - \mathbf{Y}_{IE}\mathbf{Y}_{EE}^{-1}\mathbf{Y}_{EI}$$

Na análise de contingências ($N-1$), avalia-se o impacto da saída de linhas ou geradores usando índices de severidade (PI) de fluxo e tensão, frequentemente acelerados por fatores de sensibilidade lineares (PTDF/LODF).

---

## 1.3 Diagrama em Blocos — Fluxo de Análise de Rede

```mermaid
flowchart LR
    A["Dados de Rede<br/>(Barras, Linhas, Trafos)"] --> B["Conversão para pu<br/>(Sbase, Vbase)"]
    B --> C["Montagem de Ybus<br/>(Armazenamento Esparso)"]
    C --> D["Fluxo de Potência<br/>(Newton-Raphson / FDLF)"]
    D --> E["Perfis V, θ, Fluxos<br/>e Perdas"]
    E --> F["Contingências N-1<br/>(LODF / Reavaliação)"]
    E --> G["Curto-Circuito<br/>(Componentes Simétricas)"]
    F --> H["Relatório de Segurança<br/>e Limites Operativos"]
    G --> H
```

O diagrama evidencia como a base comum em pu alimenta a construção esparsa de $\mathbf{Y}_{\text{bus}}$, que serve de núcleo tanto para a convergência do fluxo de potência (regime normal e contingências) quanto para a obtenção das impedâncias equivalentes de sequência no cálculo de curto-circuito.

---

## 1.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 1.1 (Aplicação Fundamental) — Conversão em pu e Curto-Circuito Fase-Terra

Um gerador síncrono de $S_n = 50\text{ MVA}$, $V_n = 13{,}8\text{ kV}$, possui reatâncias subtransitórias $x_1 = x_2 = 0{,}18\text{ pu}$ e $x_0 = 0{,}08\text{ pu}$ (na própria base), conectado diretamente à terra. Um transformador elevador de $60\text{ MVA}$, $13{,}8/230\text{ kV}$ ($\Delta\text{–Y}_g$), tem reatância $x_T = 0{,}10\text{ pu}$ na sua base. Adotando $S_{\text{base}} = 100\text{ MVA}$ e $V_{\text{base}} = 230\text{ kV}$ no lado de AT, calcule a corrente de falta fase-terra sólida (em kA) no lado de 230 kV (desprezando resistências e assumindo $V_f = 1{,}0\text{ pu}$).

**Resolução:**
1. Conversão das reatâncias para a base comum ($100\text{ MVA}$, $13{,}8\text{ kV}$ no lado BT / $230\text{ kV}$ no lado AT):
   - Gerador: $x_{1,\text{novo}} = x_{2,\text{novo}} = 0{,}18 \times \frac{100}{50} = 0{,}36\text{ pu}$; $x_{0,\text{novo}} = 0{,}08 \times \frac{100}{50} = 0{,}16\text{ pu}$.
   - Transformador: $x_{T,\text{novo}} = 0{,}10 \times \frac{100}{60} = 0{,}1667\text{ pu}$.
2. Impedâncias de Thévenin vistas da barra de 230 kV:
   - Como o enrolamento de AT é $\text{Y}_g$ e o de BT é $\Delta$, a sequência zero do gerador **fica isolada** do lado de AT; apenas o transformador fecha o caminho de sequência zero para a terra.
   - $Z_{1} = Z_{2} = j(0{,}36 + 0{,}1667) = j0{,}5267\text{ pu}$.
   - $Z_{0} = j0{,}1667\text{ pu}$.
3. Corrente de sequência e de falta em pu:
   $$I_0 = I_1 = I_2 = \frac{1{,}0}{j(0{,}5267 + 0{,}5267 + 0{,}1667)} = \frac{1{,}0}{j1{,}2201} = -j0{,}8196\text{ pu}$$
   $$|I_{fa}| = 3|I_0| = 3 \times 0{,}8196 = 2{,}4588\text{ pu}$$
4. Conversão para kA:
   $$I_{\text{base,AT}} = \frac{100}{\sqrt{3} \times 230} = 0{,}2510\text{ kA}$$
   $$|I_{fa}| = 2{,}4588 \times 0{,}2510 = \mathbf{0{,}617\text{ kA}} \;(617\text{ A})$$

**Interpretação:** A ligação $\Delta\text{–Y}_g$ do transformador bloqueia a sequência zero do gerador, mas oferece um caminho de baixa reatância ($0{,}1667\text{ pu}$) à falta FT no lado de 230 kV, fazendo com que a falta fase-terra ($2{,}46\text{ pu}$) supere a falta trifásica ($1/0{,}5267 = 1{,}90\text{ pu}$).

---

### Exemplo 1.2 (Aplicação Realista / Projeto) — Uma Iteração de Newton-Raphson em Sistema de 2 Barras

Uma barra Slack ($1$) mantém $\dot{V}_1 = 1{,}00\angle 0^\circ\text{ pu}$ e alimenta uma barra de carga PQ ($2$) por uma linha puramente reativa com $x_{12} = 0{,}20\text{ pu}$ ($b_{12}^{\text{sh}} = 0$). A carga consome $P_L = 0{,}80\text{ pu}$ e $Q_L = 0{,}40\text{ pu}$. Partindo do *flat start* ($V_2^{(0)} = 1{,}00\text{ pu}, \theta_2^{(0)} = 0^\circ$), execute a primeira iteração de Newton-Raphson para estimar $V_2^{(1)}$ e $\theta_2^{(1)}$.

**Resolução:**
1. Matriz admitância: $y_{12} = \frac{1}{j0{,}20} = -j5{,}0\text{ pu}$. Assim, $Y_{21} = +j5{,}0$, $Y_{22} = -j5{,}0$, logo $G_{21}=G_{22}=0$, $B_{21}=5{,}0$ e $B_{22}=-5{,}0$.
2. Injeções especificadas na barra 2 (convenção geração positiva): $P_2^{\text{esp}} = -0{,}80\text{ pu}$, $Q_2^{\text{esp}} = -0{,}40\text{ pu}$.
3. Valores calculados no *flat start*: $P_2^{(0)} = 0$, $Q_2^{(0)} = 0$. Resíduos:
   $$\Delta P_2^{(0)} = -0{,}80 - 0 = -0{,}80\text{ pu}, \qquad \Delta Q_2^{(0)} = -0{,}40 - 0 = -0{,}40\text{ pu}$$
4. Elementos da Jacobiana na barra 2:
   - $H_{22} = \frac{\partial P_2}{\partial \theta_2} = V_2 V_1 B_{21}\cos\theta_{21} = 1 \cdot 1 \cdot 5 \cdot 1 = 5{,}0$
   - $N_{22} = V_2\frac{\partial P_2}{\partial V_2} = 0$
   - $M_{22} = \frac{\partial Q_2}{\partial \theta_2} = 0$
   - $L_{22} = V_2\frac{\partial Q_2}{\partial V_2} = -2 V_2^2 B_{22} - V_2 V_1 B_{21}\cos\theta_{21} = -2(1)(-5) - 5 = 5{,}0$
5. Atualização das variáveis de estado:
   $$\Delta\theta_2 = \frac{-0{,}80}{5{,}0} = -0{,}16\text{ rad} = -9{,}17^\circ \implies \theta_2^{(1)} = -9{,}17^\circ$$
   $$\frac{\Delta V_2}{V_2^{(0)}} = \frac{-0{,}40}{5{,}0} = -0{,}08 \implies V_2^{(1)} = 1{,}00 - 0{,}08 = \mathbf{0{,}92\text{ pu}}$$

**Verificação:** Como a linha é puramente reativa, o acoplamento $P-\theta$ e $Q-V$ é exato na primeira iteração. Na segunda iteração, a não linearidade de $\cos\theta_{21}$ ajustará $V_2$ para próximo de $0{,}904\text{ pu}$ (abaixo do limite típico de $0{,}95\text{ pu}$, indicando necessidade de compensação reativa).

---

## 1.5 Boas Práticas, Limitações e Armadilhas

- **Nunca inverta explicitamente $\mathbf{Y}_{\text{bus}}$** em redes de grande porte; utilize fatoração $LU$ esparsa com ordenação mínima.
{: .important }
- **Divergência do FDLF:** O método desacoplado rápido perde precisão e pode divergir em alimentadores de distribuição onde a razão $R/X$ é elevada ($\ge 0{,}5$). Nesses casos, prefira Newton-Raphson completo ou varredura *forward-backward*.
{: .warning }
- **Bases de tensão em transformadores:** Ao incluir *taps* fora da nominal, certifique-se de manter a razão nominal na definição das bases e modelar apenas o desvio relativo $a = t_{\text{atual}}/t_{\text{nom}}$ em pu.

---

## 1.6 Exercícios Propostos

1. **(Conceitual)** Explique por que o armazenamento esparso e a ordenação de Tinney reduzem drasticamente o número de preenchimentos (*fill-ins*) na fatoração triangular de $\mathbf{Y}_{\text{bus}}$.
2. **(Numérico)** Em um sistema trifásico de 138 kV com $S_{\text{base}} = 100\text{ MVA}$, uma linha possui $Z = 15 + j60\ \Omega$. Determine $Z_{\text{pu}}$ e recalcule o valor caso a base passe para $S_{\text{base}} = 250\text{ MVA}$ e $V_{\text{base}} = 132\text{ kV}$.
3. **(Numérico)** Execute a segunda iteração de Newton-Raphson para o Exemplo 1.2 e compare o erro nos resíduos $\Delta P_2$ e $\Delta Q_2$.
4. **(Projeto)** Para um sistema de 3 barras, escreva em Python/NumPy a montagem de $\mathbf{Y}_{\text{bus}}$ e calcule os fatores LODF para a saída de cada linha individualmente.
