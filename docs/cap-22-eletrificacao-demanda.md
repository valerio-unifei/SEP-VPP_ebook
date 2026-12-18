---
layout: default
title: "22. Eletrificação da Demanda"
nav_order: 23
has_children: false
---

# Capítulo 22 — Eletrificação da Demanda: Veículos Elétricos (EV/V2G), *Data Centers* e Hidrogênio

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 22.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo analisa as grandes novas cargas da transição energética: a recarga de **veículos elétricos (EV)** com gestão inteligente (**V1G** e **V2G**), os perfis de carga dinâmica, confiabilidade e conexão de ***data centers* de alta densidade (IA)**, e a operação de **eletrolisadores de hidrogênio** como cargas flexíveis para aproveitamento energético e redução de *curtailment*.

---

## 22.2 Fundamentação Teórica e Modelagem Detalhada

### 22.2.1 Veículos Elétricos: Recarga Não Controlada, V1G e V2G

- **Recarga não controlada:** Concentra-se no início da noite (retorno para casa), coincidindo com a ponta do sistema e acelerando envelhecimento térmico de transformadores de distribuição.
- **V1G (*Smart Charging* unidirecional):** Modula a potência de recarga conforme preço, sinais do operador ou geração solar excedente.
- **V2G (*Vehicle-to-Grid* bidirecional):** Permite que baterias ociosas de EVs injetem potência ativa/reativa de volta à rede ou microgrid, atuando como recursos distribuídos de uma **Usina Virtual (VPP)**.

### 22.2.2 *Data Centers* de Alta Densidade (IA)

*Data centers* modernos para treinamento e inferência de IA operam em escalas de dezenas a centenas de MW com fator de carga elevado ($0{,}80\text{–}0{,}95$), porém apresentam **rampas rápidas de potência** durante sincronização de GPUs. A eficiência energética é medida pelo **PUE (*Power Usage Effectiveness*)**:

$$\text{PUE} = \frac{P_{\text{total da instalação}}}{P_{\text{equipamentos de TI}}}$$

*(valores típicos: $1{,}1\text{–}1{,}3$ em instalações modernas otimizadas).*

### 22.2.3 Eletrolisadores como Cargas Flexíveis

Eletrolisadores (PEM e alcalinos) podem modular sua potência consumida rapidamente para absorver excedentes eólicos e solares em horas de *curtailment* ou PLD baixo, reduzindo o custo nivelado do hidrogênio ($\text{LCOH}$) e aliviando congestionamentos da transmissão.

---

## 22.3 Diagrama em Blocos — Agregação de Cargas Flexíveis em uma VPP

```mermaid
flowchart LR
    VPP["Plataforma VPP<br/>(Previsão + Otimização + Preço)"] --> EV["Frota EV<br/>(V1G / V2G)"]
    VPP --> DC["Data Center<br/>(UPS / BESS + Flexibilidade)"]
    VPP --> H2["Eletrolisador PEM<br/>(Absorção de Curtailment)"]
    EV -.-> GRID["Rede Elétrica<br/>(Serviços Ancilares / Pico)"]
    DC -.-> GRID
    H2 -.-> GRID
```

---

## 22.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 22.1 (Aplicação Fundamental) — Sobrecarga de Transformador por EVs e Mitigação V1G

Um transformador de distribuição de $150\text{ kVA}$ atende $40$ residências com carga de ponta atual de $115\text{ kW}$ ($\text{FP} = 0{,}92$). Se $10$ moradores conectarem carregadores residenciais de $7{,}4\text{ kW}$ simultaneamente (sem controle), verifique o carregamento. Qual potência máxima média por carregador (V1G) mantém o trafo em até $95\%$ da potência nominal?

**Resolução:**
1. Carga aparente inicial: $S_0 = 115 / 0{,}92 = 125{,}0\text{ kVA}$ ($83{,}3\%$).
2. Com $10$ EVs em carga plena (assumindo $\text{FP}_{\text{EV}} = 1{,}0$):
   $$P_{\text{tot}} = 115 + 10(7{,}4) = 189{,}0\text{ kW}, \qquad Q_{\text{tot}} = 115\tan(\arccos 0{,}92) = 48{,}99\text{ kvar}$$
   $$S_{\text{tot}} = \sqrt{189^2 + 48{,}99^2} = \mathbf{195{,}2\text{ kVA}} \;(130{,}2\% \text{ — sobrecarga severa!})$$
3. Limite de $95\%$ do trafo: $S_{\lim} = 0{,}95 \times 150 = 142{,}5\text{ kVA}$.
   $$P_{\lim} = \sqrt{142{,}5^2 - 48{,}99^2} = 133{,}8\text{ kW}$$
   $$P_{\text{EV,máx}} = \frac{133{,}8 - 115}{10} = \mathbf{1{,}88\text{ kW por EV}}$$

**Interpretação:** O controle V1G evita a troca imediata do transformador, modulando os carregadores durante o pico noturno e liberando potência plena na madrugada.

---

### Exemplo 22.2 (Aplicação Realista / Projeto) — Demanda Total de um *Data Center* de IA

Um *data center* de IA possui carga crítica de TI de $P_{\text{TI}} = 40\text{ MW}$ e $\text{PUE} = 1{,}25$, com fator de potência corrigido na subestação para $\text{FP} = 0{,}98$. Calcule a potência ativa total, a potência aparente demandada (MVA) e a energia consumida anualmente (GWh/ano) para fator de utilização médio de $85\%$.

**Resolução:**
1. Potência ativa total (TI + refrigeração + perdas elétricas):
   $$P_{\text{total}} = \text{PUE} \times P_{\text{TI}} = 1{,}25 \times 40 = \mathbf{50{,}0\text{ MW}}$$
2. Potência aparente de conexão:
   $$S = \frac{50{,}0}{0{,}98} = \mathbf{51{,}02\text{ MVA}}$$
3. Consumo anual:
   $$E_{\text{ano}} = 50{,}0 \times 8{,}760 \times 0{,}85 = 372{,}300\text{ MWh} \approx \mathbf{372{,}3\text{ GWh/ano}}$$

---

## 22.5 Boas Práticas, Limitações e Armadilhas

- **Harmônicos e qualidade em recarga rápida:** Estações DC *fast-charging* (50–350 kW) exigem retificadores ativos (AFE) com baixa distorção harmônica de corrente.
{: .note }
- **Rampas de *data centers*:** Grandes clusters de GPU podem variar dezenas de megawatts em segundos; sistemas BESS locais ajudam a suavizar rampas na rede.

---

## 22.6 Exercícios Propostos

1. **(Conceitual)** Compare V1G e V2G em termos de complexidade de hardware, degradação da bateria e receita potencial para o proprietário do EV.
2. **(Numérico)** No Exemplo 22.2, se o PUE for reduzido de $1{,}25$ para $1{,}12$ por meio de refrigeração líquida, qual a economia anual de energia (MWh/ano)?
3. **(Projeto)** Esboce uma estratégia de operação para acoplar um eletrolisador de $20\text{ MW}$ a um parque eólico sujeito a *curtailment* noturno.
