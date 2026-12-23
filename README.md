# Kimi K3.2 Flash Free Desktop — Win10/11 Multimodal Client

<img width="1586" height="992" alt="images1" src="https://github.com/user-attachments/assets/4bb7f86e-c656-4198-ab62-4fa7b6fbdffd" />

Desktop companion and Python OpenAI-compatible client for **Moonshot AI Kimi K3.2 Flash** — a speed- and cost-optimized everyday multimodal model offering a **1,048,576-token context window** and native **text, image, and video** understanding on Windows x64.

<img width="738" height="415" alt="images2" src="https://github.com/user-attachments/assets/20502b98-d5d5-4671-981a-82fc74446980" />

## Everyday Multimodal Speed with One-Million-Token Context

Kimi K3.2 Flash complements heavier reasoning tiers by lowering token latency and API cost dramatically while keeping high throughput for multi-file coding, web automation, and long-document synthesis.

- **Competitive API Rates**: `$0.30` per 1M input tokens and `$1.20` per 1M output tokens (plus discounted cached reads).
- **Native Multimodal Inputs**: Pass screenshots, PDFs, diagrams, and short video clips alongside repository code in a single prompt.
- **Kimi Work Integration**: Designed to mirror Kimi Work task panels, scheduled reminders, and plugin slots cleanly on desktop.
- **Cross-Hardware Optimization**: Tuned for high token-per-second throughput across modern datacenter accelerators.

<img width="2400" height="702" alt="images3" src="https://github.com/user-attachments/assets/f9bab04f-27f8-435e-bb5a-5408117142b7" />


## Python Cost Estimator and Long-Context Preset CLI

Run the zero-dependency Python 3.11+ package (`files/kimi_flash/`) to calculate Kimi K3.2 Flash session costs, inspect context presets, and emit OpenAI-compatible request JSON.
<img width="1280" height="720" alt="images4" src="https://github.com/user-attachments/assets/9614c40f-02ac-42d9-8224-82f7595c7380" />

### CLI Usage

```bash
python -B -m kimi_flash.cli cost --input 250000 --output 12000 --cached 180000
python -B -m kimi_flash.cli preset --mode coding-fast
```

### Pricing Summary

| Tier | Input (per 1M) | Output (per 1M) | Context Window |
| :--- | :--- | :--- | :--- |
| `kimi-k3.2-flash` | `$0.30` | `$1.20` | `1,048,576` tokens |
| Cached input reads | `$0.05` | — | Persistent prefix cache |

### License

MIT License.
<img width="752" height="408" alt="images5" src="https://github.com/user-attachments/assets/189bd5fc-39ee-4673-b56b-e7e57dccfc59" />
