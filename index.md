---
layout: default
title: "Início"
nav_order: 1
---

# Sistemas Elétricos de Potência
{: .fs-9 }

**Do Clássico à Usina Virtual (VPP)**
{: .fs-6 .fw-300 }

*Carlos Henrique Valério de Moraes & Zulmar Soares Machado Jr — Universidade Federal de Itajubá (UNIFEI)*

![Capa do Livro Sistemas Elétricos de Potência: Dos Fundamentos Clássicos às Usinas Virtuais (VPP)]({{ '/assets/images/capa_ebook_SEP2VPP.jpg' | relative_url }}){: .book-cover }

---

## Apresentação

Esta obra oferece uma jornada técnica completa, rigorosa e progressiva pelos **Sistemas Elétricos de Potência (SEP)**, conectando os fundamentos clássicos — modelagem em regime permanente, estabilidade eletromecânica, geração hidráulica e termelétrica, proteção e operação — às tecnologias e arquiteturas da transição energética moderna, como eletrônica de potência aplicada, fontes renováveis, armazenamento de energia em baterias (BESS), *grid-forming*, subestações digitais IEC 61850, eletrificação da demanda, resiliência climática e **Usinas Virtuais (Virtual Power Plants — VPP)**.

Cada capítulo segue uma arquitetura pedagógica uniforme:
1. **Escopo conceitual e objetivos de aprendizagem** claros.
2. **Fundamentação teórica e modelagem matemática detalhada** com deduções, hipóteses e unidades no Sistema Internacional (SI).
3. **Diagrama em blocos (Mermaid)** ilustrando a aplicação prática da teoria.
4. **Dois exemplos práticos e numéricos resolvidos** (um fundamental e um realista de projeto/verificação).
5. **Boas práticas, limitações e armadilhas** destacadas com *callouts*.
6. **Exercícios propostos** ao final para fixação e aprofundamento.

---

## Mapa de Rastreabilidade — Conceitos $\rightarrow$ Capítulos

