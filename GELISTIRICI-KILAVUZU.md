# 🛠️ Houston — Geliştirici Kılavuzu

> Bu belge `houston-alive` projesinin geliştirici kılavuzudur. Bileşenlerin mimarisi, dışa açık API, yapılandırma ve özelleştirme ipuçlarını içerir. Son kullanıcı kılavuzu için [`KULLANIM-KILAVUZU.md`](./KULLANIM-KILAVUZU.md) dosyasına bakın.

---

## 1. Mimari Genel Bakış

Proje üç ana dosyadan oluşur:

| Dosya | Boyut | Rol |
|-------|-------|-----|
| `HoustonGate.astro` | ~3 KB | Her sayfada render edilen ince kapı. Çerez üzerinden `hideHouston` kararı alır; `houston-core.js`'ı koşullu olarak import eder. |
| `Houston.astro` | — | Houston kabuğu (DOM): FAB, sohbet paneli, form, canlı önizleme alanı ve tüm CSS/animasyon stilleri. |
| `houston-core.js` | ~80 KB | Çalışma zamanı mantığı. `initHouston()` ve `recallHouston()` dışa açılır; Pagefind, small-talk, Perplexity, karakter animasyonlarını içerir. |

### Akış Şeması

```
Sayfa yüklemesi
   ↓
HoustonGate render edilir (sunucu taraflı hideHouston çerezi okunur)
   ├─ hideHouston=true  → Sadece geri çağırma sekmesi görünür; core JS YÜKLENMEZ
   └─ hideHouston=false → Houston shell render edilir; houston-core.js import edilir
                              ↓
                        initHouston({ baseUrl, isDev })
                              ↓
                     haBoot() → olay dinleyicileri bağlanır
                              ↓
                     Kullanıcı FAB'a tıklar → haIntro() (ilk kez) / panel açılır
                              ↓
                     Soru girilir → ask(question)
                              ├─ small-talk eşleşirse → cevap verilir, sekme açılmaz
                              └─ teknikse → Pagefind arama → Perplexity URL → yeni sekme
```

---

## 2. Dışa Açık API

`houston-core.js` modülü iki dışa açık fonksiyon verir:

### `initHouston(opts)`

Houston'u başlatır. `HoustonGate.astro` tarafından çağırılır.

```js
import { initHouston } from './houston-core.js';

initHouston({
  baseUrl: '/',          // Pagefind dizininin temel URL'i
  isDev: false,          // Geliştirme modu bayrağı
});
```

Parametreler:
- `baseUrl` (string): Pagefind index dizininin URL'i. Varsayılan `/`.
- `isDev` (boolean): `astro dev` sırasında Pagefind indeksinin olmadığını belirtir.

İkinci bir `initHouston()` çağrısında zaten başlatılmışsa `__applyHiddenFn()` çağrılarak gizlilik durumu yeniden uygulanır.

### `recallHouston()`

Kullanıcının "geriye çağırma" (radio) sekmesine tıkladığında Houston'u geri getirir. Gizlilik bayrağını temizler, paneli açar ve selam verir.

```js
import { recallHouston } from './houston-core.js';

recallHouston();

## 3. Sayfaya Entegrasyon (Astro)

Her sayfada (layout'ta) `HoustonGate` bileşenini ekleyin:

```astro
---
import HoustonGate from '../components/HoustonGate.astro';
---

<html>
  <body>
    {/* İçerik buraya */}
    <HoustonGate />
  </body>
