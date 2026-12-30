# How Much Speedup Is Left for Speculative Decoding on MoE Models?
<p align="center">
  <a href="https://arxiv.org/search/?searchtype=title&amp;query=How+Much+Speedup+Is+Left+for+Speculative+Decoding+on+MoE+Models">
    <img src="https://img.shields.io/badge/arXiv-soon-b31b1b?logo=arxiv&amp;logoColor=white" alt="arXiv | soon">
  </a>
</p>

<p align="center">
  Hongyu Li<sup>1</sup>, Kuan Liu<sup>1</sup>, Hong Huang<sup>1</sup>, Huimin Lu<sup>1</sup>, Yuan Chen<sup>1</sup>, Xiaoyu Shen<sup>2</sup><br>
  <sup>1</sup> City University of Hong Kong · <sup>2</sup> Eastern Institute of Technology, Ningbo
</p>

## 📢 News

We will release our code here soon.

## 📖 Introduction

In speculative decoding (SD), a drafter proposes several tokens and the target model verifies them in one pass. In a mixture-of-experts (MoE) model, those tokens can select different experts. Even a token the target later rejects can require additional expert weights. **When does producing more output tokens per round pay for the extra verification time?**

We study six MoE and four dense targets. **Ideal speedup** compares the time to decode a block one token at a time with the time to verify it in one pass, assuming every draft token is accepted and verification is the only cost. **Realized speedup** compares decoding throughput with a real drafter against ordinary decoding in the same setting.


![Paper overview showing the stages of speculative decoding, the gap from ideal to realized speedup, and the effects of block length, batch size, and expert placement.](assets/figures/overview.png)



## ⚖️ License

The code in this repository is licensed under the [MIT License](LICENSE).

## ✉️ Contact

For questions about the paper or code, email us at <lihy12138@gmail.com>.
