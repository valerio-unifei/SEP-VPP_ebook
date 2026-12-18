---
layout: default
title: "11. Coordenação de Proteções"
nav_order: 12
has_children: false
---

# Capítulo 11 — Coordenação de Proteções em Sistemas Elétricos: da Geração Clássica às Usinas Virtuais (VPP)

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 11.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo percorre os princípios fundamentais de proteção (**seletividade, sensibilidade, velocidade, confiabilidade e CTI**), funções **ANSI** na geração (**87G, 87T, 64G, 40, 32, 46, 51V, 78, 81**), transmissão (**21, 87L, 87B, 50BF e teleproteção**) e distribuição clássica (**50/51, religadores, fusíveis, *fuse-saving* vs. *fuse-blowing***), além dos impactos da geração distribuída (**cegueira de proteção, atuação simpática, 67/67N, ajustes adaptativos**), operação de *microgrids* e requisitos anti-ilhamento e mitigação de *mass tripping* em **VPPs**.

---

## 11.2 Fundamentação Teórica e Modelagem Detalhada

### 11.2.1 Princípios e Intervalo de Tempo de Coordenação (CTI)

Para que a proteção de retaguarda não atue indevidamente antes da proteção principal, exige-se um intervalo de coordenação (**CTI** — *Coordination Time Interval*):

$$\text{CTI} = t_{\text{disj}} + t_{\text{sobrecurso}} + t_{\text{margem}} \approx 0{,}20\text{ a }0{,}40\text{ s}$$

(tipicamente $0{,}25\text{–}0{,}30\text{ s}$ para relés numéricos modernos).

### 11.2.2 Curvas de Tempo Inverso IEC 60255 (Função 51)

O tempo de atuação de um relé de sobrecorrente temporizado (51) segundo a IEC 60255 é:

$$t = \text{TMS} \cdot \frac{k}{(I/I_p)^\alpha - 1}$$

onde $I_p$ é a corrente de *pickup*, $\text{TMS}$ é o multiplicador de tempo e $(k, \alpha)$ definem a curva:
- **Normalmente Inversa (NI):** $k = 0{,}14$, $\alpha = 0{,}02$
- **Muito Inversa (VI):** $k = 13{,}5$, $\alpha = 1{,}0$
- **Extremamente Inversa (EI):** $k = 80{,}0$, $\alpha = 2{,}0$

![Coordenograma TCC — Seletividade e CTI]({{ '/assets/images/fig-cap11-tcc.svg' | relative_url }}){: .tech-figure }
*Figura 11.1 — Coordenograma tempo × corrente (TCC) ilustrando a coordenação entre relé 51 de jusante, elo fusível e relé de montante respeitando o CTI.*
{: .fig-caption }

### 11.2.3 Principais Funções ANSI por Segmento

- **Geração:** 87G (diferencial de gerador), 87T (diferencial de trafo), 64G (terra estator), 40 (perda de excitação), 32 (potência reversa), 46 (desequilíbrio/seq. negativa), 51V (sobrecorrente com restrição de tensão), 78 (perda de sincronismo), 81 (sub/sobrefrequência).
- **Transmissão:** 21 (distância / zonas 1, 2 e 3), 87L (diferencial de linha), 87B (diferencial de barra), 50BF (falha de disjuntor) e esquemas de teleproteção (POTT/PUTT).
- **Distribuição e GD/VPP:** 50/51, 50N/51N, 67/67N (direcional de sobrecorrente). Em redes com GD, a corrente bidirecional causa **cegueira de proteção** (*blinding*) e **atuação simpática** (*sympathetic tripping*), exigindo 67/67N, ajustes adaptativos e proteção anti-ilhamento (ROCOF/81R e salto vetorial).

---

## 11.3 Diagrama em Blocos — Coordenação Adaptativa em Rede com GD/VPP

```mermaid
flowchart LR
    MOD["Modo da Rede<br/>(Conectada / Ilhada)"] --> CTRL["Gerenciador de Proteção<br/>Adaptativa / VPP"]
    MEAS["Correntes e Tensões<br/>(TCs / TPs → Relés IED)"] --> CTRL
    CTRL -->|"Grupo de Ajuste Ativo"| R67["Relés 67/67N, 50/51,<br/>21, 87 e 81/ROCOF"]
    R67 -->|"Trip / Bloqueio"| CB["Disjuntores e<br/>Religadores"]
    CB -.->|"Intertravamento 50BF /<br/>Anti-ilhamento"| CTRL
```

---

## 11.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 11.1 (Aplicação Fundamental) — Coordenação de Dois Relés 51 (IEC NI)