</html>
```

### Gizleme / Gösterme (Sunucu Tarafı)

`HoustonGate` render edilirken `Astro.cookies.get('hideHouston')` okunur:

- `hideHouston=true` → `data-ha-hidden="true"` yazılır, core JS import edilmez, sadece radio sekmesi görünür.
- `hideHouston=false` (varsayılan) → Houston normal görünür, core JS import edilir.

İstemci tarafında gizleme/de-gizleme `localStorage` ve `hideHouston` çerezi ile yönetilir.

### SPA Sayfa Geçişleri

`astro:page-load` ve `astro:after-swap` olayları üzerinden `haApplyHidden()` her navigasyonda tekrar uygulanır. Bu sayede route değişikliklerinde gizli kalma durumu korunur.


## 4. Yapılandırma Sabitleri

`houston-core.js` içinde aşağıdaki sabitler bulunur. Davranışı değiştirmek isterseniz buradan düzenleyin:

| Sabit | Değer | Açıklama |
|-------|-------|----------|
| `PERPLEXITY_NEW` | `https://www.perplexity.ai/search/new?q=` | AI cevabı açılacak URL şablonu. |
| `MAX_BODY` | `6000` | Site araması yoksa yedek sayfa içeriği üst sınırı (karakter). |
| `EXCERPT_LEN` | `300` | Canlı önizleme excerpt uzunluğu. |
| `EXCERPT_MAX` | `600` | Tek excerpt tavanı. |
| `PROMPT_BODY_MAX` | `3000` | Perplexity'ye giden gövde tavanı. |
| `URL_MAX` | `8000` | URL uzunluk tavanı (sekme çökmesini engeller). |
| `SEARCH_TOP_N` | `2` | Perplexity'e giden en iyi eşleşen bölüm sayısı. |
| `LIVE_LIMIT` | `5` | Canlı önizlemede gösterilecek sonuç sayısı. |
| `HA_IDLE_GRUMPY` | `60000` | Panel açık, 1 dakika yazı yoksa somurtma. |
| `HA_IDLE_SAD` | `300000` | 5 dakika sonra üzüntü. |
| `HA_IDLE_SLEEP` | `600000` | 10 dakika sonra uyku modu. |
| `HA_SHOCK_LEN` | `50` | Bu uzunlukta soru girilince şok poz. |


## 5. Pagefind Entegrasyonu

Houston, sitenizin Pagefind arama dizinini kullanır.

### Akış

1. `loadPagefind()` → `<base>/pagefind/pagefind.js` dinamik import edilir (`@vite-ignore` ile).
2. `extractCoreTerm(question)` → Kullanıcının sorusundan Türkçe 5N1K ekleri ve durak kelimeler çıkarılır (ör. `MOSFET nedir?` → `MOSFET`).
3. `pf.search(core)` → En iyi `SEARCH_TOP_N` sonuç alınır.
4. `paragraphExcerpt()` → Eşleşen bölümlerin başlık/paragraf bazlı özeti çıkarılır.
5. İçerik `buildPrompt()` ile Perplexity'e gönderilir.

### `extractCoreTerm(fullQuestion)`

`HA_STOPWORDS` kümesiyle filtreler. Türkçe duyarlıdır (`toLocaleLowerCase('tr')`). Eğer tüm kelimeler durak kelimeyse, orijinal soru işareti arındırılmış hali döner (Pagefind boş aramadan korunur).

Örnek durak kelimeler: `ne`, `nedir`, `nasıl`, `neden`, `kim`, `hangi`, `kaç`, `mı/mi/mu/mü`, `lütfen`, `bana`, `ver`, `anlat`, `açıkla`, `öğret`, `göster`, `söyle`, `işe`, `yarar`, `bu`, `şu`, `o`, `ve`, `ile`, `da`, `de`, `ki`, `bir` vb.


## 6. Fuzzy Small-Talk Motoru

Kütüphanesiz, vanilla JS bir eşleştirme motorudur. Aşamalar:

1. **Katman 1 — Alias:** `mrb`, `slm`, `naber`, `tşk`, `bb`, `günaydın` vb. kısa girdiler O(1) eşleşir (`HA_ALIAS` map).
2. **Katman 2 — Jaccard:** Token kümeleri arasında Jaccard benzerliği ≥ 0.5 olan intent bulunur.
3. **Katman 3 — Levenshtein:** Erken çıkışlı edit mesafesi (eşik 4) ile folded/raw/fonetik/boşluksuz varyantlar karşılaştırılır.

Eşleşme yoksa `null` döner ve akış teknik yola (Pagefind) devam eder.

