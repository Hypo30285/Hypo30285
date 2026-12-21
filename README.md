![Pascal Factory by Beer_Gut_Boomer](assets/pascal_factory_hero_banner.png)

<p align="center">
  <a href="https://huggingface.co/spaces/Beer-Gut-Boomer/Pascal-sm61-Architecture-Guide"><img src="https://img.shields.io/badge/Flagship-Pascal_Factory-00E5A0?style=for-the-badge&logo=github&logoColor=000" alt="Pascal Factory"></a>
  <a href="https://huggingface.co/Beer-Gut-Boomer"><img src="https://img.shields.io/badge/Hugging_Face-Beer--Gut--Boomer-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000" alt="Hugging Face"></a>
  <a href="https://hypo30285.github.io/pascal-factory-monitor/"><img src="https://img.shields.io/badge/Live_Monitor-Read--Only-38BDF8?style=for-the-badge&logo=githubpages&logoColor=000" alt="Live Cloud Monitor"></a>
  <a href="https://huggingface.co/spaces/Beer-Gut-Boomer/Pascal-sm61-Architecture-Guide"><img src="https://img.shields.io/badge/HF_Space-sm__61_Hub-C084FC?style=for-the-badge&logo=huggingface&logoColor=000" alt="Architecture Guide Space"></a>
  <a href="https://beer-gut-boomer-pascal-sm61-architecture-guide.static.hf.space/economics.html"><img src="https://img.shields.io/badge/Economic_Study-$1_Burst_vs_$3K_Server-00E5A0?style=for-the-badge" alt="Economic Study"></a>
  <a href="https://beer-gut-boomer-pascal-sm61-architecture-guide.static.hf.space/philosophy.html"><img src="https://img.shields.io/badge/Philosophy_Paper-Read_Online-38BDF8?style=for-the-badge" alt="Philosophy Paper"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CUDA-12.6%E2%80%9312.9_(%3C13.0)-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/Driver-580_LTS_%7C_nvdriver-0F172A?style=flat-square" alt="Driver">
  <img src="https://img.shields.io/badge/Quants-Q4__K_%7C_Q6__K_%7C_Q8__0_%2B_F32-00E5A0?style=flat-square" alt="Quants">
  <img src="https://img.shields.io/badge/Blocked-0_BF16_%7C_0_F16_%7C_0_IQ*_%7C_0_Q3__K%2FQ5__K-EF4444?style=flat-square" alt="Blocked">
</p>

> *"In no hurry to get the wrong answer."* — **Reliability & Recovery → Numerical Accuracy → Topology-Specific Speed.**  
> Last programmed in **1994** with **Borland Turbo C** on a **Dell 486DX50** (DOS / Win 3.1). Back in **2026** building custom C++17 / CUDA 12.9 `__dp4a` inference engines, audited K-quants, and multi-GPU software for **NVIDIA Pascal (`sm_61`)** workstations.

---

## Featured Engines & Ecosystem

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Hypo30285/Qwen4-35B-A3B-Pascal-GP102-sFNX-Race">
        <img src="assets/gp102_race_banner.png" alt="Q4R Pascal GP102 Race Engine" width="100%">
      </a>
      <br><strong><a href="https://github.com/Hypo30285/Qwen4-35B-A3B-Pascal-GP102-sFNX-Race">Q4R — Qwen4-35B-A3B GP102 Race Engine</a></strong><br>
      <sub><code>sFNX + DFlash2</code> Tensor-Parallel · <code>160–209 tok/s</code> Dual P6000 · <code>114 tok/s</code> 2× 1080 Ti · Browser &amp; GTK3 UIs</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://github.com/Hypo30285/Inkling-2-Mini-Pascal-sFNX">
        <img src="assets/inkling_pascal_banner.png" alt="Inkling-2-Mini Pascal sFNX + DSpark" width="100%">
      </a>
      <br><strong><a href="https://github.com/Hypo30285/Inkling-2-Mini-Pascal-sFNX">Inkling-2-Mini Pascal sFNX + DSpark</a></strong><br>
      <sub>Pure <code>sm_61</code> GP104/GP102 · <code>103.7–145.9 tok/s</code> · <code>95–100%</code> 1-shot · <code>nvdriver</code> BAR1 P2P for GTX</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><img src="assets/gp102_race_icon.png" width="22" align="absmiddle"> <a href="https://huggingface.co/spaces/Beer-Gut-Boomer/Pascal-sm61-Architecture-Guide">Pascal-Factory</a></h3>
      Flagship unified C++17 / CUDA 12.9 (<code>sm_61</code>) inference core, Ed25519-signed plugins, bare-C supervisor, Quantization Foundry, R&amp;D Kernel Studio &amp; Cloud Suite (<code>AGPL-3.0</code>).
      <br><br>
      <h3><img src="assets/gp102_race_icon.png" width="22" align="absmiddle"> <a href="https://hypo30285.github.io/pascal-factory-monitor/">Cloud Adaptation Monitor</a></h3>
      Zero-interaction, strict-CSP, fail-closed scrubbed telemetry dashboard tracking multi-region Pascal model adaptation.
    </td>
    <td width="50%" valign="top">
      <h3><img src="assets/inkling_pascal_icon.png" width="22" align="absmiddle"> <a href="https://github.com/Hypo30285/Pascal-Model-Quantization-Guide">Pascal Model Quantization Guide</a></h3>
      Complete engineering guide explaining why Pascal <code>sm_61</code> + Ivy Bridge <code>AVX1+F16C</code> demand even-bitwidth linear K-quants (<code>Q4_K</code>, <code>Q6_K</code>, <code>Q8_0</code> + <code>F32</code>).
      <br><br>
      <h3><img src="assets/inkling_pascal_icon.png" width="22" align="absmiddle"> <a href="https://huggingface.co/Beer-Gut-Boomer">Hugging Face Vault (Beer-Gut-Boomer)</a></h3>
      Audited Pascal <code>sm_61</code> GGUFs spanning <strong>2 GB GT 1030 → 48 GB Dual Quadro P6000</strong> with <code>SHA256SUMS</code> and Ollama / <code>llama.cpp</code> compatibility.
    </td>
  </tr>
