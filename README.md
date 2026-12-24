# Hey, I'm Raph

I build AI tools and many more.

## 🔥 What I'm building right now: imp

[![imp](https://img.shields.io/badge/kekzl/imp-181717?style=flat&logo=github&logoColor=white)](https://github.com/kekzl/imp)
[![Stars](https://img.shields.io/github/stars/kekzl/imp?style=flat&color=yellow)](https://github.com/kekzl/imp/stargazers)
![CUDA](https://img.shields.io/badge/CUDA-13.5-76b900?style=flat&logo=nvidia)
![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?style=flat&logo=cplusplus)
![License](https://img.shields.io/github/license/kekzl/imp?style=flat&color=blue)

A **from-scratch C++/CUDA LLM server for one GPU generation**: NVIDIA Blackwell, RTX 5050 to 5090 and RTX PRO 2000 to 6000, with native FP4 math. No wrapper around llama.cpp or vLLM. One `docker run`, OpenAI and Anthropic API, tool calling, JSON output, thinking models, built-in chat. ~455k lines of C++/CUDA, every one written by [Claude Code](https://claude.ai/claude-code).

**On one RTX 5090**, same model file on both engines, tokens/s:

| | **imp** | vLLM | |
| --- | ---: | ---: | ---: |
| Qwen4-35B-A3B, reading a 3789-token prompt | **27602** | 23405 | 1.18x |
| Qwen4-35B-A3B, one user | **248** | 174 | 1.43x |
| Qwen3.8-27B, one user | **96.4** | 70.7 | 1.36x |
| Qwen3.8-27B, 32 users at once (total) | **1974.8** | 1380.1 | 1.43x |

- 🚀 **Bigger than the card:** Qwen3.8-Flash-Next, a 123.6 GiB checkpoint, on a 32 GB card at **91.8 tok/s**, experts in host RAM

Every number measured, dated and commit-anchored: **[github.com/kekzl/imp](https://github.com/kekzl/imp)**

## AI training for companies

**[AImeric](https://aimeric.de/?utm_source=github)**: online training on AI literacy, cyber security and data protection for small and medium-sized companies, in German. 29 lessons on how AI works and where it fails are [free to read](https://aimeric.de/wissen/?utm_source=github).

## Other things I build

**GPU & AI**

- **[malkin](https://github.com/kekzl/malkin)**: LLM server for CPUs, AVX-512 and Arm Neoverse only. On a Ryzen 9800X3D it reads prompts 1.44x to 4.34x as fast as llama.cpp, same GGUF.
- **[apa](https://github.com/kekzl/apa)**: adaptive-precision attention prefill for `sm_120a`: FP4 pass plus exact FP16 hot tiles.
- **[cplusplus-cuda-graph](https://github.com/kekzl/cplusplus-cuda-graph)**: recovers CUDA launch and destructor edges for CodeGraph. On imp: kernel launch coverage 74.2% → 99.3%.
- **[axo](https://github.com/kekzl/axo)**: continually learning spiking neural network in C++23/CUDA, local plasticity (STDP, R-STDP) instead of backprop.
- **[guilty-until-proven](https://github.com/kekzl/guilty-until-proven)**: operating manual for a Claude Code session that drives other sessions and rejects anything without evidence.
- **[PromptMill](https://github.com/kekzl/PromptMill)**: local-first prompt generator, 132 roles for video, image, audio and 3D models. Offline, auto-scaled to your VRAM.

**Infrastructure & tools**

- **[proxmox-tools](https://github.com/kekzl/proxmox-tools)**: cluster-wide Proxmox VE CLI tools: snapshots, orphaned disks, backup, node and VM audits, best practice lint. One file each, stdlib Python.
- **[entra-id-secrets-notification](https://github.com/kekzl/entra-id-secrets-notification)**: alerts on expiring Entra ID secrets and certificates via Teams, Slack, Email or Webhook.
- **[mailcow-ai-filter](https://github.com/kekzl/mailcow-ai-filter)**: AI email sorting for MailCow, generates Sieve filters with Claude or local LLMs.
- **[MeetingRoomUsageAnalyzer](https://github.com/kekzl/MeetingRoomUsageAnalyzer)**: meeting room usage via Microsoft Graph, React + FastAPI dashboard.
- **[dns-speedtester](https://github.com/kekzl/dns-speedtester)**: finds the fastest DNS resolver from your location, stdlib Python in a container.
- **[bienchen](https://github.com/kekzl/bienchen)**: a honeybee flying through a summer meadow, real-time WebGL2, no build step.

## Stack

**Infrastructure** · `VMware vSphere` `NetApp` `OpenZFS` `Linux` `Docker` `Ansible` `Entra ID` `Microsoft 365`

**AI / ML** · `CUDA` `C++23` `NVFP4` `LLM Inference` `LLM Pretraining` `Claude Code`

## Interests

Custom Water Cooling · PC Building · Home Automation · AI Video Generation · Stock Market · Skiing

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/raphael-friedmann-a0617213b/)
