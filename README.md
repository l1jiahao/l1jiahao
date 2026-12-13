<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Jiahao Li — World–Action Models for Embodied Intelligence" src="./assets/hero-dark.svg" width="100%" />
</picture>

<br/><br/>

<a href="https://argonx.dev/"><img src="https://img.shields.io/badge/Website-argonx.dev-10B981?style=flat-square&labelColor=0D1117&logo=googlechrome&logoColor=10B981" alt="Website" /></a>
<a href="https://argonx.dev/#work-aaai27"><img src="https://img.shields.io/badge/WAM-AAAI--27_First_Author_(Accepted)-10B981?style=flat-square&labelColor=0D1117" alt="WAM paper AAAI-27 first author accepted" /></a>
<a href="https://arxiv.org/abs/2604.16776"><img src="https://img.shields.io/badge/SAVE-ICLR_2026_First_Author-10B981?style=flat-square&labelColor=0D1117&logo=arxiv&logoColor=10B981" alt="SAVE ICLR 2026 first author" /></a>
<a href="https://argonx.dev/publications"><img src="https://img.shields.io/badge/Publications-8_Papers-0F766E?style=flat-square&labelColor=0D1117&logo=googlescholar&logoColor=2DD4BF" alt="Publications" /></a>
<a href="https://argonx.dev/assets/files/cv.pdf"><img src="https://img.shields.io/badge/CV-PDF-1F6F5B?style=flat-square&labelColor=0D1117&logo=readthedocs&logoColor=2DD4BF" alt="CV" /></a>
<a href="https://x.com/argonx12"><img src="https://img.shields.io/badge/X-%40argonx12-0F766E?style=flat-square&labelColor=0D1117&logo=x&logoColor=2DD4BF" alt="X @argonx12" /></a>
<a href="mailto:argonli.ai@gmail.com"><img src="https://img.shields.io/badge/Email-argonli.ai%40gmail.com-1F6F5B?style=flat-square&labelColor=0D1117&logo=gmail&logoColor=2DD4BF" alt="Email" /></a>

</div>

<br/>

```console
li@embodied:~$ whoami
Jiahao Li — Embodied AI Researcher (industry) · M.Eng. Fudan University (2023–2026)

li@embodied:~$ cat research.focus
published/     AAAI-27 · first-author paper on World–Action Models (paper forthcoming)
               ICLR 2026 · first author · SAVE (DiT + OT flow matching + multi-condition CFG)
active/        World–Action Models · memory · native long-horizon training
eval/          RL post-training · simulation & robotics benchmarks
foundation/    DiT · OT flow matching · diffusion models · latent VAEs · CFG
```

## Research & Capability Map

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/research-map-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/research-map-light.svg" />
  <img alt="Research and Capability Map: Generative Modeling Foundations to Embodied World–Action Models" src="./assets/research-map-dark.svg" width="100%" />
</picture>

</div>

## Selected Work

<table>
  <tr>
    <td width="240" align="center" valign="middle">
      <a href="https://argonx.dev/#work-aaai27"><strong>AAAI-27</strong></a><br/>
      <sub>Paper forthcoming</sub>
    </td>
    <td valign="top">
      <strong>World–Action Models (title forthcoming)</strong><br/>
      <img src="https://img.shields.io/badge/AAAI--27-First_Author,_Accepted-10B981?style=flat-square&labelColor=0D1117" alt="AAAI-27 First Author Accepted" /><br/><br/>
      A first-author paper on World–Action Models for embodied intelligence. The title, paper, and code will be linked here once the work is public.
    </td>
  </tr>
  <tr>
    <td width="240" align="center" valign="middle">
      <a href="https://openreview.net/forum?id=l7QEoK4uDP">
        <img src="./assets/cover-save.png" width="220" alt="SAVE method overview" />
      </a>
    </td>
    <td valign="top">
      <strong>SAVE: Multi-Condition Generation with Gene Block Attention</strong><br/>
      <img src="https://img.shields.io/badge/ICLR_2026-First_Author-10B981?style=flat-square&labelColor=0D1117" alt="ICLR 2026 First Author" /><br/><br/>
      <code>Latent VAE</code> <code>DiT</code> <code>OT Flow Matching</code> <code>Multi-Condition CFG</code><br/><br/>
      Latent VAE + DiT with optimal-transport flow matching, block-structured attention, and multi-condition CFG — the same toolkit (DiT backbones, flow-matching generation, structured attention, compositional conditioning) that now underpins my work on World–Action Models. Released as the <code>sc-save</code> Python package and CLI on PyPI and Hugging Face.<br/><br/>
      <a href="https://openreview.net/forum?id=l7QEoK4uDP"><img src="https://img.shields.io/badge/Paper-OpenReview-0F766E?style=flat-square&labelColor=0D1117" alt="SAVE Paper" /></a>
      <a href="https://arxiv.org/abs/2604.16776"><img src="https://img.shields.io/badge/arXiv-2604.16776-1F6F5B?style=flat-square&labelColor=0D1117&logo=arxiv&logoColor=2DD4BF" alt="SAVE arXiv" /></a>
      <a href="https://save.argonx.dev"><img src="https://img.shields.io/badge/Project_Page-save.argonx.dev-245D50?style=flat-square&labelColor=0D1117" alt="SAVE Project Page" /></a>
      <a href="https://github.com/fdu-wangfeilab/sc-save"><img src="https://img.shields.io/badge/Code-sc--save-10B981?style=flat-square&labelColor=0D1117&logo=github&logoColor=white" alt="SAVE Code" /></a>
      <a href="https://pypi.org/project/sc-save/"><img src="https://img.shields.io/badge/PyPI-sc--save-0F766E?style=flat-square&labelColor=0D1117&logo=pypi&logoColor=2DD4BF" alt="SAVE PyPI" /></a>
    </td>
  </tr>
