# L4 AI Studio — Google Colab NVIDIA L4 Notebook'ları

Google Colab **NVIDIA L4 GPU (24 GB VRAM)** üzerinde çalışan ve ürettiği `.mp4` çıktılarını otomatik olarak **Google Drive**'a kaydeden iki hazır notebook + canlı **Open Higgsfield Studio** bağlantısı içerir.

* **Canlı Open Higgsfield Web Stüdyosu (ücretsiz, anahtarsız Colab L4 bağlantılı):** https://open-higgsfield-egg5ygmjoq-nw.a.run.app

## 1. Tek Tıkla Google Colab'da Aç

| Notebook | Açıklama | Colab Bağlantısı |
| --- | --- | --- |
| [`l4_blender_studio.ipynb`](l4_blender_studio.ipynb) | **Blender 4.5.18 LTS** + **NVIDIA OptiX (L4 GPU)** + H.264 `.mp4` → otomatik Google Drive kaydı | [![Colab'da Aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_blender_studio.ipynb) |
| [`l4_ltx25_studio.ipynb`](l4_ltx25_studio.ipynb) | **Lightricks LTX-2.5** (`Lightricks/LTX-2.5`) sesli video üretimi + **Hücre 8 Open Higgsfield L4 Köprüsü** → otomatik Google Drive kaydı | [![Colab'da Aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_ltx25_studio.ipynb) |

Doğrudan linkler:
- Blender L4: https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_blender_studio.ipynb
- LTX-2.5 L4: https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_ltx25_studio.ipynb

## 2. Open Higgsfield ile Ücretsiz LTX-2.5 Kullanımı (Hücre 8 Köprüsü)

1. [`l4_ltx25_studio.ipynb`](https://colab.research.google.com/github/minihizmet-crypto/l4-ai-studio/blob/main/l4_ltx25_studio.ipynb) notebook'unu Colab'da aç.
2. **Çalışma zamanı → Çalışma zamanı türünü değiştir → L4 GPU → Kaydet** seç.
3. https://huggingface.co/Lightricks/LTX-2.5 sayfasında **Agree and Access** onayını ver ve **Read** yetkili token'ını Colab sol panelindeki **🔑 Secrets** bölümüne `HF_TOKEN` adıyla ekle.
4. Hücreleri **1 → 5** sırasıyla çalıştır *(kurulum + LTX-2.5 indirme)*.
5. **Hücre 8**'i çalıştır → ekranda çıkan `https://....trycloudflare.com` adresini kopyala *(bu hücre açık kalsın)*.
6. https://open-higgsfield-egg5ygmjoq-nw.a.run.app sitesini aç → **"L4 Bağla"** kutusuna o adresi yapıştır → **"Bağlan ve Kaydet"**.
7. **LTX 2.5 Fast** veya **LTX 2.5 Pro** ile prompt yazıp üret; videolar hem sitede oynatılır hem otomatik olarak Google Drive'ına (`MyDrive/LTX25_L4_Outputs`) kaydedilir.

> **Güvenlik:** Bu repo hiçbir API anahtarı veya Hugging Face token'ı içermez.
