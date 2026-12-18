---
layout: default
title: "15. Subestações Digitais e OT"
nav_order: 16
has_children: false
---

# Capítulo 15 — Subestações Digitais, Telecomunicações e Cibersegurança (OT)

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 15.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo aborda a arquitetura **IEC 61850** (níveis de estação, vão e processo) e seus serviços de comunicação (**MMS, GOOSE e *Sampled Values***), protocolos de telecontrole e sincronismo (**IEC 60870-5-104, DNP3, IEEE C37.118 e PTP/GPS**) e princípios de **cibersegurança em redes OT** (disponibilidade e integridade, defesa em profundidade, DMZs, *firewalls* industriais e **IEC 62351**).

---

## 15.2 Fundamentação Teórica e Modelagem Detalhada

### 15.2.1 Arquitetura IEC 61850

A IEC 61850 substitui quilômetros de cabos de cobre por fibra óptica Ethernet e divide a subestação em três níveis:
1. **Nível de Estação:** IHM local, gateway SCADA, servidores de engenharia e registro de oscilografias.
2. **Nível de Vão (*Bay*):** IEDs de proteção, controle e medição.
3. **Nível de Processo:** *Merging Units* (MUs) que digitalizam sinais de TCs/TPs e unidades de interface de disjuntor (SCUs).

Serviços de comunicação principais:
- **MMS (TCP/IP):** Comunicação vertical cliente-servidor (relatórios, leitura de medições, comandos).
- **GOOSE (Camada 2 Ethernet multicast):** Mensagens críticas horizontais (*trip*, intertravamento, bloqueio) com tempo de transferência típico $< 3\text{ ms}$.
- ***Sampled Values* (SV — Camada 2):** Fluxo contínuo de amostras digitalizadas de corrente e tensão ($80\text{ amostras/ciclo}$ para proteção, $256\text{ amostras/ciclo}$ para medição/qualidade).

### 15.2.2 Telecontrole, PMUs e Sincronismo PTP

- **IEC 60870-5-104 e DNP3:** Protocolos WAN padrão entre subestações e centros de operação (CO/COS).
- **IEEE C37.118:** Transmissão de sincrofasores de PMUs (*Phasor Measurement Units*) a 30–60 quadros/segundo.
- **PTP (IEEE 1588 / Power Profile C37.238):** Sincronização temporal via rede Ethernet com precisão sub-microssegundo ($\le 1\ \mu\text{s}$), essencial para proteção diferencial baseada em SV.

### 15.2.3 Cibersegurança OT e IEC 62351

Diferente da TI corporativa (que prioriza Confidencialidade $\to$ Integridade $\to$ Disponibilidade), sistemas OT priorizam **Disponibilidade $\to$ Integridade $\to$ Confidencialidade (AIC)**. A defesa em profundidade combina segmentação em zonas/conduítes (IEC 62443), DMZs industriais, *firewalls* *deep-packet inspection* e autenticação/criptografia da série **IEC 62351** (ex.: HMAC/TLS em MMS e IEC 104).

---

## 15.3 Diagrama em Blocos — Subestação Digital IEC 61850 e DMZ OT

```mermaid
flowchart TB
    SCADA["Centro de Operação (COS)<br/>(IEC 104 / DNP3 / C37.118)"] --> DMZ["DMZ Industrial + Firewall<br/>(Defesa em Profundidade)"]
    DMZ --> STN["Nível de Estação<br/>(IHM / Gateway / Histórico)"]
    STN -->|"Barramento de Estação (MMS / GOOSE)"| BAY["Nível de Vão<br/>(IEDs de Proteção e Controle)"]
    BAY -->|"Barramento de Processo (SV / GOOSE / PTP)"| PROC["Nível de Processo<br/>(Merging Units + SCUs)"]
    PTP["Relógio Mestre PTP/GPS<br/>(±1 µs)"] -.-> BAY
    PTP -.-> PROC
```

---

