# AI Model Integrity Verifier

**Detect and prevent silent AI weight tampering with cryptographic seals.**

Most security tools inspect network traffic, API calls, and access logs.  
None of them look inside your model's 32-bit floating-point weights.

This tool does.

---

## The Attack

An attacker who compromises an edge device can:

1. Replace your approved model with a poisoned version
2. Keep accuracy identical on random inputs
3. Activate a backdoor on specific trigger inputs

Your firewall won't see it. Your WAF won't see it. Your anomaly detection won't see it.

This is not theoretical. [Sleepy Pickle (2024)](https://blog.trailofbits.com/2024/06/11/unserialized-exploits-sleepy-pickle-and-pickleassist/) and [PoisonedRAG (2025)](https://arxiv.org/abs/2402.07867) demonstrated these attacks in research. Most organizations have zero detection.

---

## What This Tool Does

```
attack   → Demonstrates the vulnerability (bit-flip a single weight, output barely changes)
seal     → Generates an HMAC-SHA256 cryptographic fingerprint of your approved weights
verify   → Checks a model against that fingerprint before loading
```

### Quick Start

```bash
git clone https://github.com/Freedomwithin/AI-Model-Integrity-Verifier
cd AI-Model-Integrity-Verifier
pip install numpy torch  # or onnx, tensorflow — only install what you need

# 1. See the attack in action
python model_tamper_demo.py attack your_model.pt --report vuln.html

# 2. Seal your approved model
python model_tamper_demo.py seal your_model.pt --output approved.seal.json

# 3. Verify before every load
python model_tamper_demo.py verify your_model.pt --seal approved.seal.json
# Exit 0 = clean. Exit 1 = tampered.
```

---

## Supported Formats

| Format | Extension | Library required |
|--------|-----------|-----------------|
| PyTorch | `.pt`, `.pth`, `.pkl` | `torch` |
| SafeTensors | `.safetensors` | `safetensors` |
| ONNX | `.onnx` | `onnx`, `onnxruntime` |
| Keras / TensorFlow | `.h5`, SavedModel dir | `tensorflow` |
| NumPy | `.npy` | `numpy` (always installed) |

Only install the library for your model format. No other dependencies.

---

## How the Seal Works

```python
# Generation: HMAC-SHA256 over raw weight bytes
seal = hmac.new(secret_key, weights.tobytes(), hashlib.sha256).digest()

# Verification: constant-time comparison (timing-attack resistant)
hmac.compare_digest(computed_seal, stored_seal)
```

The seal is deterministic and cheap. Verify once at load time. Negligible overhead.

The `approved.seal.json` output looks like this:

```json
{
  "seal": "592f97d4fadf55b6bef52c42268e212cee8452592a4ffa458ffe0f17727b7b61",
  "algorithm": "HMAC-SHA256",
  "model_path": "resnet50_weights.pth",
  "model_format": "pytorch",
  "weight_count": 25610205
}
```

---

## What the Attack Demo Actually Does

**Be honest about this before using it on a client:** The `attack` command uses a simplified mock inference — it does not load a real neural network architecture and run a forward pass. What it *does* do:

- Loads your real model weights (the sealing/verification code is real)
- Identifies high-magnitude weights heuristically (a real attack vector)
- Applies a single bit-flip (delta=0.01 by default)
- Runs a dot-product proxy to show confidence barely changes

**Why this is still a valid demo:** The threat is real. The sealing mechanism is production-viable. The inference mock is a stand-in for "your own model architecture" — which varies per client. Real audit engagements integrate the verification layer into the client's existing inference pipeline.

---

## Production Integration

Add verification as a pre-flight check before your model loads:

```python
import subprocess, sys

def load_model_safely(model_path, seal_path):
    result = subprocess.run(
        ["python", "model_tamper_demo.py", "verify", model_path, "--seal", seal_path],
        capture_output=True
    )
    if result.returncode != 0:
        raise RuntimeError("Model integrity check failed. Refusing to load.")
    # Load normally
    return torch.load(model_path)
```

Or import the functions directly:

```python
from model_tamper_demo import load_model_weights, verify_seal
import json

weights, _, _ = load_model_weights("your_model.pt")
seal_data = json.load(open("approved.seal.json"))
if not verify_seal(weights.tobytes(), seal_data["seal"]):
    raise RuntimeError("Tampered model detected. Halting.")
```

---

## What This Is Not

- **Not a full ZK-ML solution** — zero-knowledge proofs for large models (LLMs) are not yet practical at inference speed. This tool uses cryptographic hashes, which are faster and deployable today.
- **Not real-time per-inference verification** — the seal is checked at model load time, not per forward pass.
- **Not a substitute for TEE attestation** — for hardware-level guarantees on edge nodes, combine this with Intel SGX / ARM TrustZone / AWS Nitro attestation.

---

## The Bigger Picture

This tool covers **Tier 2** of a production-viable hybrid integrity framework:

| Tier | Mechanism | What it proves | Practicality |
|------|-----------|----------------|--------------|
| 1 | TEE + Remote Attestation | Hardware proof that the right binary loaded | All models on supported hardware |
| **2** | **HMAC-SHA256 (this tool)** | **Cryptographic fingerprint of approved weights** | **All models — lightweight, deploy today** |
| 3 | Selective ZK-ML proofs | Inference used committed weights | Small models (<10M params) or critical layers only |

---

## Professional Audits

If you need the full stack — Tier 1 TEE attestation, Tier 2 HMAC verification, and Tier 3 ZK-ML proofs for critical decision layers — we offer a **$10k, 5-day Lite Integrity Snapshot**:

- Risk Matrix: your highest-risk edge model identified
- Blindness Check: evasion rate of your current tooling vs. this approach (30 attacks, 95% CI)  
- Script Handoff: `verify_model_integrity.py` configured for your model, yours to keep

No ZK required for the Lite tier. Just a straight answer: *can your deployment detect weight tampering?*

→ **[Book a 30-minute inquiry call](https://calendly.com/jonathon-koerner/ai-model-integrity-verifier-inquiry)** — or visit [trustchainsovereign.com](https://www.trustchainsovereign.com)

---

## License

MIT — use it, modify it, ship it. If you build something with it, a star is appreciated.

---

*Built by [Sovereign Intelligence Core](https://www.trustchainsovereign.com) — we find the blind spots.*