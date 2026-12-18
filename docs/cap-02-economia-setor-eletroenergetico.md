---
layout: default
title: "2. Economia do Setor Eletroenergético"
nav_order: 3
has_children: false
---

# Capítulo 2 — Economia do Setor Eletroenergético

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 2.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo integra fundamentos de microeconomia, engenharia econômica e regulação de mercados ao setor elétrico. São abordados a análise de investimentos via **Valor Presente Líquido (VPL)**, o **Custo Marginal de Operação (CMO)**, a **coordenação hidrotérmica**, o conceito de **monopólio natural**, a reestruturação setorial com desverticalização, tarifas de uso de rede (**TUST/TUSD**), ambientes de contratação (**ACR/ACL**), leilões, contratos e a **interação gás–eletricidade**.

Ao concluir este capítulo, você será capaz de:
- Avaliar a viabilidade econômico-financeira de projetos de geração e transmissão via VPL e Custo Nivelado de Energia (LCOE).
- Interpretar economicamente o CMO e o valor da água no despacho hidrotérmico.
- Diferenciar atividades competitivas (geração/comercialização) de monopólios naturais (transmissão/distribuição).
- Estruturar análises de risco e exposição financeira nos ambientes ACR e ACL.

---

## 2.2 Fundamentação Teórica e Modelagem Detalhada

### 2.2.1 Análise de Investimentos: VPL e LCOE

O Valor Presente Líquido (VPL) de um empreendimento com investimento inicial $I_0$, fluxos de caixa líquidos anuais $FC_t$ e taxa mínima de atratividade (TMA) $r$ ao longo de $T$ anos é:

$$\text{VPL} = -I_0 + \sum_{t=1}^{T} \frac{FC_t}{(1+r)^t}$$

Um projeto é economicamente atrativo quando $\text{VPL} > 0$. Para comparar tecnologias distintas de geração, utiliza-se o **LCOE** (*Levelized Cost of Energy*, em R\$/MWh):

$$\text{LCOE} = \frac{I_0 + \sum_{t=1}^{T} \frac{O\&M_t + C_{\text{comb},t}}{(1+r)^t}}{\sum_{t=1}^{T} \frac{E_t}{(1+r)^t}}$$

### 2.2.2 Microeconomia, Custo Marginal (CMO) e Coordenação Hidrotérmica

No despacho econômico, maximiza-se o bem-estar social (ou minimiza-se o custo operativo total) sujeito ao atendimento da demanda $D$:

$$\min \sum_{i=1}^{N} C_i(P_i) \quad \text{s.a.} \quad \sum_{i=1}^{N} P_i = D$$

O multiplicador de Lagrange $\lambda$ associado à equação de balanço de potência define o **Custo Marginal de Operação (CMO)**:

$$\text{CMO} = \lambda = \frac{dC_i(P_i)}{dP_i} \quad [\text{R\$/MWh}]$$

Em sistemas hidrotérmicos como o brasileiro, o custo variável imediato da água é praticamente nulo, mas o uso presente reduz o armazenamento futuro e pode forçar o despacho de usinas térmicas caras (ou até déficit). Assim, a decisão ótima equilibra o **Custo Imediato (CI)** e o **Custo Futuro (CF)** por meio da Programação Dinâmica Dual Estocástica (PDDE):

$$\min \big( CI(u_t) + \mathbb{E}[CF(x_{t+1})] \big)$$

O **valor da água** é a derivada negativa do custo futuro em relação ao volume armazenado: $-\partial CF / \partial V$.

### 2.2.3 Monopólio Natural, Reestruturação e Tarifas (TUST/TUSD)

Redes de transmissão e distribuição apresentam economias de escala e custos fixos elevados, caracterizando **monopólios naturais** (função de custo subaditiva). Por isso, são reguladas por agências (no Brasil, ANEEL), enquanto geração e comercialização foram abertas à competição. O acesso à rede é remunerado por:
- **TUST** (Tarifa de Uso do Sistema de Transmissão) — calculada via metodologia nodal (sinal locacional).
- **TUSD** (Tarifa de Uso do Sistema de Distribuição) — remunera fio, perdas e encargos no nível de distribuição.

### 2.2.4 Ambientes de Contratação (ACR/ACL), Leilões e Interação Gás–Eletricidade

No modelo brasileiro, convivem dois ambientes:
- **ACR (Ambiente de Contratação Regulada):** Distribuidoras compram energia via leilões públicos promovidos pela CCEE/ANEEL para atender consumidores cativos.
- **ACL (Ambiente de Contratação Livre):** Geradores, comercializadores e consumidores livres negociam bilateralmente preço, prazo, volume e sazonalização.

A **interação gás–eletricidade** decorre do papel das termelétricas a gás natural (ciclo combinado/aberto) como reserva despachável em períodos secos ou de baixa geração renovável. Restrições de pressão e capacidade nos gasodutos impõem acoplamento operacional entre despacho elétrico e contratos *take-or-pay* / *ship-or-pay* de gás.

---

## 2.3 Diagrama em Blocos — Formação de Preço e Contratação

```mermaid
flowchart LR
    A["Cenários Hidrológicos<br/>e Demanda"] --> B["PDDE / Coordenação<br/>Hidrotérmica"]
    B --> C["CMO / Valor da Água<br/>(R$/MWh)"]
    C --> D["Formação de PLD<br/>(Curto Prazo - CCEE)"]
    C --> E["Sinal de Expansão<br/>(Leilões ACR / PPAs ACL)"]
    D --> F["Liquidação Financeira<br/>(Contratos + Exposição)"]
    E --> F
    G["Custos de Rede<br/>(TUST / TUSD)"] --> F
```

