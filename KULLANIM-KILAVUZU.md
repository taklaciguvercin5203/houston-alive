# 🚀 Houston — Kullanım Kılavuzu

> Bu belge, `houston-alive` projesine entegre edilen **Houston yapay zeka asistanı** karakterinin son kullanıcı kılavuzudur. Geliştirici notları için [`GELISTIRICI-KILAVUZU.md`](./GELISTIRICI-KILAVUZU.md) dosyasına bakın.

---

## 1. Houston Nedir?

Houston, sitenize eklenen canlı, uzay-temalı bir yapay zeka asistanı mascotu olduğudur. Statik bir illüstrasyon değildir; şunları yapabilir:

- **Sitenizdeki içeriği arar** (Pagefind altyapısıyla) ve size en alakalı bölümleri gösterir.
- **Soru sorup cevap alırsınız.** Teknik sorular için Perplexity AI aracılığıyla yeni bir sekmede cevap açılır.
- **Gündelik sohbet eder.** Merhaba, nasılsın, teşekkür ederim gibi cümlelere kütüphanesiz bir "small-talk" motoruyla yanıt verir.
- **Canlı yüz ifadelere sahiptir.** İmcinizi takip eder, göz kırpar, şaşırır, üşener, uyur ve "küser" (sulking).
- **Sekme kapalıyken sizi arar.** 30–45 dakikada bir rastgele bir "Operatör" mesajı balonunda görünür (easter egg).

---

## 2. İlk Kullanım

Sayfayı açtığınızda sağ alt köşede parlayan bir **Houston butonu (FAB)** görürsünüz.

1. Butona **tıklayın** → Sohbet paneli açılır ve Houston size selam verir.
2. Alttaaki metin kutusuna sorunuzu yazın (ör. `MOSFET nedir?`, `Direnç nasıl çalışır?`).
3. **Enter** tuşuna basın veya **Gönder** butonuna tıklayın.
4. Houston, önce sitenizin içeriğinde arama yapar; bulamazsa sorunuzu Perplexity AI'ye yönlendirir ve yeni bir sekmede cevabı açar.
5. Cevap linki sohbet penceresinde de kalır ("Yanıtın hazır, Operatör — Perplexity'de aç").

> 💡 **İpucu:** Yazarken (en az 2 karakterden sonra) Houston sitenizdeki eşleşen bölümleri canlı bir liste olarak gösterir. Tıklayarak doğrudan o sayfaya gidebilirsiniz.

---

## 3. Sohbet Paneli Kontrolleri

| Öğe | Ne İşe Yarar |
|-----|--------------|
| **Houston FAB** (sol alt köşedeki canlı yüz) | Paneli açar/kapatır. İmcinizi takip eder. |
| **Paneli Küçült** (—) | Paneli gizler, Houston sakin durur (küskün olmaz). |
| **Paneli Kapat** (X) | Houston küser, gözler yaşar, kayar; sağ altta "geriye çağır" sekmesi çıkar. |
| **Escape (Esc)** | Paneli kapatır. |
| **Metin kutusu** | Sorunuzu girin. `Shift + Enter` yeni satır, `Enter` gönderir. |
| **Canlı eşleşme listesi** | Yazarken görünen site içi arama sonuçları; tıklayınca ilgili sayfa açılır. |

---

## 4. Houston'u Gizlemek ve Geri Çağırmak

Houston'u istemediğinizde paneli **Kapat (X)** tuşuna basın. Houston:

1. "cry" (ağlayan) pozuna geçer,
2. ~2.5 saniye sonra kaybolur,
3. Sağ alt köşede bir **geriye çağırma (radio) sekmesi** çıkar.

Bu sekmeye tıkladığınızda Houston geri döner ve sohbet paneli tekrar açılır.

> **Not:** Gizleme tercihi `hideHouston` çerezi ve `localStorage` ile hatırlanır. Sonraki ziyaretlerinizde Houston otomatik olarak gizli gelir; sekmeye tıkladığınızda tekrar yüklenir.

---

## 5. Klavyeden Kısayollar

| Tuş | İşlev |
|-----|-------|
| `Enter` | Yazdığınız soruyu gönderir (shift basılı değilse). |
| `Shift + Enter` | Metin kutusunda yeni satır ekler. |
| `Escape` | Açık sohbet panelsini kapatır. |

---

## 6. Gizlilik ve Veriler

- **Sohbet geçmişi kaydedilmez.** Mesajlar yalnızca geçerli oturumda görüntülenir; sayfa yenilendiğinde sıfırlanır.
- **Hiçbir kişisel veri toptatılmaz.**
- Gizleme tercihiniz (`hideHouston`) yalnızca sizin tarayıcınızda çerez ve `localStorage` olarak saklanır.
- Perplexity AI'ye gönderilen sorgu, sitenin başlığı, URL'si ve eşleşen içerik özetini içerir; yanıt doğrudan sizin tarayıcınızda yeni bir sekmede açılır.

---

## 7. Sık Sorulan Sorular

**S: Houston yanıt vermiyor, ne yapmalıyım?**
C: İlk önce butona tıkladığınızdan emin olun (ilk tıklamada "intro" sahnesi çalışır, biraz zaman alabilir). Eğer Houston gizliyse sağ altaki sekmeye tıklayın. İnternet bağlantınızı ve tarayıcı konsolunda hata olup olmadığını kontrol edin.

**S: "Bunu anlayamadım..." mesajı geldi.**
C: Girdiğiniz cümle small-talk veri setinde yok ve Pagefind'te eşleşen bir içerik bulunamadıysa Houston bu mesajı verir. Sorguyu farklı kelimelerle tekrar deneyin veya teknik bir terim girin.

**S: Canlı eşleşme listesi çıkmıyor.**
C: Geliştirme ortamında (`astro dev`) Pagefind dizini olmayabilir; bu normaldir. Production build'de çalışmalıdır.

**S: Houston'u nasıl tamamen kaldırırım?**
C: Paneli Kapat (X) tuşuna basın ve çerez/localStorage üzerinden gizlemeyi etkinleştirin. Geliştirici olarak, `HoustonGate.astro`'ndan `Houston` importunu kaldırarak bileşeni sayfadan çıkartabilirsiniz.

---

İyi kullanımlar! 🚀