</table>

---

## More Pascal (`sm_61`) Engine & Workstation Repos

| Repository | Focus |
| :--- | :--- |
| [**`Qwen-3.8-27B-Dense-sFNX-DFlash2-Inference-Engine`**](https://github.com/Hypo30285/Qwen-3.8-27B-Dense-sFNX-DFlash2-Inference-Engine) | Dense 27B lossless `Q8_0` + `DFlash2` · `90.0 tok/s` · `20/20` `coding_eval_v1` · `96.7%` LCB |
| [**`Pascal-GP102-sFNX-Port`**](https://github.com/Hypo30285/Pascal-GP102-sFNX-Port) | Original pure `sm_61` + Ivy Bridge port of `johnfink8/sfnx` (`k_pf_q8s_dp4a`, `6×` GQA KV share) |
| [**`PolyStrata-on-13-year-old-Z420-with-RTX-1050Ti-4GB`**](https://github.com/Hypo30285/PolyStrata-on-13-year-old-Z420-with-RTX-1050Ti-4GB) | Out-of-VRAM `strata-poly` running 35B MoE models on a 2013 HP Z420 & `4 GB` GTX 1050 Ti |

---

## Progressive Pascal HomeLab Ladder (`sm_61`)

![Pascal sm_61 Tuned Model Roster](assets/pascal_factory_roster_banner.png)

| Tier | Cards | VRAM | Recommended Hugging Face Collection |
| :--- | :--- | :---: | :--- |
| **GP102 Flagship** | GTX 1080 Ti · TITAN Xp · Tesla P40 · Quadro P6000 | `11–48 GB` | [**Complete sm_61 Suite**](https://huggingface.co/collections/Beer-Gut-Boomer/pascal-sm-61-tuned-llm-and-engine-suite-6b201cb3437f5c528d392120) · [**Flagship Tier**](https://huggingface.co/Beer-Gut-Boomer) |
| **GP104 Mid-Range** | GTX 1070 · GTX 1080 · Tesla P4 · Quadro P4000 / P5000 | `8–16 GB` | [**Beer-Gut-Boomer Collections**](https://huggingface.co/Beer-Gut-Boomer) |
| **Starter HomeLab** | GT 1030 · GTX 1050 Ti · GTX 1060 · Quadro P600 / P2000 / P2200 | `2–6 GB` | [**Architecture & Engines Space**](https://huggingface.co/spaces/Beer-Gut-Boomer/Pascal-sm61-Architecture-Guide) |

> **Driver & CUDA Note:** Multi-GPU consumer GeForce GTX/Titan cards require [`nvdriver`](https://github.com/nvdriver/nvdriver) ([Windows](https://github.com/nvdriver/nvdriver-windows)) for direct BAR1 P2P. Quadro/Tesla and single-GPU Pascal setups use NVIDIA **580 LTS**. Build with **CUDA `12.6–12.9` (`< 13.0`)** — drivers `590+` and CUDA `13.0+` drop Pascal (`sm_61`).
