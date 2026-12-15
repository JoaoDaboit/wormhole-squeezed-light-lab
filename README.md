
.. image:: https://zenodo.org/badge/github/1498307368.svg
  :target: https://doi.org/10.5281/zenodo.25253754



# Simulação Numérica Acoplada de Estados Comprimidos da Luz e Métricas de Buracos de Minhoca Atravessáveis (Exp. 008–014)
## Coupled Numerical Simulation of Squeezed States of Light and Traversable Wormhole Metrics (Exp. 008–014)

**Autor / Author:** João (Pesquisador Independente / Independent Student Researcher — Gaspar/Blumenau, SC, Brasil)  
**Ano / Year:** 2026  
**Licença / License:** MIT License (Código / Code) & CC-BY 4.0 (Documentação / Documentation)  
**Status Epistemológico / Epistemological Status:** Pesquisa Computacional Exploratória (Física Semiclássica & Fronteira Especulativa)

---

## 🇧🇷 RESUMO (PORTUGUÊS)

Este repositório documenta uma suíte computacional interativa desenvolvida em sete gerações progressivas (**Experimentos 008 a 014**) para investigar quantitativamente a viabilidade energética e geométrica de sustentar buracos de minhoca atravessáveis de **Morris–Thorne** utilizando estados comprimidos da luz (*squeezed vacuum states*) como fonte de densidade de energia negativa. Partindo de um déficit inicial de **64 ordens de grandeza** ($10^{64}\times$) entre a tensão radial exigida pelas equações de campo de Einstein e a densidade negativa óptica local, o estudo implementa otimizações sucessivas: focalização Gaussiana e junção exterior suave de Israel–Darmois (`Exp. 010`), compressão espacial por luz lenta via Transparência Eletromagneticamente Induzida (`Exp. 011`), transporte em guias fotônicos ocos no vácuo (`Exp. 012`), gravidade modificada de **Einstein–Gauss–Bonnet em 5D** (`Exp. 013`) e extensões de fronteira teórica envolvendo retroalimentação não-linear ($\beta_{\text{NL}}$), limites de densidade de Planck e projeção de Weyl em branas (`Exp. 014`). Os resultados reduzem a barreira teórica acumulada em **33 ordens de grandeza** (atingindo $51,6\%$ da escala logarítmica inicial), revelam uma **bifurcação de ponto fixo estável** na retroalimentação curvatura–campo (ganho crítico $= 8,01917$), e demonstram com precisão numérica de ponto flutuante ($10^{-9}$ a $10^{-17}$) por que as desigualdades quânticas de Ford–Roman e a energia de repouso ($m c^2$) dos meios materiais impedem a abertura macroscópica dentro das leis conhecidas da física.

---

## 🇺🇸 ABSTRACT (ENGLISH)

This repository documents an interactive computational suite developed across seven progressive generations (**Experiments 008 to 014**) to quantitatively investigate the energetic and geometric feasibility of sustaining traversable **Morris–Thorne** wormholes using squeezed states of light (*squeezed vacuum states*) as a source of negative energy density. Starting from an initial deficit of **64 orders of magnitude** ($10^{64}\times$) between the radial tension required by Einstein's field equations and local optical negative energy density, the study implements successive optimizations: Gaussian beam focusing and smooth Israel–Darmois exterior junction (`Exp. 010`), spatial pulse compression via Electromagnetically Induced Transparency slow light (`Exp. 011`), hollow-core photonic crystal waveguide transport in vacuum (`Exp. 012`), **5D Einstein–Gauss–Bonnet** modified gravity (`Exp. 013`), and speculative theoretical frontier extensions incorporating nonlinear action feedback ($\beta_{\text{NL}}$), Planck-scale density bounds, and 5D Weyl brane projections (`Exp. 014`). The simulations reduce the cumulative theoretical barrier by **33 orders of magnitude** (reaching $51.6\%$ of the initial logarithmic scale), identify a **stable fixed-point bifurcation** in curvature–field feedback (critical gain $= 8.01917$), and demonstrate with floating-point numerical precision ($10^{-9}$ to $10^{-17}$) why Ford–Roman quantum inequalities and the rest-mass energy ($m c^2$) of confining media prevent macroscopic traversability under known physical laws.

