---
layout: default
title: "Cheatsheet de Equações"
nav_order: 26
has_children: false
---

# Cheatsheet — Equações e Procedimentos Essenciais

## Análise de Redes (Cap. 1)
- **Bases em pu:** $I_{\text{base}} = \frac{S_{\text{base}}}{\sqrt{3}\,V_{\text{base}}}$, $\quad Z_{\text{base}} = \frac{V_{\text{base}}^2}{S_{\text{base}}}$.
- **Mudança de base:** $Z_{\text{pu,nova}} = Z_{\text{pu,velha}}\left(\frac{V_{\text{velha}}}{V_{\text{nova}}}\right)^2\left(\frac{S_{\text{nova}}}{S_{\text{velha}}}\right)$.
- **Falta fase-terra sólida:** $I_0 = I_1 = I_2 = \frac{V_f}{Z_1 + Z_2 + Z_0}$, $\quad I_{fa} = 3I_0$.

## Economia e Despacho (Cap. 2 & 9)
- **VPL:** $\text{VPL} = -I_0 + \sum_{t=1}^{T}\frac{FC_t}{(1+r)^t}$.
- **CMO (sem perdas):** $\lambda = \frac{dC_i}{dP_i}$.
- **ACE (CAG):** $\text{ACE} = (P_{\text{med}} - P_{\text{prog}}) + B(f_{\text{med}} - f_{\text{nom}})$.

## Estabilidade e Inércia (Cap. 3, 4 & 18)
- **Equação de oscilação:** $\frac{2H}{\omega_s}\frac{d^2\delta}{dt^2} = P_m - P_e - D\frac{d\delta}{dt}$.
- **Autovalor:** $\lambda = \sigma \pm j\omega_d$, $\quad f = \frac{\omega_d}{2\pi}$, $\quad \zeta = \frac{-\sigma}{\sqrt{\sigma^2+\omega_d^2}}$.
- **Estatismo (*droop*):** $\Delta P_m = -\frac{1}{R}\Delta f$.
- **RoCoF inicial:** $\left.\frac{df}{dt}\right|_{0^+} = \frac{f_n}{2 H_{\text{sys}} S_{\text{sys}}}\left(P_m-P_e\right)\ [\text{Hz/s}]$, com $\left(P_m-P_e\right)$ em MW e $S_{\text{sys}}$ em MVA.
- **Nariz da curva P–V:** $P_{\max} = \frac{E^2}{2X}(\sqrt{1+\tan^2\phi}-\tan\phi)$.

## Geração e Conversão (Cap. 5, 6, 7 & 8)
- **SPWM trifásico:** $V_{LL,1} \approx 0{,}612\,m_a\,V_{dc}$.
- **Hidráulica:** $P \approx 9{,}81\,\eta\,Q\,H_L\ [\text{kW}]$.
- **Ciclo combinado:** $\eta_{\text{CC}} = \eta_B + \varepsilon_{\text{HRSG}}(1-\eta_B)\eta_R$, $\quad HR = \frac{3{,}600}{\eta}\ [\text{kJ/kWh}]$.
- **Eólica:** $P = \frac{1}{2}\rho A v^3 C_p$, $\quad C_{p,\text{Betz}} = \frac{16}{27} \approx 59{,}3\%$.

## Proteção, QEE, Aterramento e Ativos (Cap. 10–14)
- **EEMUA 191 / ISA 18.2:** Ideal $\le 1$ alarme/10 min; *flood* $> 10$ alarmes/10 min.
- **Relé 51 IEC:** $t = \text{TMS}\cdot\frac{k}{(I/I_p)^\alpha - 1}$ (NI: $k=0{,}14, \alpha=0{,}02$).
- **DHT:** $\text{DHT}_V = \frac{\sqrt{\sum_{h=2}^{\infty} V_h^2}}{V_1}\times 100\%$.
- **Wenner:** $\rho = 2\pi a R\ [\Omega\cdot\text{m}]$.
- **Disponibilidade:** $A = \frac{\text{MTBF}}{\text{MTBF}+\text{MTTR}}$.

## Linhas, Perdas e Eletrificação (Cap. 16, 19, 22 & 23)
- **Buller-Woodrow:** $FP_{\text{perda}} = k\,FC + (1-k)\,FC^2$.
- **Catenária / Parábola:** $f_{\text{cat}} = a[\cosh(L/2a)-1]$ ($a=H/w$); $f_{\text{par}} \approx \frac{wL^2}{8H}$.
- **PUE (*data center*):** $\text{PUE} = P_{\text{total}} / P_{\text{TI}}$.
- **BESS (capacidade nominal):** $E_{\text{nom}} = \frac{P \cdot t}{\eta_d \cdot \text{DoD}}$.