| Cap. | Título | Principais Conceitos e Assuntos | Recursos Visuais / Destaque |
|---:|---|---|---|
| 1 | [Análise de Sistemas de Potência]({{ '/docs/cap-01-analise-sistemas-potencia/' | relative_url }}) | pu, $Y_{bus}$, $Z_{bus}$, esparsidade, Newton-Raphson, FDLF, componentes simétricas, contingências | Mermaid + 2 ex. + exerc. |
| 2 | [Economia do Setor Eletroenergético]({{ '/docs/cap-02-economia-setor-eletroenergetico/' | relative_url }}) | VPL, CMO, coordenação hidrotérmica, monopólio natural, TUST/TUSD, ACR/ACL, leilões, gás | Mermaid + 2 ex. + exerc. |
| 3 | [Estabilidade e Dinâmica de Sistemas Elétricos I]({{ '/docs/cap-03-estabilidade-dinamica-i/' | relative_url }}) | Transformação de Park, equação de oscilação, áreas iguais, AVR, PSS | SVG + Mermaid + 2 ex. |
| 4 | [Estabilidade e Dinâmica de Sistemas Elétricos II]({{ '/docs/cap-04-estabilidade-dinamica-ii/' | relative_url }}) | Multimáquina, DAE, autovalores, regulação de frequência, IBR, curvas P–V e Q–V | SVG + Mermaid + 2 ex. |
| 5 | [Eletrônica de Potência Aplicada a SEP]({{ '/docs/cap-05-eletronica-potencia-sep/' | relative_url }}) | Semicondutores, PWM, multiníveis, FACTS (SVC, STATCOM, TCSC, UPFC), HVDC (LCC/VSC) | Mermaid + 2 ex. + exerc. |
| 6 | [Geração Hidráulica]({{ '/docs/cap-06-geracao-hidraulica/' | relative_url }}) | Arranjos, obras civis, Francis/Kaplan/Pelton, hidrologia, motorização | Mermaid + 2 ex. + exerc. |
| 7 | [Geração Termelétrica]({{ '/docs/cap-07-geracao-termica/' | relative_url }}) | Rankine, Brayton, ciclo combinado, HRSG, cogeração, exergoeconomia | Mermaid + 2 ex. + exerc. |
| 8 | [Geração: Energias Renováveis]({{ '/docs/cap-08-energias-renovaveis/' | relative_url }}) | Biomassa, eólica (Betz), CSP, FV (I–V/P–V e MPPT), geotermia, oceânica, H₂ | SVG + Mermaid + 2 ex. |
| 9 | [Operação e Planejamento de Sistemas de Geração]({{ '/docs/cap-09-operacao-planejamento/' | relative_url }}) | SCADA, estimação de estado, despacho econômico, CAG, FPO, expansão | Mermaid + 2 ex. + exerc. |
| 10 | [Gerenciamento de Alarmes em SEP, Smart Grids, Microgrids e VPP]({{ '/docs/cap-10-gerenciamento-alarmes/' | relative_url }}) | Estado/evento/alarme, *alarm flood*, ISA 18.2, EEMUA 191, SCADA/EMS, ADMS, VPP | Mermaid + 2 ex. + exerc. |
| 11 | [Coordenação de Proteções: do Clássico à VPP]({{ '/docs/cap-11-coordenacao-protecoes/' | relative_url }}) | CTI, ANSI (87G/87T/21/50/51/67/78/81), GD, cegueira, anti-ilhamento, *mass tripping* | SVG + Mermaid + 2 ex. |
| 12 | [Qualidade da Energia (QEE) e Transitórios]({{ '/docs/cap-12-qee-transitorios/' | relative_url }}) | $\text{DHT}_V$, VTCDs, *flicker* ($P_{st}, P_{lt}$), desequilíbrio, NBI/NSI, ZnO | SVG + Mermaid + 2 ex. |
| 13 | [Aterramento, SPDA e Segurança Elétrica]({{ '/docs/cap-13-aterramento-spda-seguranca/' | relative_url }}) | Resistividade, GPR, toque/passo, SPDA, *arc flash* (IEEE 1584), NR-10, LOTO | Mermaid + 2 ex. + exerc. |
| 14 | [Gestão de Ativos, Manutenção e Confiabilidade]({{ '/docs/cap-14-gestao-ativos-manutencao/' | relative_url }}) | CBM, RCM, DGA, termografia, MTBF, MTTR, disponibilidade, DEC/FEC | Mermaid + 2 ex. + exerc. |
| 15 | [Subestações Digitais, Telecom e Cibersegurança (OT)]({{ '/docs/cap-15-subestacoes-digitais-ot/' | relative_url }}) | IEC 61850 (MMS/GOOSE/SV), DNP3, IEC 104, C37.118, PTP, IEC 62351 | Mermaid + 2 ex. + exerc. |
| 16 | [Perdas Técnicas, Não Técnicas e Combate a Furtos]({{ '/docs/cap-16-perdas-tecnicas-nao-tecnicas/' | relative_url }}) | Balanço energético, Joule, Buller-Woodrow, AMI, analítica | Mermaid + 2 ex. + exerc. |
| 17 | [Comissionamento, Ensaios e Diagnóstico Pós-Falta]({{ '/docs/cap-17-comissionamento-pos-falta/' | relative_url }}) | FAT, SAT, injeção secundária, TC/TP/disjuntores, COMTRADE, SOE, RAP | Mermaid + 2 ex. + exerc. |
| 18 | [Grid-Forming, Black Start e Baixa Inércia]({{ '/docs/cap-18-grid-forming-black-start/' | relative_url }}) | RoCoF, GFL vs. GFM, VSM, inércia sintética, BESS, SSCI | SVG + Mermaid + 2 ex. |
| 19 | [Estabilidade e Projeto de Linhas de Transmissão]({{ '/docs/cap-19-linhas-transmissao/' | relative_url }}) | $R, L, C$, efeito pelicular, flecha/catenária, corona, EMF, SLR vs. DLR | SVG + Mermaid + 2 ex. |
| 20 | [Geração Nuclear e Armazenamento de Longa Duração (LDES)]({{ '/docs/cap-20-nuclear-ldes/' | relative_url }}) | Fissão, PWR/BWR, SMRs, UHR, CAES, térmico, H₂/NH₃ verde | Mermaid + 2 ex. + exerc. |
| 21 | [Regulação Detalhada, Procedimentos de Rede e Tarifação]({{ '/docs/cap-21-regulacao-tarifacao/' | relative_url }}) | ONS, PRODIST, tarifa branca/verde/azul, bandeiras, CUST/CUSD, PV, *curtailment* | Mermaid + 2 ex. + exerc. |
| 22 | [Eletrificação da Demanda: EV/V2G, Data Centers e H₂]({{ '/docs/cap-22-eletrificacao-demanda/' | relative_url }}) | V1G/V2G, *data centers* de IA, eletrolisadores flexíveis | Mermaid + 2 ex. + exerc. |
| 23 | [Resiliência Climática e Eventos Extremos]({{ '/docs/cap-23-resiliencia-climatica/' | relative_url }}) | $N-1$ vs. HILP, curva trapezoide, *hardening*, *microgrids*/BESS, FLISR | SVG + Mermaid + 2 ex. |

---

## Convenções de Notação e Unidades

* **Sistema de unidades:** Sistema Internacional (SI) — $\text{V}, \text{A}, \text{W}, \text{var}, \text{VA}, \Omega, \text{H}, \text{F}, \text{Hz}, \text{rad/s}, \text{m}, \text{kg}, \text{s}$. Para análises de rede, utiliza-se extensivamente o sistema **por unidade (pu)**, com base trifásica $S_{\text{base}}$ (geralmente $100\text{ MVA}$) e tensão de linha $V_{\text{base}}$.
* **Fasores e variáveis complexas:** Letras maiúsculas representam grandezas em regime permanente senoidal (valores eficazes ou fasores, ex.: $\dot{V}, \dot{I}, \dot{S} = P + jQ$); letras minúsculas representam grandezas instantâneas no tempo (ex.: $v(t), i(t), \delta(t)$).
* **Operador imaginário:** Utiliza-se $j = \sqrt{-1}$ conforme convenção da Engenharia Elétrica.
* **Separador decimal:** Em texto corrido e tabelas em português, adota-se a vírgula (ex.: $0{,}95\text{ pu}$).
{: .note }

---

## Material Complementar

* [Glossário Técnico e Símbolos]({{ '/docs/glossario/' | relative_url }})
* [Cheatsheet — Equações e Procedimentos Essenciais]({{ '/docs/cheatsheet/' | relative_url }})
* [Referências Bibliográficas e Normas]({{ '/docs/referencias/' | relative_url }})
* [Sobre os Autores]({{ '/docs/autores/' | relative_url }})
