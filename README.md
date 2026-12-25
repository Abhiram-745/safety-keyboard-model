# Keynilo model

The safety checker that runs on the phone in [Keynilo](https://github.com/Abhiram-745/keynilo), an Android keyboard that warns about scams, bullying and distress. It labels a message as `safe`, `urgency_or_fear`, `financial_or_credential_ask`, `impersonation_or_secrecy` or `harassment_or_self_harm`. The files are GGUF, for llama.cpp, and are attached to the releases.

| Release | Base model | Licence |
|---|---|---|
| `model-qwen-2` | Qwen2.5-1.5B-Instruct, fine-tuned | Apache 2.0, Copyright Alibaba Cloud: see [LICENSE](LICENSE) |
| `model-run2` | Llama 3.2 1B Instruct, fine-tuned | Built with Llama. Llama 3.2 is licensed under the [Llama 3.2 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_2/LICENSE), Copyright © Meta Platforms, Inc. All Rights Reserved. |

How it was trained, on what, and how it is measured: [`tools/model`](https://github.com/Abhiram-745/keynilo/tree/main/tools/model). It is a helper and not a guarantee. It misses messages, and it can be wrong.
