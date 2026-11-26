# Mehrdad Dastouri

**Quantitative Machine Learning & Market Microstructure Researcher**  
Independent Researcher · M.Sc. Computer Science (Data Mining), Shahid Beheshti University

[Website](https://mehrdaddastouri.github.io/) · [CV (PDF)](https://mehrdaddastouri.github.io/assets/files/Mehrdad_Dastouri_CV_2026.pdf) · [SSRN (7755523)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7755523) · [ORCID](https://orcid.org/0009-0003-7959-770X) · [LinkedIn](https://www.linkedin.com/in/seyedmehrdad-dastouri-b855a93a2) · [Email](mailto:s.dastouri@alumni.sbu.ac.ir)

---

### Research Focus

My work sits at the intersection of **quantitative market microstructure**, **stochastic control**, and **distributionally robust reinforcement learning (DR-RL)** under non-stationary order flow. I combine game-theoretic and convex optimization modeling (Stackelberg games, Wasserstein ambiguity sets, KKT clearing) with vectorized Python/PyTorch simulation and empirical on-chain and Level-2 order-book forensics.

---

### Featured Working Paper (2026)

**[Distributionally Robust Reinforcement Learning for Dynamic Fee Mechanisms under Non-Stationary Order Flow in Automated Market Makers](https://github.com/MehrdadDastouri/amm-dr-rl-uniswap-v4)**  
*Mehrdad Dastouri (Solo Author)* · [SSRN Working Paper No. 7755523](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7755523) · [Working Paper (PDF)](https://mehrdaddastouri.github.io/assets/files/Dastouri_2026_AMM_DR_RL_Working_Paper.pdf) · [Technical Monograph (PDF)](https://mehrdaddastouri.github.io/assets/files/Dastouri_2026_AMM_DR_RL_Monograph.pdf)

Oracle-free dynamic swap-fee control for Uniswap v4 `beforeSwap` hooks formulated as a Robust MDP nested inside a sequential Stackelberg game with closed-form KKT arbitrage clearing and empirically calibrated retail demand, distilled into a deterministic 15-coefficient O(1) polynomial.

| Benchmark / Metric | Result | Evaluation Context |
| :--- | :--- | :--- |
| **Flash-Crash Net LVR** | **−57.5%** vs. 5 bps static | Aug 2024 ETH/USDC crash (15.8M 1s CEX + 31,252 mainnet swaps) |
| **Maximum Drawdown** | **−59.4%** vs. 5 bps static | Aug 2024 OOD crash regime |
| **Stationary Oracle Efficiency** | **94.1%** of full-info oracle PnL | Sep 2024 stationary regime (strictly oracle-free) |
| **On-Chain Execution Cost** | **< 2,000 EVM gas** | 15-coefficient degree-2 ridge-distilled polynomial |

---

### Technical Toolkit

* **Languages & Smart Contracts:** Python, SQL, Bash / PowerShell, Solidity (Uniswap v4 Hook Specification & EVM Gas Analysis)
* **ML & Optimization:** PyTorch, NumPy, SciPy, Pandas, Scikit-learn, tsfresh; PPO & Distributionally Robust RL, Convex & KKT Optimization, Wasserstein Ambiguity Sets, Policy Distillation
* **Quantitative Infrastructure:** High-Frequency L2 Order-Book & On-Chain RPC Forensics, Vectorized Simulation (`VecAMMEnv`), Linux (WSL2), Git, Docker, Quarto, LaTeX
