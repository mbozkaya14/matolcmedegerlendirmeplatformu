# İlkokul Matematik Ölçme-Değerlendirme Platformu

İlkokul matematik öğretmenlerinin sınıf düzeyi, konu ve zorluğa göre 10 soruluk değerlendirmeler hazırlayabildiği web tabanlı bir prototip. Soru bankası, değerlendirme oluşturucu ve yapay zekâ destekli benzer soru üretici tek sayfada yer alır.

**Hedef kullanıcı:** Öğrencilerinin öğrenme durumunu düzenli olarak takip etmek isteyen ilkokul matematik öğretmenleri.

**Çözülen problem:** Öğretmenler, sınıf düzeyine ve konuya uygun zorlukta soru hazırlamak istediğinde seviyeyi doğru ayarlamakta zorlanıyor. Bu yüzden ya çok kolay ya da çok zor sorular yazıyor veya eski soruları olduğu gibi kullanıyor.

## Özellikler

- **Değerlendirme oluşturma:** Sınıf (1–4) ve konular seçilir. Kolay-orta-zor dağılımını sistem önerir (3-4-3; 1. sınıfta 4-4-2) ya da öğretmen elle ayarlar.
- **Soru havuzu:** Öğretmen kendi sorularını ekler. Her sorudan daha kolay, benzer veya daha zor bir varyasyon üretilebilir.
- **Onay/ret döngüsü:** Yapay zekânın ürettiği soru onaylanırsa havuza eklenir. Reddedilirse gerekçesi kaydedilir (fazla kolay, fazla zor, kapsam dışı, işlem hatası, anlatım belirsiz) ve sonraki üretimlere geri bildirim olarak gönderilir.
- **A4 PDF çıktısı:** 10 sorunun tamamı onaylanınca indirilebilir. İsteğe bağlı olarak cevap anahtarı sayfası eklenir.
- **Başarı ölçütleri:**
  - Büyüme: haftalık oluşturulup indirilen PDF sayısı
  - Kalite: (onaylanan soru ÷ toplam üretilen soru) × 100

## Çalıştırma

Proje tek bir `index.html` dosyasından oluşur; kurulum gerekmez.

- Dosyayı tarayıcıda açın ya da GitHub Pages ile yayınlayın (*Settings → Pages → Deploy from a branch*).
- PDF çıktısı için [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) CDN üzerinden yüklenir; internet bağlantısı gerekir.

### Claude dışında çalıştırırken

Prototip ilk olarak Claude artifact'ı olarak yayınlandı. Yapay zekâ ile soru üretimi ve hesaba bağlı kayıt, Claude'un sayfaya sağladığı yetenekleri kullanır. Sayfa GitHub Pages'te veya yerelde açıldığında:

| Özellik | Claude içinde | GitHub Pages / yerel |
|---|---|---|
| Soru havuzu, değerlendirme, ölçütler | Çalışır | Çalışır |
| PDF indirme | Çalışır | Çalışır |
| Kayıt | Öğretmenin hesabında | Tarayıcının `localStorage` alanında |
| Yapay zekâ ile soru üretimi | Çalışır | Kapalı; yalnızca havuzdaki sorular kullanılır |

Bağımsız sürümde yapay zekâyı açmak için `generate()` fonksiyonundaki `sample(...)` çağrısının bir sunucu uç noktasıyla (ör. Claude API'ye istek atan küçük bir backend) değiştirilmesi gerekir. API anahtarı tarayıcı koduna yazılmamalıdır.

## Notlar

- Tema adları Türkiye Yüzyılı Maarif Modeli (2024) İlkokul Matematik öğretim programından alınmıştır ([tymm.meb.gov.tr](https://tymm.meb.gov.tr/ogretim-programlari/ilkokul-matematik-dersi/4)). Temaların altındaki konu başlıkları ve sınıf düzeyi sayı aralıkları öneri niteliğindedir; programla karşılaştırılarak güncellenmelidir.
- Uygulama, 3. sınıf için 15 örnek soruyla açılır.
- Çoktan seçmeli sorular 1–3. sınıflarda 3, 4. sınıfta 4 seçeneklidir.

## Yol haritası

- Öğretim programı PDF'ini yapay zekâya kaynak olarak vererek kapsam kontrolünü güçlendirmek
- Görsel/şekil içeren soru desteği
- Toplu soru içe aktarma (CSV)
- Öğrenci sonuçlarını girip konu bazlı takip