---

## 1. Introdução e Motivação / Introduction & Motivation

As soluções de buracos de minhoca atravessáveis formuladas por Morris e Thorne (1988) exigem a violação da Condição de Energia Nula ($\text{NEC}: \rho c^2 + p_r < 0$) na garganta ($r = b_0$). Embora estados quânticos comprimidos do campo eletromagnético produzam regiões locais de densidade de energia sub-vácuo ($\langle T_{00} \rangle < 0$) comprovadas em laboratório, sua aplicação gravitacional enfrenta severas restrições impostas pela fraqueza do acoplamento gravitacional ($\kappa = 8\pi G / c^4 \approx 2,076 \times 10^{-43}\text{ s}^2/\text{kg}\cdot\text{m}$) e pelas desigualdades quânticas de Ford–Roman.

Este projeto construiu uma bancada numérica unificada para responder a duas perguntas centrais:
1. **Até onde** a otimização conjunta da geometria da garganta e da engenharia óptica quântica consegue reduzir o déficit energético sem violar leis de conservação?
2. **Quais gargalos físicos** emergem quando se tenta armazenar ou amplificar energia negativa em meios materiais ou estruturas fotônicas?

---

## 2. Arquitetura Experimental / Experimental Architecture (`Exp. 008` – `014`)

### 2.1. Evolução dos Modelos e Resultados Principais

| Experimento / Experiment | Mecanismo Principal / Core Mechanism | Pico Óptico Negativo / Local Optical Peak | Déficit Local (Exigido ÷ Estimativa) | Principais Achados / Key Findings |
| :--- | :--- | :--- | :--- | :--- |
| **Exp. 008-C / 009** | Luz comprimida livre ($r = 2,0$) + Métrica de Ellis ($\Phi = 0$) | $\sim -10^{-7}\text{ J/m}^3$ | $\sim 10^{64}\times$ | Escala base; demonstra o conflito entre $\rho \propto 1/b_0^2$ e energia total $E \propto b_0$. |
| **Exp. 010** | Métrica generalizada ($b_0 = 130\,\mu\text{m}$, $q = 0$, $\Phi_0 = -3,2$, $n = 5$) + Junção exterior Schwarzschild ($M = 8,75 \times 10^{22}\text{ kg}$) + Foco Gaussiano ($w_0 = 1,3\,\mu\text{m}$) | $-0,061\text{ J/m}^3$ | $2,34 \times 10^{51}\times$ | Redução de **$1,14 \times 10^6\times$** frente à configuração base; junção suave sem descontinuidade na casca ($\sigma_a = 0$); resíduo TOV $= 6,11 \times 10^{-11}$. |
| **Exp. 011** | Memória de Luz Lenta via EIT ($n_g = 10^7$, $v_g \approx 29,98\text{ m/s}$, $\tau_{\text{arm}} = 500\,\mu\text{s}$ em $^{87}\text{Rb}$) | $-0,694\text{ J/m}^3$ | $2,19 \times 10^{38}\times$ (óptico puro) | Encaixe espacial perfeito ($\Delta x = 52,7\text{ nm} \ll b_0$), retenção de $99,995\%$ de $r$, mas a energia de repouso do gás ($+1,298 \times 10^{12}\text{ J/m}^3$) anula o saldo líquido. |
| **Exp. 012** | Guia Fotônico Oco no Vácuo (CROW — varredura de **122.210** configurações) | $-0,003617\text{ J/m}^3$ | $7,88 \times 10^{52}\times$ (base CROW) | Confinamento de **$99,9996\%$** no vácuo e transmissão de **$99,9987\%$**; determina o teto crítico de massa das paredes ($2,41 \times 10^{-25}\text{ kg/m}^2$). |
| **Exp. 013 (5D)** | Bancada Modular: Cristal Temporal (PTC) + Curvatura ($\xi = -0,030$) + Gravidade **Einstein–Gauss–Bonnet 5D** ($\alpha_{\text{GB}}/b_0^2 = -0,225$) | $-0,003617\text{ J/m}^3$ (óptico) | Redução de **90%** na exigência 5D ($\sim 2,19 \times 10^{37}\times$ combinado) | Varredura de **9.170** candidatos; termo topológico $\mathcal{L}_{\text{GB}} = -7,14 \times 10^{17}\text{ m}^{-4}$ corta 1 ordem de grandeza; algoritmo desliga PTC automaticamente por excesso de bombeio. |
| **Exp. 014 (Fronteira)** | Ação não-linear ($\beta_{\text{NL}} = 2,44 \times 10^{-4}$) + Loop de retroalimentação + Escala de Planck ($10^{-34}\text{ m}$) + Weyl 5D | $-0,017182\text{ J/m}^3$ | $1,658 \times 10^{52}\times$ (4D) / $1,658 \times 10^{51}\times$ (Weyl) | Ganho real de **$4,75\times$** na base 4D ($r: 1,999 \to 2,061$); descoberta de **ponto fixo estável** em ganho crítico $= 8,01917$ (raiz $r = 0,2295$, inclinação $= 0,788 < 1$). |

