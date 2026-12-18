---
layout: default
title: "6. Geração Hidráulica"
nav_order: 7
has_children: false
---

# Capítulo 6 — Geração Hidráulica

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 6.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo apresenta os fundamentos de **planejamento da geração hidroenergética**, tipos de arranjos (**fio d'água** e **com reservatório de regularização**), obras civis principais (barragem, vertedouro, tomada d'água, conduto forçado e casa de força), seleção de turbinas hidráulicas (**Francis, Kaplan e Pelton**), hidrologia aplicada e estudos hidroenergéticos e de **motorização**.

---

## 6.2 Fundamentação Teórica e Modelagem Detalhada

### 6.2.1 Potência Hidráulica e Produtibilidade

A potência elétrica gerada por uma unidade hidrelétrica é dada por:

$$P = \eta_t\,\eta_g\,\rho\,g\,Q\,H_L \quad [\text{W}]$$

onde $\rho \approx 1{,}000\text{ kg/m}^3$ é a massa específica da água, $g = 9{,}81\text{ m/s}^2$, $Q$ é a vazão turbinada ($\text{m}^3/\text{s}$), $H_L = H_B - h_p$ é a queda líquida (queda bruta menos perdas hidráulicas, em m), $\eta_t$ é o rendimento da turbina e $\eta_g$ o rendimento do gerador. Em kW, com $\eta = \eta_t \eta_g$:

$$P \approx 9{,}81\,\eta\,Q\,H_L \quad [\text{kW}]$$

### 6.2.2 Tipos de Arranjos e Obras Civis

- **Usinas com reservatório de regularização:** Armazenam água em períodos úmidos para gerar em períodos secos, conferindo flexibilidade e capacidade de despacho ao sistema.
- **Usinas a fio d'água:** Baixo volume de armazenamento; aproveitam a vazão natural do rio com menor área alagada e menor impacto socioambiental, porém maior variabilidade sazonal.

### 6.2.3 Seleção de Turbinas e Rotação Específica

A escolha da turbina depende da queda líquida $H_L$ e da vazão $Q$, sintetizados pela **rotação específica** ($n_s$):

$$n_s = \frac{n\,\sqrt{P_{\text{kW}}}}{H_L^{5/4}}$$

- **Pelton (ação):** Altas quedas ($H_L > 250\text{–}300\text{ m}$) e pequenas vazões.
- **Francis (reação):** Quedas médias ($30\text{ a }400\text{ m}$), ampla faixa de aplicação.
- **Kaplan / Bulbo (reação):** Baixas quedas ($H_L < 50\text{ m}$) e grandes vazões, com pás ajustáveis.

### 6.2.4 Hidrologia e Motorização

A **curva de permanência de vazões** indica a fração do tempo em que uma vazão igual ou superior a $Q$ ocorre. A definição do número e potência das unidades geradoras (**motorização**) equilibra a energia adicional capturada em vazões altas contra o custo marginal de instalação de turbinas extras.

---

## 6.3 Diagrama em Blocos — Conversão Hidroenergética

```mermaid
flowchart LR
    A["Hidrologia / Bacia<br/>(Vazão Q, Queda Bruta HB)"] --> B["Reservatório e<br/>Tomada d'Água"]
    B --> C["Conduto Forçado<br/>(Perdas hp → Queda Líquida HL)"]
    C --> D["Turbina Hidráulica<br/>(Pelton / Francis / Kaplan)"]
    D -->|"Torque, ω"| E["Gerador Síncrono<br/>(AVR + Regulador Velocidade)"]
    E --> F["Transformador Elevador<br/>→ Rede de Transmissão"]
```

---

## 6.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 6.1 (Aplicação Fundamental) — Cálculo de Potência e Seleção de Turbina

Uma pequena central hidrelétrica (PCH) possui queda bruta $H_B = 85\text{ m}$, perdas no conduto forçado de $5\text{ m}$, vazão nominal $Q = 12\text{ m}^3/\text{s}$, rendimento da turbina $\eta_t = 91\%$ e do gerador $\eta_g = 97\%$. Calcule a potência elétrica gerada e indique o tipo de turbina mais adequado.

**Resolução:**
1. Queda líquida: $H_L = 85 - 5 = 80\text{ m}$.
2. Rendimento global: $\eta = 0{,}91 \times 0{,}97 = 0{,}8827$.
3. Potência elétrica:
   $$P = 9{,}81 \times 0{,}8827 \times 12 \times 80 = \mathbf{8{,}313\text{ kW}} \approx \mathbf{8{,}31\text{ MW}}$$
4. Seleção: Para $H_L = 80\text{ m}$ (queda média) e $Q = 12\text{ m}^3/\text{s}$, a turbina **Francis** é a escolha técnica clássica.

---

### Exemplo 6.2 (Aplicação Realista / Projeto) — Perda de Carga em Conduto Forçado e Energia Anual

Para uma usina com duas unidades Francis operando com queda líquida média $H_L = 120\text{ m}$, vazão média turbinada $Q_{\text{méd}} = 45\text{ m}^3/\text{s}$ e rendimento global médio $\eta = 88\%$, estime a geração média anual (MWh/ano) considerando indisponibilidade total (programada + forçada) de $4\%$.

**Resolução:**
1. Potência média disponível:
   $$P_{\text{méd}} = 9{,}81 \times 0{,}88 \times 45 \times 120 = 46{,}617\text{ kW} = 46{,}62\text{ MW}$$
2. Horas efetivas de operação em um ano de $8{,}760\text{ h}$:
   $$t_{\text{ef}} = 8{,}760 \times (1 - 0{,}04) = 8{,}409{,}6\text{ h/ano}$$
3. Energia anual estimada:
   $$E_{\text{ano}} = 46{,}62 \times 8{,}409{,}6 = \mathbf{392{,}056\text{ MWh/ano}} \approx \mathbf{392{,}1\text{ GWh/ano}}$$

**Interpretação:** Cada $1\%$ ganho no rendimento hidráulico ou redução de perda no conduto forçado representa cerca de $4{,}45\text{ GWh/ano}$ extras — receita recorrente relevante ao longo de décadas de operação.

---

## 6.5 Boas Práticas, Limitações e Armadilhas

- **Golpe de aríete:** Fechamentos bruscos do distribuidor ou válvulas geram sobrepressões severas no conduto forçado; chaminés de equilíbrio e válvulas de alívio devem ser corretamente dimensionadas.
{: .warning }
- **Cavitação:** Pressões abaixo da pressão de vapor da água causam erosão acelerada dos rotores em turbinas de reação (Francis e Kaplan), exigindo correta altura de sucção.

---

## 6.6 Exercícios Propostos

1. **(Conceitual)** Compare as vantagens e limitações de usinas a fio d'água versus usinas com reservatório em um sistema com alta penetração eólica e solar.
2. **(Numérico)** Calcule a energia armazenada (em GWh) em um reservatório com volume útil de $500 \times 10^6\text{ m}^3$, queda líquida média de $60\text{ m}$ e rendimento global de $87\%$.
3. **(Numérico)** Determine a rotação específica $n_s$ para uma turbina de $25\text{ MW}$, queda de $150\text{ m}$ e rotação síncrona de $360\text{ rpm}$, confirmando o tipo de turbina.
