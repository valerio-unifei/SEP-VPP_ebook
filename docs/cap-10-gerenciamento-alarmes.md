---
layout: default
title: "10. Gerenciamento de Alarmes"
nav_order: 11
has_children: false
---

# Capítulo 10 — Gerenciamento de Alarmes em Sistemas Elétricos Clássicos, Redes Inteligentes, Microgrids e Usinas Virtuais (VPP)

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 10.1 Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo trata da distinção rigorosa entre **estado, evento e alarme**, do fenômeno de **avalanche de alarmes (*alarm flood*)**, das métricas e diretrizes das normas **ISA 18.2** e **EEMUA 191**, e das estratégias de gerenciamento de alarmes em **SCADA/EMS clássicos**, ***smart grids* (AMI, PMUs, ADMS)**, ***microgrids* (conectada/ilhada)** e **Usinas Virtuais (VPP)**.

---

## 10.2 Fundamentação Teórica e Modelagem Detalhada

### 10.2.1 Estado, Evento e Alarme

- **Estado:** Condição contínua ou discreta de um ativo (ex.: disjuntor fechado, tensão $= 13{,}8\text{ kV}$).
- **Evento:** Mudança registrada com estampa de tempo (SOE) que **não exige necessariamente** ação imediata do operador (ex.: partida normal de bomba auxiliar).
- **Alarme:** Notificação audível/visual de um desvio anormal que **exige ação oportuna do operador** para evitar degradação, risco de segurança ou perda de continuidade.

### 10.2.2 Normas ISA 18.2 e EEMUA 191 — Desempenho de Alarmes

Ambas as normas recomendam taxas sustentáveis por posição de operador em regime normal:
- **Taxa média ideal:** $\le 1\text{ alarme por } 10\text{ minutos}$ ($\le 6\text{ alarmes/h}$).
- **Taxa máxima gerenciável:** $\le 2\text{ alarmes por } 10\text{ minutos}$ ($\le 12\text{ alarmes/h}$).
- ***Alarm Flood* (avalanche de alarmes):** Mais de **10 alarmes em 10 minutos** por operador, situação em que a carga cognitiva compromete o diagnóstico correto da causa raiz.

A taxa média normalizada é:

$$\bar{r}_{10} = \frac{N_{\text{alarmes}}}{T_{\text{horas}} \times 6}$$

### 10.2.3 Estratégias em Smart Grids, Microgrids e VPPs

- **SCADA/EMS clássicos:** Supressão de alarmes consequentes por lógica de topologia (*state-based suppression*), banda morta (*deadband*) e temporização (*on/off-delay*).
- **Smart Grids (AMI, PMUs, ADMS):** Agregação de milhares de *last gasp* de medidores inteligentes em um único alarme de saída de transformador/alimentador.
- **Microgrids:** Perfis de alarme dinâmicos (**racionalização por modo operativo**), mudando limiares e prioridades automaticamente entre modo conectado à rede e modo ilhado.
- **Usinas Virtuais (VPP):** Arquitetura hierárquica que filtra alarmes locais de centenas de DERs (FV, BESS, cargas flexíveis) e apresenta ao operador apenas impactos agregados na capacidade despachável ou no cumprimento de contratos.

---

## 10.3 Diagrama em Blocos — Pipeline de Gerenciamento de Alarmes (SCADA → VPP)

```mermaid
flowchart LR
    DEV["Ativos: IEDs, AMI,<br/>PMUs, BESS, DERs"] --> FILT["Condicionamento<br/>(Deadband + Atraso)"]
    FILT --> SUP["Supressão Contextual<br/>(Topologia / Modo Ilhado)"]
    SUP --> CORR["Correlação de Eventos<br/>(Causa Raiz vs. Consequente)"]
    CORR --> PRIO["Matriz de Prioridade<br/>(ISA 18.2 / EEMUA 191)"]
    PRIO --> IHM["IHM do Operador<br/>(EMS / ADMS / VPP)"]
```

---

## 10.4 Exemplos Práticos e Numéricos Resolvidos

### Exemplo 10.1 (Aplicação Fundamental) — Auditoria de Taxa de Alarmes (EEMUA 191)

Um centro de operação de distribuição registrou $1{,}872$ alarmes por operador durante uma semana ($168\text{ h}$), com $4$ períodos distintos de *alarm flood* totalizando $3{,}5\text{ h}$. Calcule a taxa média por 10 minutos e o percentual de tempo em *flood*, avaliando a conformidade com a EEMUA 191.

**Resolução:**
1. Número de janelas de 10 minutos na semana:
   $$N_{10} = 168 \times 6 = 1{,}008\text{ janelas}$$
2. Taxa média por 10 minutos:
   $$\bar{r}_{10} = \frac{1{,}872}{1{,}008} = \mathbf{1{,}86\text{ alarmes / 10 min}}$$
3. Percentual de tempo em *alarm flood*:
   $$\%\text{flood} = \frac{3{,}5}{168} \times 100\% = \mathbf{2{,}08\%}$$

**Interpretação:** A taxa média ($1{,}86$) está próxima do limite superior gerenciável ($2{,}0$) e o tempo em *flood* ($2{,}08\%$) ultrapassa o benchmark de $< 1\%$ recomendado pela EEMUA 191, justificando revisão da filosofia de alarmes e eliminação de *chattering* (alarmes intermitentes).

---

### Exemplo 10.2 (Aplicação Realista / Projeto) — Redução de *Flood* em uma VPP com 400 DERs

Durante um afundamento de tensão regional, $400$ inversores residenciais de uma VPP geram simultaneamente $3$ alarmes cada (subtensão, desconexão anti-ilhamento e indisponibilidade de potência ativa) em menos de 1 minuto. Compare a taxa instantânea antes e depois da agregação topológica.

**Resolução:**
1. **Sem agregação:**
   $$N_{\text{bruto}} = 400 \times 3 = \mathbf{1{,}200\text{ alarmes / 10 min}}$$
   (Equivalente a $120\times$ o limiar de *alarm flood* — completamente inoperável por humanos.)
2. **Com agregação contextual na VPP:** O motor de correlação identifica o evento comum na subestação/alimentador e consolida em:
   - $1$ alarme crítico: *Perda regional de tensão no Alimentador AL-04*.
   - $1$ alarme informativo agregado: *Desconexão de 400 DERs (-2,4 MW despacháveis)*.
   - Total exibido: $\mathbf{2\text{ alarmes / 10 min}}$.
3. Redução de ruído informacional:
   $$\frac{1{,}200 - 2}{1{,}200} = \mathbf{99{,}83\%}$$

---

## 10.5 Boas Práticas, Limitações e Armadilhas

- **Alarmes *chattering* (oscilantes):** Um único ponto mal filtrado com *deadband* zero pode responder por 30%–50% de todos os alarmes de um centro de controle.
{: .warning }
- **Todo alarme exige ação:** Se nenhum operador precisa reagir à mensagem, ela é um **evento** (log/histórico), não um alarme.
{: .important }

---

## 10.6 Exercícios Propostos

1. **(Conceitual)** Explique a diferença entre supressão por projeto (*designed suppression*) e inibição manual pelo operador (*shelving*) na ISA 18.2.
2. **(Numérico)** Um centro de controle gera $540$ alarmes em um turno de $8\text{ h}$. Calcule $\bar{r}_{10}$ e classifique o desempenho segundo a EEMUA 191.
3. **(Projeto)** Defina uma matriz de 4 níveis de prioridade (Crítico, Alto, Médio, Baixo) para uma microgrid hospitalar com geração FV, BESS e gerador diesel.