---

## 3. Verificações Numéricas e Auditoria Física / Numerical Verification & Audit

Todos os módulos incluem testes automáticos de consistência física para impedir soluções não-físicas:
* **Condição de Abertura (*Flare-Out*):** $\frac{b - b'r}{2b^2} > 0$ verificada em $r = b_0$ (ex.: $3846,15\text{ m}^{-1}$ para $b_0 = 130\,\mu\text{m}$).
* **Ausência de Horizontes de Eventos:** $e^{2\Phi(r)} > 0$ e $1 - b(r)/r > 0$ em todo o domínio radial ($257$ pontos).
* **Conservação Covariante ($\nabla_\mu T^{\mu\nu} = 0$):** Resíduo relativo da equação generalizada de Tolman–Oppenheimer–Volkoff (TOV) mantido entre $10^{-11}$ e $10^{-9}$ (resíduo de Bianchi no `Exp. 014` $= 1,44 \times 10^{-9}$).
* **Causalidade e Balanço Energético:** Velocidade de grupo subluminal ($v_g < c$) e erro relativo de conservação eletromagnética $\le 1,24 \times 10^{-8}$.

---

## 4. Limitações e Escopo Epistemológico / Limitations & Epistemological Scope

Para manter rigor científico estrito, este trabalho separa explicitamente resultados de **física semiclássica estabelecida** (`Exp. 008–013`) de **extensões teóricas especulativas** (`Exp. 014`):
1. **Saldo Líquido com Estruturas Materiais:** Embora o núcleo de vácuo atinja densidades negativas locais, a inclusão da densidade de energia de repouso ($m c^2$) das paredes do guia fotônico ($+2,996 \times 10^{14}\text{ J/m}^3$ no `Exp. 012` e $+7,049 \times 10^{14}\text{ J/m}^3$ no `Exp. 014`) mantém o tensor energia-momento total positivo.
2. **Desigualdades Quânticas:** As médias temporais dos pulsos respeitam os limites de Ford–Roman no vácuo; os testes em meios dispersivos e regimes não-lineares possuem caráter exploratório.
3. **Ausência de Solução Dinâmica Completa:** O sistema não resolve a evolução temporal acoplada das equações de Einstein (estabilidade contra colapso dinâmico).

---

## 5. Como Executar / How to Run

1. Clone este repositório ou baixe os arquivos `Exp_012.html`, `Exp_013.html` e `Exp_014.html`.
2. Abra qualquer arquivo `.html` diretamente em um navegador moderno (Chrome, Edge, Firefox ou Safari) — não requer instalação de servidores ou dependências externas.
3. Utilize os botões de otimização automática ou exporte os relatórios completos em formato `.json` e `.csv` para reprodutibilidade.
