<p align="center">
  <img src="./assets/banner.svg" alt="Mehrdad Dastouri — Quantitative ML & Market Microstructure Researcher" width="100%" />
</p>

<p align="center">
  <a href="https://mehrdaddastouri.github.io/"><img src="https://img.shields.io/badge/Website-mehrdaddastouri.github.io-0F172A?style=flat-square&logo=googlechrome&logoColor=38BDF8" alt="Website" /></a>
  <a href="https://mehrdaddastouri.github.io/assets/files/Mehrdad_Dastouri_CV_2026.pdf"><img src="https://img.shields.io/badge/CV-PDF_2026-0F172A?style=flat-square&logo=readthedocs&logoColor=34D399" alt="CV PDF" /></a>
  <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7755523"><img src="https://img.shields.io/badge/SSRN-Working_Paper_7755523-0F172A?style=flat-square&logo=elsevier&logoColor=FBBF24" alt="SSRN 7755523" /></a>
  <a href="https://orcid.org/0009-0003-7959-770X"><img src="https://img.shields.io/badge/ORCID-0009--0003--7959--770X-0F172A?style=flat-square&logo=orcid&logoColor=A6CE39" alt="ORCID" /></a>
  <a href="https://www.linkedin.com/in/seyedmehrdad-dastouri-b855a93a2"><img src="https://img.shields.io/badge/LinkedIn-Profile-0F172A?style=flat-square&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>
  <a href="mailto:s.dastouri@alumni.sbu.ac.ir"><img src="https://img.shields.io/badge/Email-s.dastouri@alumni.sbu.ac.ir-0F172A?style=flat-square&logo=gmail&logoColor=E2E8F0" alt="Email" /></a>
</p>

---

### Research Agenda

I study **quantitative market microstructure**, **stochastic control**, **distributionally robust reinforcement learning (DR-RL)**, and **online conformal risk control** under non-stationary order flow. My work bridges formal game-theoretic and convex optimization formulations—Stackelberg equilibria, 1-Wasserstein ambiguity sets, and closed-form KKT clearing—with vectorized Python/PyTorch simulation and empirical on-chain and Level-2 order-book forensics.

---

### Featured Working Papers (2026)

**[Distributionally Robust Reinforcement Learning for Dynamic Fee Mechanisms under Non-Stationary Order Flow in Automated Market Makers](https://github.com/MehrdadDastouri/amm-dr-rl-uniswap-v4)**  
*Mehrdad Dastouri (Solo Author)* · [SSRN 7755523](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7755523) · [Working Paper (PDF)](https://mehrdaddastouri.github.io/assets/files/Dastouri_2026_AMM_DR_RL_Working_Paper.pdf) · [Technical Monograph (Upon Request)](mailto:s.dastouri@alumni.sbu.ac.ir?subject=Request%3A%20Extended%20Technical%20Monograph%20(AMM%20DR-RL%202026)) · [Reproducible Code](https://github.com/MehrdadDastouri/amm-dr-rl-uniswap-v4)

<p align="center">
  <img src="./assets/pipeline.svg" alt="Oracle-free Uniswap v4 Dynamic Fee Control Pipeline" width="100%" />
</p>

<p align="center">
  <img src="./assets/kpi_dashboard.svg" alt="Mainnet-Calibrated Benchmark Dashboard" width="100%" />
</p>


**[Regime-Aware Distributionally Robust Market Making in Non-Stationary CLOBs: Exact Wasserstein-1 HJB Perturbation with Bayesian Changepoint Variance Reset](https://github.com/MehrdadDastouri/clob-w1-bocpd-dro-glft)**  
*Mehrdad Dastouri (Solo Author)* · [Working Paper (PDF)](https://mehrdaddastouri.github.io/assets/files/Dastouri_2026_CLOB_W1_BOCPD_DRO_GLFT.pdf) · [Reproducible Code](https://github.com/MehrdadDastouri/clob-w1-bocpd-dro-glft)  
*Exact $-k\varepsilon|q|$ Kantorovich-Rubinstein HJB perturbation + causal BOCPD log-RV variance reset & rolling $W_1$ shift: `98.5%` oracle capture (`-94.4%` MDD vs. Classical GLFT) in Exp 1; `-72.9%` Aug 1–5 crash MDD reduction and `8/8` strictly monotonic ablation splits on Binance 1s ETH/USDC.*

**[Delay-Compensated Conformal Risk Control Under Non-Stationary Microstructure Regimes: Stabilized Path Signatures, Two-Time-Scale Score Tracking, and Online Recalibration](https://github.com/MehrdadDastouri/sig-ts-dpid-conformal)**  
*Mehrdad Dastouri (Solo Author)* · [Working Paper (PDF)](https://mehrdaddastouri.github.io/assets/files/Dastouri_2026_Sig_TS_DPID_Conformal_Risk.pdf) · [Reproducible Code](https://github.com/MehrdadDastouri/sig-ts-dpid-conformal)  
*`asinh`-stabilized depth-3 path signatures (`1.625 -> 0.596` crash RMSE) + Two-Time-Scale Delay-Compensated Conformal PID removing equilibrium ratchet bias: lowest Aug Winkler (`2.601`, `77.1%` worst-case 24h local cov.), `-44.9%` crash ECE cut under prior shift (`0.0195`), and sole method passing Christoffersen CC across all 5m 95% dynamic VaR regimes (`2.350` / `1.717` bps pinball).*

---

### Core Research Vectors &amp; Stack

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Mathematical &amp; Modeling Domains</strong><br/><br/>
      • Distributionally Robust RL &amp; 1-Wasserstein Duality<br/>
      • Stackelberg Games &amp; Closed-Form KKT Clearing<br/>
      • Automated Market Makers (Uniswap v3 / v4 Hooks)<br/>
      • Level-2 Order-Book Forensics, OFI &amp; Fractional Differentiation<br/>
      • Out-of-Sample Shadow Validation &amp; Regime Stress Testing
    </td>
    <td width="50%" valign="top">
      <strong>Engineering &amp; Reproducible Research Stack</strong><br/><br/>
      • <code>Python</code> · <code>PyTorch</code> · <code>NumPy</code> · <code>SciPy</code> · <code>Pandas</code> · <code>LightGBM</code> · <code>Scikit-learn</code><br/>
      • <code>Solidity</code> (Uniswap v4 Hook Spec &amp; EVM Gas Profiling)<br/>
      • Vectorized Simulation (<code>VecAMMEnv</code>) &amp; Archival Ethereum RPC<br/>
      • <code>SQL</code> · <code>Linux (WSL2)</code> · <code>Bash</code> · <code>Docker</code> · <code>Git</code><br/>
      • <code>Quarto</code> · <code>LaTeX</code> · <code>Pandoc</code> (Automated Scientific Publishing)
    </td>
  </tr>
</table>
