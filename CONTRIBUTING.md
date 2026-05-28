# Contributing

Thanks for your interest. This is a focused tool — contributions should stay in scope.

---

## What's In Scope

- **New model format support** — adding loaders for formats not currently handled (e.g., `.gguf`, CoreML, TensorRT)
- **Real inference integration** — replacing the mock inference in `run_sample_inference` with real forward passes for specific architectures
- **Attack variants** — additional tampering methods beyond bit-flip (e.g., layer substitution, weight scaling)
- **Bug fixes** — anything broken, especially edge cases in weight extraction
- **Platform support** — Windows/macOS compatibility issues

## What's Out of Scope

- Adding dependencies that aren't optional
- Changing the CLI interface without discussion
- Anything that turns this into a general ML toolkit

---

## How to Contribute

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-thing`
3. Make your change — keep it minimal and focused
4. Test it: `python model_tamper_demo.py demo` should still pass clean
5. Open a PR with a short description of what and why

## Adding a New Model Format

The pattern is consistent — follow the existing loaders in `load_model_weights()`:

```python
if model_path.suffix == '.your_format':
    try:
        import your_library
        # Extract weights as a flat numpy array
        weights = ...
        return weights.flatten(), {'format': 'your_format'}, 'your_format'
    except ImportError:
        raise ImportError("your_library not installed. Run: pip install your_library")
```

Key requirements:
- Import inside the block (optional dependency)
- Return a flat `np.ndarray`, a metadata dict, and a format string
- Raise `ImportError` with install instructions if the library isn't present

---

## Reporting Issues

Open a GitHub issue with:
- Your OS and Python version
- The model format you're using
- The full error output

---

## Note on the Mock Inference

`run_sample_inference()` is intentionally a simplified proxy. It is **not** meant to be replaced with a universal real inference engine — that would require knowing the model architecture, which varies per client. If you want to add real inference for a specific architecture (e.g., ResNet50), do it as an optional subcommand or a separate script, not a replacement.