</table>

## Technical Stack

| Domain | Focus & Tools |
| :--- | :--- |
| **World–Action Models** | ![WAM](https://img.shields.io/badge/Embodied_AI-World--Action_Models-10B981?style=flat-square&labelColor=0D1117) ![Action](https://img.shields.io/badge/Policy-Action_Generation-0F766E?style=flat-square&labelColor=0D1117) ![Memory](https://img.shields.io/badge/Focus-Long--Horizon_Memory-10B981?style=flat-square&labelColor=0D1117) ![Long-Horizon](https://img.shields.io/badge/Training-Native_Long--Horizon-0F766E?style=flat-square&labelColor=0D1117) |
| **Generative Modeling** | ![DiT](https://img.shields.io/badge/Backbone-DiT_%26_Structured_Attention-0F766E?style=flat-square&labelColor=0D1117) ![Flow Matching](https://img.shields.io/badge/Generative-OT_Flow_Matching-10B981?style=flat-square&labelColor=0D1117) ![Diffusion](https://img.shields.io/badge/Generative-Diffusion_Models-0F766E?style=flat-square&labelColor=0D1117) ![VAE](https://img.shields.io/badge/Representation-Latent_VAEs-1F6F5B?style=flat-square&labelColor=0D1117) ![CFG](https://img.shields.io/badge/Control-Multi--Condition_CFG-10B981?style=flat-square&labelColor=0D1117) |
| **Training & Evaluation** | ![Scale](https://img.shields.io/badge/Training-Large--Scale_GPU-10B981?style=flat-square&labelColor=0D1117) ![RL](https://img.shields.io/badge/Post--Training-RL_Post--Training-0F766E?style=flat-square&labelColor=0D1117) ![Sim](https://img.shields.io/badge/Eval-Simulation_%26_Robotics_Benchmarks-1F6F5B?style=flat-square&labelColor=0D1117) |
| **Research Engineering** | ![PyTorch](https://img.shields.io/badge/PyTorch-0D1117?style=flat-square&logo=pytorch&logoColor=10B981) ![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=2DD4BF) ![PyPI](https://img.shields.io/badge/PyPI_Packaging-0D1117?style=flat-square&logo=pypi&logoColor=10B981) ![HF](https://img.shields.io/badge/Hugging_Face-0D1117?style=flat-square&logo=huggingface&logoColor=2DD4BF) ![uv](https://img.shields.io/badge/uv-0D1117?style=flat-square&logo=uv&logoColor=10B981) ![pytest](https://img.shields.io/badge/pytest-0D1117?style=flat-square&logo=pytest&logoColor=2DD4BF) |

## Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/l1jiahao/l1jiahao/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/l1jiahao/l1jiahao/output/snake-light.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/l1jiahao/l1jiahao/output/snake-light.svg" />
</picture>

<br/>

<sub>
  <strong>M.Eng.</strong> Fudan University (2023–2026) · <strong>B.Eng.</strong> Nanchang University (2019–2023) ·
  <a href="https://argonx.dev/#research">Research Overview</a> ·
  <a href="mailto:argonli.ai@gmail.com?subject=WAM%20research">Discuss WAM Research</a>
</sub>

</div>
