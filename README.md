# Sintaxis G Music — Modelos de IA (ONNX FP16)

Este repositorio aloja únicamente los **assets binarios** (`.onnx`) distribuidos como
GitHub Releases para la función de Separación de Stems por IA de
[Sintaxis G Music](https://github.com/SINTAXIS-G/sintaxis-g-music). No contiene código.

Los modelos se descargan bajo demanda, directo por HTTPS desde la app, y se verifican
con su hash SHA-256 exacto antes de instalarse en el dispositivo.

## Release `ai-models-v1`

| Archivo | Tamaño | SHA-256 |
|---|---|---|
| `UVR_MDXNET_KARA_fp16.onnx` | ~15 MB | `635fd38260597385c29e078296b82e7e5e04f70ca8c63f19e2048d6c5b171c7e` |
| `UVR-MDX-NET-Inst_HQ_4_fp16.onnx` | ~29 MB | `8a44b875f7c2f6fabc8a13637bcae73c37b54b178e35354edea47d12525880db` |

Modelos MDX-Net de [Ultimate Vocal Remover 5](https://github.com/Anjok07/ultimatevocalremovergui),
convertidos a FP16 para reducir tamaño y uso de RAM en dispositivos móviles.
