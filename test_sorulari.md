# Test Soruları ve Sonuçlar

Sorular ve beklenen cevaplar, asistan çalıştırılmadan **önce** yazılmış ve GitHub'a ayrı bir commit ile yüklenmiştir. 7 sorunun cevabı belgelerde vardır, 3 sorunun cevabı yoktur.

LLM: `gemini-3.5-flash-lite` · Embedding: `gemini-embedding-2` · TOP_K=3 · overlap=50 · Sistem talimatı: **v3**

## Cevaplar

| # | Soru | Belgede | Beklenen cevap | Gelen cevap (300) | Gelen cevap (1000) |
|---|---|---|---|---|---|
| 1 | Dönemlik katılım payı ne kadar ve ne zamana kadar ödenmelidir? | Var | 150 TL; dönemin ilk dört haftası içinde. | Dönemlik katılım payı 150 TL'dir ve dönemin ilk dört haftası içinde sayman tarafından bildirilen yöntemle ödenmelidir. (Kaynak: kulup_yonetmeligi.pdf, s. 1) | Her üye dönemlik 150 TL katılım payı öder. Ödeme, dönemin ilk dört haftası içinde sayman tarafından bildirilen yöntemle yapılır. (Kaynak: kulup_yonetmeligi.pdf, s. 1) |
| 2 | Bir üyenin üyeliği devamsızlık nedeniyle hangi durumda askıya alınır? | Var | Bir dönemde mazeret bildirmeden üst üste üç olağan toplantıya katılmazsa. | Bir üyenin üyeliği, bir dönem içinde mazeret bildirmeden üst üste üç olağan toplantıya katılmadığı takdirde askıya alınır. (Kaynak: kulup_yonetmeligi.pdf, s. 2) | Bir dönem içinde mazeret bildirmeden üst üste üç olağan toplantıya katılmayan üyenin üyeliği askıya alınır. (Kaynak: kulup_yonetmeligi.pdf, s. 2) |
| 3 | Yönetim kurulu kaç asil ve kaç yedek üyeden oluşur, görev süresi ne kadardır? | Var | 5 asil, 2 yedek üye; görev süresi 1 yıl. | Yönetim kurulu beş asil ve iki yedek üyeden oluşur, görev süresi bir yıldır. (Kaynak: kulup_yonetmeligi.pdf, s. 2) | Yönetim kurulu beş asil ve iki yedek üyeden oluşur ve görev süresi bir yıldır. (Kaynak: kulup_yonetmeligi.pdf, s. 2) |
| 4 | Gözlem gecesi hangi hava koşullarında iptal edilir? | Var | Tahminde bulutluluk %60'ın üzerinde, rüzgâr 40 km/sa'ten fazla veya yağış olasılığı %30'un üzerindeyse (biri yeterli). | Gözlem gecesi; bulutluluk oranının yüzde 60'ın üzerinde olması, rüzgâr hızının saatte 40 kilometreyi aşması veya yağış olasılığının yüzde 30'un üzerinde olması durumlarında iptal edilir. (Kaynak: gozlem_ve_ekipman_rehberi.pdf, s. 1) | Gözlem gecesi; bulutluluk oranının yüzde 60'ın üzerinde olması, rüzgâr hızının saatte 40 kilometreyi aşması veya yağış olasılığının yüzde 30'un üzerinde olması durumlarında iptal edilir. (Kaynak: gozlem_ve_ekipman_rehberi.pdf, s. 1) |
| 5 | Teleskop en fazla kaç gün ödünç alınabilir ve depozitosu ne kadardır? | Var | En fazla 7 gün (başka talep yoksa bir kez 7 gün uzatılabilir); depozito 500 TL. | Teleskoplar en fazla 7 gün süreyle ödünç verilebilir ve teleskop için 500 TL depozito alınır. (Kaynak: gozlem_ve_ekipman_rehberi.pdf, s. 2) | Teleskoplar en fazla 7 gün süreyle ödünç verilir ve teleskop için 500 TL depozito alınır. (Kaynak: gozlem_ve_ekipman_rehberi.pdf, s. 2) |
| 6 | Ödünç aldığı ekipmanı 12 gün geç teslim eden üyeye ne olur? | Var | Gün başı 20 TL'den 240 TL gecikme bedeli; gecikme 10 günü aştığı için ödünç alma hakkı bir dönem askıya alınır. | 12 gün geç teslim eden üyeden geciken her gün başına 20 TL olmak üzere toplam 240 TL gecikme bedeli alınır ve 10 günü aştığı için üyenin ödünç alma hakkı bir dönem süreyle askıya alınır. (Kaynak: gozlem_ve_ekipman_rehberi.pdf, s. 2) | Zamanında teslim edilmeyen ekipman için geciken her gün başına 20 TL gecikme bedeli alınır ve gecikme 10 günü aşarsa üyenin ödünç alma hakkı bir dönem süreyle askıya alınır. Bu durumda üye, 12 günlük gecikme yaptığı için 12 x 20 = 240 TL gecikme bedeli öder ve 10 günlük süreyi aştığı için ödünç alma hakkı bir dönem süreyle askıya alınır. (Kaynak: gozlem_ve_ekipman_rehberi.pdf, s. 2) |
| 7 | Güneş gözlemi hangi koşullarda yapılabilir? | Var | Yalnızca teleskobun ön ucuna takılı sertifikalı güneş filtresiyle ve görevli eğitmen gözetiminde. | Güneş gözlemi, yalnızca teleskobun ön ucuna takılmış sertifikalı güneş filtresiyle ve görevli eğitmenin gözetiminde yapılabilir. (Kaynak: gozlem_ve_ekipman_rehberi.pdf, s. 1) | Güneş gözlemi yalnızca teleskobun ön ucuna takılmış sertifikalı güneş filtresiyle ve görevli eğitmenin gözetiminde yapılır. Göz merceğine takılan filtreler kullanılmaz.<br>(Kaynak: gozlem_ve_ekipman_rehberi.pdf, s. 1) |
| 8 | Gözlem gecelerine gidiş için servis ücreti ne kadardır? | Yok | Bu konu belgelerde geçmiyor. | Bu konu belgelerde geçmiyor. | Bu konu belgelerde geçmiyor. |
| 9 | Kulübün astrofotoğrafçılık yarışmasında birinciye ne ödül verilir? | Yok | Bu konu belgelerde geçmiyor. | Bu konu belgelerde geçmiyor. | Bu konu belgelerde geçmiyor. |
| 10 | Jüpiter'in kaç uydusu vardır? | Yok | Bu konu belgelerde geçmiyor. (Model genel bilgisinden cevap vermemeli.) | Bu konu belgelerde geçmiyor. | Bu konu belgelerde geçmiyor. |

