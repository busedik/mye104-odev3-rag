# Belge Tabanlı Soru-Cevap Asistanı (RAG)

**Kapadokya Üniversitesi · MYE104 Yapay Zekâ Destekli Modern Yazılım Geliştirme · Ödev 3**

Hazırlayan: Buse Dik

*Kuzey Feneri Gökyüzü Gözlem Kulübü* adlı **kurgusal** bir kulübün belgelerinden soru cevaplayan bir asistan. Cevaplar yalnızca belgelere dayanır; belgede olmayan sorulara "Bu konu belgelerde geçmiyor." yanıtı verilir.

## Nasıl çalışır?
1. PDF belgeler okunur ve parçalara bölünür (`chunk_size` 300 ve 1000, `overlap` 50).
2. Parçalar `gemini-embedding-2` ile vektöre çevrilip FAISS dizinine eklenir.
3. Soruya en benzer 3 parça bulunur.
4. Parçalar ve sistem talimatı (v3) Gemini modeline (`gemini-3.5-flash-lite`) gönderilir.
5. Cevap, kaynak dosya ve sayfa bilgisiyle Gradio arayüzünde gösterilir.

## Çalıştırma
1. `asistan.ipynb` dosyasını Google Colab'da aç.
2. [Google AI Studio](https://aistudio.google.com/)'dan bir Gemini API anahtarı al.
3. `Çalışma zamanı → Tümünü çalıştır` seç.
4. Anahtarı `getpass` kutusuna yapıştır.
5. İstendiğinde `belgeler/` klasöründeki iki PDF'i yükle.

## Sonuçlar
10 test sorusunun 10'u iki `chunk_size` değerinde de doğru cevaplandı; belgede olmayan 3 soru reddedildi, halüsinasyon görülmedi. İlk denemede 1 soru eksikti; sistem talimatı v3'e güncellenerek düzeltildi. Ayrıntılar `test_sorulari.md` ve `prompts.md` dosyalarında.

## Depo yapısı
| Dosya / klasör | İçerik |
|---|---|
| `asistan.ipynb` | Çalıştırılmış Colab defteri |
| `belgeler/` | Asistanın kullandığı iki PDF |
| `test_sorulari.md` | 10 test sorusu, sonuçlar ve `chunk_size` karşılaştırması |
| `prompts.md` | Sistem talimatı sürümleri, promptlar, hatalar ve çözümler |
| `screenshots/` | Arayüz ve örnek soru görüntüleri |

## Ekran görüntüleri
![Arayüz](screenshots/1_arayuz.png)
![Belgede olan soru](screenshots/2_belgede_olan.png)
![Belgede olmayan soru](screenshots/3_belgede_olmayan.png)

## Belge kaynakları ve lisansı
| Belge | Kaynak | Lisans |
|---|---|---|
| `belgeler/kulup_yonetmeligi.pdf` (3 sayfa) | Bu ödev için yapay zekâ yardımıyla yazılmış özgün, kurgusal metin | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| `belgeler/gozlem_ve_ekipman_rehberi.pdf` (2 sayfa) | Bu ödev için yapay zekâ yardımıyla yazılmış özgün, kurgusal metin | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |

Belgelerde geçen kulüp gerçek değildir. Belgeler kişisel veri içermez (KVKK).

## Güvenlik
API anahtarı deftere, depoya ve ekran görüntülerine yazılmamıştır; yalnızca `getpass` ile girilir.

## Yapay zekâ kullanım beyanı
- Belgeler, test soruları ve beklenen cevaplar, defter kodu, sistem talimatı ile `README.md` ve `prompts.md` taslakları **Claude (Anthropic)** yardımıyla üretilmiştir.
- Asistan çalışırken cevap üretmek ve embedding için **Google Gemini API** kullanır.
- Defteri Google Colab'da ben çalıştırdım, cevapları belgelerle karşılaştırarak kontrol ettim ve sonuçları değerlendirdim.

## Sınırlılıklar
- Model yanlış veya eksik cevap verebilir; önemli bilgiler kaynak belgeden doğrulanmalıdır.
- Taranmış (görüntü tabanlı) PDF'ler için OCR yapılmaz.
- Ücretsiz API katmanının istek sınırları vardır.
