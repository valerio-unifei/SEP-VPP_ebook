---
layout: default
title: "20. Geração Nuclear e LDES"
nav_order: 21
has_children: false
---

# Capítulo 20 — Geração Nuclear e Armazenamento de Longa Duração (LDES)

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 20.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo apresenta os princípios da **fissão nuclear**, reatores convencionais (**PWR/BWR**) e **Reatores Modulares Pequenos (SMRs)**, bem como as principais tecnologias de **armazenamento de longa duração (LDES — *Long-Duration Energy Storage*)**, incluindo **usinas hidrelétricas reversíveis (UHR)**, **ar comprimido (CAES)**, **armazenamento térmico industrial** e **hidrogênio/amônia verde**.

---

## 20.2 Fundamentação Teórica e Modelagem Detalhada

### 20.2.1 Fissão Nuclear, PWR/BWR e SMRs

Na fissão do $^{235}\text{U}$ por nêutrons térmicos, cada reação libera cerca de $200\text{ MeV}$ ($\approx 3{,}2 \times 10^{-11}\text{ J}$), resultando em densidade energética milhões de vezes superior à combustão química. A eficiência térmica de usinas nucleares de água leve (LWR) situa-se tipicamente em $32\%\text{–}36\%$:
- **PWR (Pressurized Water Reactor):** Dois circuitos de água separados por gerador de vapor (evita contato de vapor radioativo com a turbina).
- **BWR (Boiling Water Reactor):** Um único circuito direto onde a água ferve no vaso do reator.
- **SMRs (Small Modular Reactors):** Potência elétrica $\le 300\text{ MW}_e$ por módulo, fabricação industrial seriada, sistemas de segurança passiva e potencial para cogeração/hidrogênio.

### 20.2.2 Armazenamento de Longa Duração (LDES)

Sistemas de baterias de lítio (BESS) dominam durações de $1\text{ a }4\text{ h}$. Para desacoplar geração renovável e demanda ao longo de dias, semanas ou estações, empregam-se tecnologias LDES:
- **UHR (Usina Hidrelétrica Reversível):** Eficiência *round-trip* ($\eta_{\text{RT}}$) de $70\%\text{–}82\%$. A energia armazenada no reservatório superior de volume útil $V$ ($\text{m}^3$) e queda $H$ (m) é:
  $$E_{\text{UHR}} = \eta_{\text{desc}}\,\rho\,g\,V\,H \quad [\text{J}]$$
- **CAES (Ar Comprimido):** Armazena ar em cavernas salinas ou reservatórios geológicos ($\eta_{\text{RT}} \approx 45\%\text{–}70\%$, maior em *adiabatic CAES*).
- **Armazenamento térmico industrial:** Blocos cerâmicos, areia ou sal fundido ($300\text{–}1{,}500^\circ\text{C}$) para calor de processo ou geração Rankine.
- **Hidrogênio e amônia verde ($\text{H}_2/\text{NH}_3$):** Armazenamento sazonal de altíssima densidade energética mássica, porém com menor $\eta_{\text{RT}}$ elétrico-elétrico ($\sim 30\%\text{–}40\%$).

---

## 20.3 Diagrama em Blocos — Integração Nuclear/Renovável com LDES

```mermaid
flowchart LR
    BASE["Geração Base Firme<br/>(Nuclear PWR / SMR)"] --> BUS["Rede Elétrica<br/>(Atendimento de Carga)"]
    REN["Excedente Renovável<br/>(Eólica / FV)"] --> LDES["LDES:<br/>UHR | CAES | Térmico | H2"]
    LDES -->|"Descarga Multi-dia"| BUS
    BASE -->|"Calor de Processo"| IND["Indústria / Eletrolisador"]
```

---

## 20.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 20.1 (Aplicação Fundamental) — Energia e Consumo de Combustível em um SMR

Um SMR opera com potência elétrica líquida de $P_e = 300\text{ MW}_e$, eficiência térmica $\eta_{\text{th}} = 33\%$ e fator de capacidade $FC = 92\%$. Calcule a potência térmica do reator ($P_{\text{th}}$) e a energia elétrica produzida anualmente (GWh/ano).

**Resolução:**
1. Potência térmica do núcleo:
   $$P_{\text{th}} = \frac{300}{0{,}33} = \mathbf{909{,}1\text{ MW}_{\text{th}}}$$
2. Energia elétrica anual:
   $$E_{\text{ano}} = 300\text{ MW} \times 8{,}760\text{ h} \times 0{,}92 = 2{,}417{,}760\text{ MWh} \approx \mathbf{2{,}418\text{ GWh/ano}}$$

---

### Exemplo 20.2 (Aplicação Realista / Projeto) — Dimensionamento de Reservatório de UHR

Deseja-se armazenar $E_{\text{útil}} = 4{,}000\text{ MWh}$ ($400\text{ MW}$ por $10\text{ h}$) em uma Usina Hidrelétrica Reversível com queda líquida média $H = 250\text{ m}$ e eficiência no modo turbina (descarga) de $\eta_{\text{desc}} = 88\%$. Calcule o volume útil necessário do reservatório superior (em $\text{hm}^3$ ou milhões de $\text{m}^3$).

**Resolução:**
1. Conversão da energia útil para joules:
   $$E = 4{,}000 \times 3{,}6 \times 10^9 = 1{,}44 \times 10^{13}\text{ J}$$
2. Volume útil necessário:
   $$V = \frac{E}{\eta_{\text{desc}}\,\rho\,g\,H} = \frac{1{,}44 \times 10^{13}}{0{,}88 \times 1{,}000 \times 9{,}81 \times 250} = \frac{1{,}44 \times 10^{13}}{2{,}158{,}200} = \mathbf{6{,}67 \times 10^6\text{ m}^3} \;(6{,}67\text{ hm}^3)$$

**Interpretação:** Uma queda elevada ($250\text{ m}$) reduz drasticamente o volume de água e a área alagada necessários para atingir $4\text{ GWh}$ de armazenamento diário.

---

## 20.5 Boas Práticas, Limitações e Armadilhas

- **Comparar BESS e LDES apenas pelo custo por kWh:** Em aplicações de curta duração (controle de frequência), BESS é imbatível; já para durações acima de $8\text{–}12\text{ h}$, UHR e armazenamento térmico apresentam menor custo marginal de capacidade energética ($\$/\text{kWh}$).
{: .note }
- **Reatores nucleares e flexibilidade:** Embora tradicionalmente operados na base, usinas nucleares modernas e SMRs podem realizar *load-following* ou desviar vapor para dessalinização/produção de $\text{H}_2$ em horários de excesso renovável.

---

## 20.6 Exercícios Propostos

1. **(Conceitual)** Diferencie os circuitos térmicos de um reator PWR e de um reator BWR e indique a principal implicação de segurança/manutenção.
2. **(Numérico)** Para a UHR do Exemplo 20.2, se o rendimento no bombeamento for $\eta_{\text{bomb}} = 85\%$, calcule a energia elétrica consumida para recarregar totalmente o reservatório e a eficiência *round-trip* ($\eta_{\text{RT}}$).
3. **(Conceitual)** Por que a amônia verde ($\text{NH}_3$) é frequentemente considerada para transporte marítimo de energia em vez do hidrogênio gasoso puro?