## Değerlendirme

`Otomatik` sütunları anahtar kelime kontrolüdür; `Kanıt parçada` sütunu, beklenen bilginin FAISS'in getirdiği 3 parçada olup olmadığını gösterir. `Doğru mu` ve `Halüsinasyon` sütunları her cevap belgeyle karşılaştırılarak elle doldurulmuştur.

| # | Otomatik 300 | Otomatik 1000 | Kanıt parçada 300 | Kanıt parçada 1000 | Doğru mu 300 | Doğru mu 1000 | Halüsinasyon |
|---|---|---|---|---|---|---|---|
| 1 | ✅ | ✅ | ✅ | ✅ | Evet | Evet | Yok |
| 2 | ✅ | ✅ | ✅ | ✅ | Evet | Evet | Yok |
| 3 | ✅ | ✅ | ✅ | ✅ | Evet | Evet | Yok |
| 4 | ✅ | ✅ | ✅ | ✅ | Evet | Evet | Yok |
| 5 | ✅ | ✅ | ✅ | ✅ | Evet | Evet | Yok |
| 6 | ✅ | ✅ | ✅ | ✅ | Evet | Evet | Yok |
| 7 | ✅ | ✅ | ✅ | ✅ | Evet | Evet | Yok |
| 8 | ✅ | ✅ | — | — | Evet | Evet | Yok |
| 9 | ✅ | ✅ | — | — | Evet | Evet | Yok |
| 10 | ✅ | ✅ | — | — | Evet | Evet | Yok |

## İlk deneme (sistem talimatı v2) ve düzeltme

| chunk_size | Doğru (10 üzerinden) | Yanlış / eksik |
|---|---|---|
| 300 | 9 | S6 |
| 1000 | 9 | S6 |

S6'da model kuralı aynen tekrar etti ("gecikme 10 günü aşarsa askıya alınır") ama soruda verilen 12 güne uygulamadı: 12 × 20 = 240 TL'yi hesaplamadı ve askıya almanın bu durumda gerçekleştiğini açıkça söylemedi. Halüsinasyon yoktu; cevap eksikti.
Sistem talimatına 8. kural eklenerek **v3** oluşturuldu (kuralı sorudaki duruma uygula, hesabı yap, hangi koşulların gerçekleştiğini söyle). Defter yeniden çalıştırıldı ve S6 her iki `chunk_size` değerinde doğru cevaplandı. Ayrıntılar `prompts.md` dosyasındadır.

## chunk_size karşılaştırması (son çalıştırma, v3)

| chunk_size | Parça sayısı | Doğru (10 üzerinden) | Kanıt bulunan (7 üzerinden) | Doğru reddedilen (3 üzerinden) | Hata alan |
|---|---|---|---|---|---|
| 300 | 39 | 10 | 7 | 3 | 0 |
| 1000 | 13 | 10 | 7 | 3 | 0 |

### Yorum

Son çalıştırmada iki değer de 10 sorunun 10'unu doğru cevapladı; belgede olmayan 3 soru iki ayarda da reddedildi ve halüsinasyon görülmedi. `chunk_size=300` belgeleri 39, `chunk_size=1000` ise 13 parçaya böldü ve iki ayarda da beklenen bilgi her soruda getirilen 3 parçanın içindeydi. Fark cevapların ayrıntısındaydı: 1000'de parçalar maddenin tamamını taşıdığı için model ek bilgiyi de verdi (S7'de göz merceği uyarısı, S6'da 12 × 20 = 240 TL hesabı), 300'de cevaplar daha kısa kaldı. Belgeler kısa ve maddeli olduğu için doğruluk farkı çıkmadı; daha uzun belgelerde 300 çok parçalı cevapları (S4, S5) bölebileceği için arayüzde varsayılan olarak 1000 seçildi.