### `HA_INTENTS` ve `HA_REPLIES`

Her intent bir `id`, `canonical` (kanonik cümle), `replies` (yanıt havuzu) ve `pose` (yüz pozu) içerebilir. Rastgele bir yanıt seçilir.

Örnek intentler: `greeting` (merhaba), `thanks` (teşekkür), `bye` (görüşürüz), `name` (adın ne), `joke` (espri), `help` (yardım) vb.

`HA_FALLBACK` eşleşme yoksa gösterilen tek cümledir.


## 7. Perplexity AI Yönlendirmesi

Teknik sorular için Houston bir Perplexity arama URL'si oluşturur ve `window.open(url, '_blank')` ile yeni sekmede açar (iframe'e izin verilmediği için popup/yeni sekme kullanılır).

### Prompt Yapısı

`buildPrompt(question, title, pageUrl, sourceLabel, body)` şu formatta bir metin üretir:

```
Verilen içeriği ve interneti kullanarak, aşağıdaki soruya en doğru şekilde cevap ver.
Bu bir elektronik eğitim platformudur.;
interneti kullan ama doğrulamadığın bilgiyi uydurma; Mümkünse kaynağa atıf yap

Soru: <kullanıcının sorusu>

<Pagefind excerpt veya sayfa içeriği>
```

Popup engellense bile `pushLinkMsg(url)` ile sohbette tıklanabilir yedek bağlantı kalır.


## 8. Karakter Animasyonları ve Pozlar

### Pozlar (`HA_POSES`)

| Poz | [Göz Sol, Ağız, Göz Sağ] |
|-----|---------------------------|
| `default` | `circle`, `half-up`, `circle` |
| `happy` | `half-down`, `half-up`, `half-down` |
| `wink` | `circle`, `half-up`, `bar` |
| `shocked` | `circle-stroke`, `bar`, `circle-stroke` |
| `sad` | `circle`, `half-down-bottom`, `circle` |
| `grumpy` | `half-up`, `half-up-bottom`, `half-up` |
| `cry` | `half-up`, `half-up-bottom`, `half-up` |
| `sleep` | `bar`, `bar`, `bar` |
| `love` | `heart`, `half-up`, `heart` |

`haSetPose(name)` ile poz değiştirilir.

### Animasyon Fonksiyonları

| Fonksiyon | Açıklama |
|-----------|----------|
| `haSetActive(active)` | Panel açıkken takip ve göz kırpma döngüsünü başlatır/durdurur. |
| `haOnPointerMove(e)` | İmlece göre yüz bakış açısı (`--x`, `--y`, `--deg`) güncellenir. |
| `haBlinkLoop()` | Rastgele aralıklarla göz kırpma. `grumpy` pozunda 3 kat daha az sıklıkta. |
| `haTalk()` / `haStopTalk()` | Yanıt beklenirken ağız konuşma animasyonu. |
| `haSleep()` | Gözler kapanır (`sleep` poz), takip durur, zzz görünür. |
| `haWake()` | Kademeli uyanma ( önce sağ göz, sonra sol göz, sonra mutlu hâl). |
| `haTypeText(role, text)` | Kelime kelime fade-in yazım effekti. |
| `haWriteBubble(text, opts)` | Konuşma balonunda kelime kelime yazım; `«...»` glitch efektleri, `Geçmişim` → yavaş üzgün, `Her` → mutlu, `...` → 3 sn duraklama. |
| `haTriggerBark()` | Seyrek "Operatör" balonu (30–45 dk, %30 ihtimal). |
| `haIntro()` | İlk tıklamada özel karşılaşma sahnesi (uyanma, tarama, balon selamı). |
| `haSulk()` | Kapat (X) basınca küser, ağlar, kayar; geri çağırma sekmesi çıkar. |
| `haRecall()` | Geri çağırma: Houston geri döner, "Houston, bir problemimiz var" der. |

### Durum Bayrakları

