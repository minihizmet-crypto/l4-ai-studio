# L4 AI Studio — Google Colab NVIDIA L4 Notebook'ları

Google Colab **NVIDIA L4 GPU (24 GB VRAM)** üzerinde çalışan ve ürettiği `.mp4` çıktılarını otomatik olarak **Google Drive**'a kaydeden iki hazır notebook içerir.

## 1. Tek Tıkla Google Colab'da Aç

| Notebook | Açıklama | Colab Bağlantısı |
| --- | --- | --- |
| [`l4_blender_studio.ipynb`](l4_blender_studio.ipynb) | **Blender 4.5.18 LTS** + **NVIDIA OptiX (L4 GPU)** + H.264 `.mp4` → otomatik Google Drive kaydı | [![Colab'da Aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_blender_studio.ipynb) |
| [`l4_ltx25_studio.ipynb`](l4_ltx25_studio.ipynb) | **Lightricks LTX-2.5** (`Lightricks/LTX-2.5`) senkronize sesli video üretimi (`fp8-cast`) → otomatik Google Drive kaydı | [![Colab'da Aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_ltx25_studio.ipynb) |

Doğrudan linkler:
- Blender L4: https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_blender_studio.ipynb
- LTX-2.5 L4: https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_ltx25_studio.ipynb

## 2. Hızlı Kullanım (3 Adım)

1. Yukarıdaki **Colab'da Aç** linklerinden istediğini aç.
2. Üst menüden **Çalışma zamanı → Çalışma zamanı türünü değiştir → L4 GPU → Kaydet** seç.
3. *(Sadece LTX-2.5 için)* https://huggingface.co/Lightricks/LTX-2.5 sayfasında **Agree and Access** onayını ver ve **Read** yetkili token'ını Colab sol panelindeki **🔑 Secrets** bölümüne `HF_TOKEN` adıyla ekle.
4. Hücreleri **1 → 7** sırasıyla çalıştır.

> **Güvenlik:** Bu repo hiçbir API anahtarı veya Hugging Face token'ı içermez.
