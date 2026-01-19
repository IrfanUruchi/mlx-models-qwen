# MLX Models: Qwen 2.5 (Apple Silicon)

MLX-ready **Qwen 2.5 Instruct** models converted and quantized for fast **on-device inference** on Apple Silicon using **mlx-lm**.

> Benchmarks shown below were measured on **MacBook Pro (M3 Pro)**.  
> Performance on other Apple devices (including iPhone/iPad) will vary.

---

## Available Models (Hugging Face)

### Qwen 2.5 – 0.5B Instruct
- **4-bit**  
  https://huggingface.co/Irfanuruchi/Qwen2.5-0.5B-Instruct-MLX-4bit
- **8-bit**  
  https://huggingface.co/Irfanuruchi/Qwen2.5-0.5B-Instruct-MLX-8bit

### Qwen 2.5 – 1.5B Instruct
- **4-bit**  
  https://huggingface.co/Irfanuruchi/Qwen2.5-1.5B-Instruct-MLX-4bit
- **8-bit**  
  https://huggingface.co/Irfanuruchi/Qwen2.5-1.5B-Instruct-MLX-8bit

---

## Quick Specs (M3 Pro)

| Model | Quant | Disk | Peak RAM | Notes |
|------|------:|-----:|---------:|------|
| Qwen 0.5B | 4-bit | ~77 MB | ~0.25 GB | Extremely lightweight |
| Qwen 0.5B | 8-bit | ~150 MB | ~0.45 GB | Higher precision |
| Qwen 1.5B | 4-bit | ~230 MB | ~0.85 GB | Best balance |
| Qwen 1.5B | 8-bit | ~400 MB | ~1.60 GB | Higher quality |

---

## Installation

```bash
python3 -m venv mlx-env
source mlx-env/bin/activate
pip install -U mlx-lm
```

---

## Usage Examples

### Qwen 2.5 – 0.5B (4-bit)
```bash
mlx_lm.generate   --model Irfanuruchi/Qwen2.5-0.5B-Instruct-MLX-4bit   --prompt "Reply with exactly 3 bullet points, 4–8 words each: what can you do offline?"   --max-tokens 80
```

### Qwen 2.5 – 1.5B (8-bit)
```bash
mlx_lm.generate   --model Irfanuruchi/Qwen2.5-1.5B-Instruct-MLX-8bit   --prompt "Explain aliasing in simple terms with one example."   --max-tokens 140
```

---

## Conversion Notes

Models were converted and quantized using `mlx_lm.convert`

---

## License

This repository contains **documentation only**.  
Each model follows the **original Qwen license** as specified in its respective Hugging Face repository.