A integração entre hidrologia, gás e carga define o CMO e o PLD no curto prazo, enquanto contratos de longo prazo (ACR/ACL) e tarifas reguladas de rede garantem estabilidade financeira e sinalização econômica para expansão.

---

## 2.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 2.1 (Aplicação Fundamental) — VPL de uma Usina Solar Fotovoltaica Distribuída

Um empreendimento solar de $1{,}0\text{ MW}_{\text{ac}}$ exige investimento inicial $I_0 = \text{R\$ } 3{,}8\text{ milhões}$. A geração esperada é $E = 1{,}600\text{ MWh/ano}$, comercializada a $\text{R\$ } 320/\text{MWh}$, com custo anual de O&M de $\text{R\$ } 62\text{ mil/ano}$ durante $T = 20$ anos. Para uma TMA de $r = 10\%$ a.a., calcule o VPL (desprezando impostos e degradação anual para primeira aproximação).

**Resolução:**
1. Receita anual bruta: $1{,}600 \times 320 = \text{R\$ } 512{,}000/\text{ano}$.
2. Fluxo de caixa líquido anual: $FC = 512{,}000 - 62{,}000 = \text{R\$ } 450{,}000/\text{ano}$.
3. Fator de valor presente de uma série uniforme:
   $$\text{PVF}(10\%, 20) = \frac{1 - (1+0{,}10)^{-20}}{0{,}10} = \frac{1 - 0{,}14864}{0{,}10} = 8{,}5136$$
4. Valor Presente Líquido:
   $$\text{VPL} = -3{,}800{,}000 + 450{,}000 \times 8{,}5136 = -3{,}800{,}000 + 3{,}831{,}120 = \mathbf{+\text{R\$ } 31{,}120}$$

**Interpretação:** O projeto é marginalmente viável ($\text{VPL} > 0$, porém estreito em relação ao CAPEX). Uma queda de apenas 1% na geração ou no preço da energia tornaria o VPL negativo, justificando análise de sensibilidade e mitigação via contratos indexados.

---

### Exemplo 2.2 (Aplicação Realista / Projeto) — Despacho Econômico Térmico e Cálculo do CMO

Duas termelétricas atendem a uma carga de $D = 400\text{ MW}$ (sem perdas). Suas funções de custo horário (em R\$/h) são:
- Usina 1: $C_1(P_1) = 1{,}500 + 180\,P_1 + 0{,}25\,P_1^2$
- Usina 2: $C_2(P_2) = 2{,}000 + 210\,P_2 + 0{,}15\,P_2^2$

Determine o despacho ótimo $(P_1^*, P_2^*)$, o CMO e o custo horário total mínimo.

**Resolução:**
1. Custos marginais individuais:
   $$\frac{dC_1}{dP_1} = 180 + 0{,}50\,P_1, \qquad \frac{dC_2}{dP_2} = 210 + 0{,}30\,P_2$$
2. Igualando os custos marginais ao CMO ($\lambda$):
   $$180 + 0{,}50\,P_1 = 210 + 0{,}30\,P_2 \implies 0{,}50\,P_1 - 0{,}30\,P_2 = 30$$
3. Substituindo $P_2 = 400 - P_1$:
   $$0{,}50\,P_1 - 0{,}30(400 - P_1) = 30 \implies 0{,}80\,P_1 = 150 \implies P_1^* = \mathbf{187{,}5\text{ MW}}$$
   $$P_2^* = 400 - 187{,}5 = \mathbf{212{,}5\text{ MW}}$$
4. Custo Marginal de Operação (CMO):
   $$\lambda = 180 + 0{,}50(187{,}5) = \mathbf{\text{R\$ } 273{,}75/\text{MWh}}$$
5. Custo total:
   - $C_1 = 1{,}500 + 180(187{,}5) + 0{,}25(187{,}5)^2 = 44{,}039{,}06\text{ R\$/h}$
   - $C_2 = 2{,}000 + 210(212{,}5) + 0{,}15(212{,}5)^2 = 53{,}398{,}44\text{ R\$/h}$
   - $C_{\text{total}} = \mathbf{\text{R\$ } 97{,}437{,}50/\text{h}}$

**Interpretação:** Qualquer megawatt adicional na demanda custaria exatamente R\$ 273,75/h no ótimo. Despachar igualmente 200 MW em cada usina elevaria o custo total.

---

## 2.5 Boas Práticas, Limitações e Armadilhas

- **Confundir custo médio com custo marginal:** A decisão de despacho depende exclusivamente da derivada do custo variável ($\text{CMO}$), nunca do custo fixo afundado.
{: .note }
- **Ignorar o acoplamento gás–eletricidade:** Contratos inflexíveis de gás (*take-or-pay*) podem obrigar o despacho mínimo de termelétricas mesmo quando o CMO seria inferior ao custo do combustível.
{: .warning }

---

## 2.6 Exercícios Propostos

1. **(Conceitual)** Por que o conceito de monopólio natural justifica a regulação tarifária na transmissão e distribuição, mas não impede a competição na geração?
2. **(Numérico)** No Exemplo 2.1, calcule o LCOE do projeto solar considerando $r = 10\%$ a.a. e compare-o com o preço de venda de R\$ 320/MWh.
3. **(Numérico)** Repita o Exemplo 2.2 adicionando a restrição de geração máxima $P_1 \le 150\text{ MW}$. Qual o novo CMO do sistema?
4. **(Projeto)** Pesquise e compare as principais diferenças de alocação de risco de preço e volume entre um contrato por quantidade e um contrato por disponibilidade no ACR.