## 15.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 15.1 (Aplicação Fundamental) — Largura de Banda de *Sampled Values* (IEC 61850-9-2LE)

Uma *Merging Unit* trifásica em um sistema de $60\text{ Hz}$ publica um *stream* SV com taxa de $80\text{ amostras/ciclo}$ (aplicação de proteção). Considerando cada quadro Ethernet com tamanho médio de $130\text{ bytes}$ (incluindo cabeçalhos), calcule a taxa de bits gerada por uma única MU e por um barramento de processo com $16$ MUs.

**Resolução:**
1. Taxa de quadros por segundo por MU:
   $$f_{\text{quadros}} = 80 \times 60 = 4{,}800\text{ quadros/s}$$
2. Taxa de bits por MU:
   $$B_{\text{MU}} = 4{,}800 \times (130 \times 8\text{ bits}) = 4{,}992{,}000\text{ bps} \approx \mathbf{4{,}99\text{ Mbps}}$$
3. Para $16$ MUs compartilhando o barramento de processo:
   $$B_{\text{total}} = 16 \times 4{,}99 = \mathbf{79{,}9\text{ Mbps}}$$

**Interpretação:** O tráfego determinístico multicast de SV ocupa cerca de $80\%$ de um enlace Fast Ethernet (100 Mbps), justificando o uso obrigatório de switches **Gigabit Ethernet (1 Gbps)** com VLANs e filtragem multicast (GMRP/MMRP) e redundância **PRP/HSR** (*zero recovery time*).

---

### Exemplo 15.2 (Aplicação Realista / Projeto) — Erro Angular por Falha de Sincronismo Temporal

Em um sistema de $60\text{ Hz}$, determine o erro angular de fase $\Delta\theta$ introduzido por um desvio de sincronismo de tempo de $\Delta t = 50\ \mu\text{s}$ entre duas *Merging Units* (ou duas PMUs) e compare com o requisito de $\Delta t \le 1\ \mu\text{s}$ do protocolo PTP.

**Resolução:**
1. Período de 1 ciclo em $60\text{ Hz}$: $T = 1/60 = 16{,}667\ \mu\text{s}$ ($360^\circ$).
2. Erro angular para $\Delta t = 50\ \mu\text{s}$:
   $$\Delta\theta_{50} = 360^\circ \times 60 \times 50 \times 10^{-6} = \mathbf{1{,}08^\circ}$$
3. Erro angular para $\Delta t = 1\ \mu\text{s}$ (PTP):
   $$\Delta\theta_{1} = 360^\circ \times 60 \times 1 \times 10^{-6} = \mathbf{0{,}0216^\circ}$$

**Interpretação:** Um erro de $1{,}08^\circ$ já viola o limite de Total Vector Error ($\text{TVE} \le 1\%$, equivalente a $\sim 0{,}57^\circ$ de erro puro de fase) para PMUs na IEEE C37.118, mostrando por que sincronismo PTP preciso é indispensável.

---

## 15.5 Boas Práticas, Limitações e Armadilhas

- **Criptografia vs. latência em GOOSE:** Mensagens GOOSE de *trip* têm orçamento de tempo $< 3\text{ ms}$. Aplicar criptografia pesada sem hardware dedicado pode violar requisitos de proteção.
{: .warning }
- **Isolamento de redes OT:** Nunca conecte diretamente a rede de estação de uma subestação à rede corporativa ou à internet sem DMZ e autenticação multifator.

---

## 15.6 Exercícios Propostos

1. **(Conceitual)** Compare as arquiteturas de redundância Ethernet **PRP** e **HSR** em termos de tempo de recuperação e topologia física.
2. **(Numérico)** Repita o Exemplo 15.1 para *streams* SV de medição ($256\text{ amostras/ciclo}$ em $60\text{ Hz}$).
3. **(Conceitual)** Por que a ordem de prioridade em cibersegurança OT é *Disponibilidade–Integridade–Confidencialidade* e não o inverso?