- `haTracking` — İmleç takibi aktif mi (panel açık).
- `haSleeping` — Houston uyuyor mu.
- `haSulking` — Küskün mü.
- `haPerforming` — Intro/recall sahnesi sürüyor mu.
- `haBarkAlive` — Balon okunurken canlı animasyon mu.
- `haIntroRunning` — Intro sahnesi aktif mi.


## 9. Olaylar (Custom Events)

| Olay | Ne Zaman Tetiklenir | Dinleyici |
|------|---------------------|-----------|
| `ha:hidden` | Houston kapatıldığında / gizlendiğinde | `HoustonGate` çerezi `true` yapar, radio sekmesini gösterir. |
| `astro:page-load` | Astro sayfa yüklemesinde | `haApplyHidden()` çağrılır. |
| `astro:after-swap` | Astro SPA navigasyonunda | `haApplyHidden()` çağrılır. |

Özel olay örneği:

```js
document.addEventListener('ha:hidden', () => {
  console.log('Houston gizlendi');
});
```

## 10. Özelleştirmeler

### Yeni Small-Talk Niyeti Eklemek

`HA_INTENTS` dizisine yeni bir girdi ekleyin:

```js
const HA_INTENTS = [
  // ... mevcut intentler
  { id: 'merhaba', canonical: 'merhaba', replies: ['Merhaba Operatör!', 'Selam! Ne yapabilirim?'], pose: 'happy' },
  { id: 'yardim', canonical: 'yardım et', replies: ['Size nasıl yardımcı olabilirim?'], pose: 'default' },
];
```

### Yeni Perplexity Endpointi

`PERPLEXITY_NEW` sabitini değiştirin:

```js
const PERPLEXITY_NEW = 'https://api.example.com/ai?prompt=';
```

### Görünümü Değiştirmek

Tüm stiller `Houston.astro`'ndaki `<style>` bloğunda tanımlanmıştır. CSS değişkenleri (`--sl-color-*`) Starlight tema renklerini kullanır.

## 11. Geliştirme ve Test

### Yerel Çalıştırma

```bash
# Bağımlılıkları yükle
npm install

# Geliştirme sunucusu
npm run dev

# Production build
npm run build

# Önizleme
npm run preview
```

> **Not:** `astro dev` sırasında Pagefind dizini bulunamayabilir (`loadPagefind()` `null` döner). Canlı arama ve teknik sorgu akışı production build'te (`npm run build`) test edilmelidir.

### Konsol'dan Test Etmek

Aşağıdaki fonksiyonlar `window`'a eklenmiştir, tarayıcı konsolundan doğrudan çağrılabilir:

```js
window.haTriggerBark();   // Rastgele Operatör balonunu tetikler
window.haIntro();         // İlk karşılaşma sahnesini tekrar çalıştırır
window.haResetIntro();    // Intro bayrağını sıfırlar ve sayfayı yeniler
```

## 12. Hata Ayıklama (Troubleshooting)

| Soru / Sorun | Olası Neden | Çözüm |
|-------------|------------|-------|
| Houston görünmüyor | `hideHouston=true` çerez/localStorage | Sağ altaki sekmeye tıklayın veya çerezi temizleyin. |
| `houston-core.js` yüklenemiyor | Dosya yolu yanlış | `HoustonGate.astro`'ndaki import yolunu kontrol edin. |
| Pagefind arama çalışmıyor | `astro dev'de indeks yok` | Production build ile test edin. |
| Perplexity sekmesi açılmıyor | Popup engelleyici | Sohbetteki "Perplexity'de aç" bağlantısını kullanın. |
| FOUG (flaş) görünüyor | Sunucu çerezi okunamıyor | Statik build sırasında cookie erişimi yoktur; bu normaldir. |
| Karakter hareket etmiyor | `prefers-reduced-motion: reduce` | Hareket azaltma tercihi açıkken animasyonlar devre dışı kalır. |

## 13. Lisans

MIT Lisansı. Ayrıntılar için `LICENSE` dosyasına bakın.

---

Geliştirmelerde başarılar! 🚀 Operatör sizi bekliyor.

```