Um alimentador possui relé de jusante **R1** ($I_{p1} = 200\text{ A}$, $\text{TMS}_1 = 0{,}25$) e relé de montante **R2** ($I_{p2} = 300\text{ A}$). Ambas as unidades usam curva IEC Normalmente Inversa ($k = 0{,}14, \alpha = 0{,}02$). Para uma corrente máxima de falta de $I_{cc} = 2{,}000\text{ A}$, determine $\text{TMS}_2$ para garantir $\text{CTI} = 0{,}30\text{ s}$.

**Resolução:**
1. Tempo de atuação de R1 em $2{,}000\text{ A}$ ($M_1 = 2{,}000/200 = 10$):
   $$t_1 = 0{,}25 \cdot \frac{0{,}14}{10^{0{,}02} - 1} = \frac{0{,}035}{1{,}04713 - 1} = \mathbf{0{,}743\text{ s}}$$
2. Tempo mínimo desejado para R2:
   $$t_2 = t_1 + \text{CTI} = 0{,}743 + 0{,}300 = \mathbf{1{,}043\text{ s}}$$
3. Cálculo de $\text{TMS}_2$ ($M_2 = 2{,}000/300 = 6{,}667$):
   $$M_2^{0{,}02} - 1 = 6{,}667^{0{,}02} - 1 = 1{,}03866 - 1 = 0{,}03866$$
   $$\text{TMS}_2 = \frac{1{,}043 \times 0{,}03866}{0{,}14} = \mathbf{0{,}288} \;\rightarrow\; \text{adota-se } \mathbf{0{,}30}$$

**Verificação:** Com $\text{TMS}_2 = 0{,}30$, $t_2 = 1{,}086\text{ s}$, resultando em $\text{CTI}_{\text{efetivo}} = 1{,}086 - 0{,}743 = 0{,}343\text{ s} \ge 0{,}30\text{ s}$.

---

### Exemplo 11.2 (Aplicação Realista / Projeto) — Zonas da Proteção de Distância (ANSI 21)

Uma linha de transmissão de $100\text{ km}$ tem impedância total $Z_L = 40\angle 80^\circ\ \Omega$ (primário). A linha adjacente mais curta a jusante tem $Z_{\text{adj}} = 25\angle 80^\circ\ \Omega$. Com relação de transformação $\text{RTC} = 1{,}000/5 = 200$ e $\text{RTP} = 230{,}000/115 = 2{,}000$, calcule os alcances secundários das Zonas 1 e 2.

**Resolução:**
1. Fator de conversão de impedância primária para secundária:
   $$K_Z = \frac{\text{RTC}}{\text{RTP}} = \frac{200}{2{,}000} = 0{,}10$$
2. **Zona 1** (80% da linha protegida, instantânea):
   $$Z_{1,\text{sec}} = 0{,}80 \times 40 \times 0{,}10 = \mathbf{3{,}20\angle 80^\circ\ \Omega}$$
3. **Zona 2** (120% da linha protegida ou 100% + 50% da linha adjacente mais curta — adota-se o maior que não invada a zona 1 adjacente):
   - Critério 1 ($120\%$ da linha): $1{,}20 \times 40 = 48\ \Omega$ (primário)
   - Critério 2 ($100\% + 50\%$ da adjacente): $40 + 0{,}5 \times 25 = 52{,}5\ \Omega$ (primário)
   - Em secundário (adotando $48\ \Omega$ para evitar sobrealcance na adjacente):
   $$Z_{2,\text{sec}} = 48 \times 0{,}10 = \mathbf{4{,}80\angle 80^\circ\ \Omega}$$

---

## 11.5 Boas Práticas, Limitações e Armadilhas

- **Mitigação de *mass tripping* em VPPs:** Ajustes de subfrequência (81U) e *ride-through* excessivamente sensíveis podem desconectar simultaneamente milhares de inversores FV durante um distúrbio normal de transmissão, agravando o colapso de frequência.
{: .warning }
- **Saturação de TC:** Altas correntes de falta com componente CC assimétrica podem saturar o núcleo do TC, causando falha de atuação em relés 50/51 ou falsa operação em relés diferenciais 87 se não houver estabilização.

---

## 11.6 Exercícios Propostos

1. **(Conceitual)** Compare as filosofias *fuse-saving* (economia de fusível) e *fuse-blowing* (queima de fusível) em redes de distribuição com religadores.
2. **(Numérico)** No Exemplo 11.1, verifique se a coordenação se mantém em $I_{cc} = 500\text{ A}$ com $\text{TMS}_2 = 0{,}30$.
3. **(Conceitual)** Explique o fenômeno da cegueira de proteção causada por uma usina solar conectada no meio de um alimentador radial.
