# Fonetik Çevirici (TR ⇄ Grek)

Türkçe ve Grek alfabesi arasında kural tabanlı çift yönlü fonetik transliterasyon gerçekleştiren, harici bağımlılık gerektirmeyen masaüstü uygulaması.

## Özellikler

- **Çift Yönlü ve Gerçek Zamanlı Dönüşüm:** Klavye girişi (`<KeyRelease>`) ile anlık olarak Türkçe'den Grek alfabesine (`tr_to_el`) ve Grek alfabesinden Türkçe'ye (`el_to_tr`) dönüşüm yapar.
- **Bağlamsal Fonetik Kurallar:**
  - Bileşik ünsüz ve ünlü gruplarının öncelikli eşlenmesi (`nd` → `νντ`, `nt` → `νθ`, `b` → `μπ`, `d` → `ντ`, `c` → `τζ`, `ç` → `τσ`, `u` → `ου`).
  - Diftong ve yarı-ünlü ayrımı (`va` → `υα`, `ev/ef` → `ευ`, `av/af` → `αυ`, ünlü komşuluğundaki `ι` ↔ `y`).
  - Ünlü çevresine göre `γ` karakterinin `g` veya `ğ` olarak çözümlenmesi.
  - Kelime sonundaki standart sigma (`σ`) karakterinin final sigma (`ς`) formuna otomatik dönüşümü.
- **Yön Değiştirme ve Pano Entegrasyonu:** Tek tıkla çeviri yönünü tersine çevirerek mevcut çıktıyı girdi alanına aktarır ve sonucu sistem panosuna kopyalar.
- **Karanlık Tema (Dark Mode) Arayüz:** Yüksek kontrastlı, yeniden boyutlandırılabilir `tkinter` masaüstü penceresi.

## Gereksinimler

- Python 3.x
- Standart Python kütüphaneleri (`re`, `tkinter` — ek paket kurulumu gerektirmez)

> **Not:** Bazı Linux dağıtımlarında `tkinter` ayrı bir sistem paketi olarak kurulur (`sudo apt install python3-tk`). Windows ve macOS kurulumlarında varsayılan olarak gelir.

## Kurulum ve Çalıştırma

1. Proje deposunu yerel ortamınıza klonlayın veya kaynak dosyasını (`phonetic.py`) bilgisayarınıza kaydedin:

```bash
git clone https://github.com/serkenk/phonetic-transliteration-tr-gr.git
```

2. Uygulamayı başlatın:

```bash
python phonetic.py
```

## Kullanım

1. Üst çubuktan aktif çeviri yönünü doğrulayın (**Türkçe → Grek Alfabesi** veya **Grek Alfabesi → Türkçe**).
2. **GİRDİ** alanına metin yazın veya yapıştırın; dönüştürülmüş metin **SONUÇ** alanında anlık olarak görünür.
3. Mevcut çıktıyı girdi olarak kullanıp ters yönde çeviri yapmak için **⇄ Değiştir** butonuna tıklayın.
4. Üretilen metni sistem panosuna aktarmak için **Metni Kopyala** butonunu kullanın.

## Mimari Yapı

| Bileşen                  | Tür       | Sorumluluk                                                                                                                                     |
| :----------------------- | :-------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| `tr_to_greek(text: str)` | Fonksiyon | Türkçe metni düzenli ifadeler (`re.sub`) ve karakter eşleme tabloları kullanarak fonetik Grek karşılığına dönüştürür.                          |
| `greek_to_tr(text: str)` | Fonksiyon | Grek metnindeki bileşik sesleri, bağlamsal `γ`/`ι` kurallarını ve tekil harfleri tersine çevirerek Türkçe metin üretir.                        |
| `TransliterationApp`     | Sınıf     | `tkinter` arayüz bileşenlerini, klavye/buton olay dinleyicilerini (`on_text_change`, `swap_modes`, `copy_output`) ve durum yönetimini yürütür. |

## Fonetik Eşleme Kuralları

| Türkçe                     | Grek               | İşlem Önceliği ve Fonetik Mantık                                                                                            |
| :------------------------- | :----------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| `nd` / `nt`                | `νντ` / `νθ`       | `d` (`ντ`) sesi ile çakışmayı önlemek için tekil harflerden önce işlenir.                                                   |
| `va` / `ev, ef` / `av, af` | `υα` / `ευ` / `αυ` | Diftong ve ses benzerliği kuralları kapsamında öncelikli dönüştürülür.                                                      |
| `y`                        | `ι`                | `g` (`γ`) sesiyle karışmaması için yarı-ünlü `ι` karakterine eşlenir; geri dönüşümde ünlü komşuluğuna göre tekrar `y` olur. |
| `b` / `d`                  | `μπ` / `ντ`        | Modern Grek fonetiğindeki ötümlü patlamalı karşılıklar.                                                                     |
| `c` / `ç`                  | `τζ` / `τσ`        | Birleşik sürtünmeli ses eşlemeleri.                                                                                         |
| `g` / `ğ`                  | `γ`                | Geri dönüşümde ince ünlüler (`υ, ε, ι, ω`) önünde `g`, `α`/`η` arasında `ğ` olarak ayrıştırılır.                            |
| `u` / `ü`                  | `ου` / `υ`         | Yuvarlak ünlü ayrımı.                                                                                                       |
| `s` / `ş`                  | `σ` / `ς`          | Kelime sonundaki standart `σ` karakteri otomatik olarak final sigma (`ς`) formuna çevrilir.                                 |
| `ı` / `i`                  | `η` / `ι`          | Düz ünlü ayrımı.                                                                                                            |
| `o` / `ö`                  | `ο` / `ω`          | Orta-geniş ünlü ayrımı.                                                                                                     |

## Sınırlamalar

- Dönüşüm kuralları Modern Grek telaffuz temelli fonetik yakınlığa dayanır; tarihsel Antik Grek ortografisi veya aksan işaretleri (tonos/spiritus) üretmez.
- Birebir tersine çevrimlerde (`TR → Grek → TR`), aynı Grek karakterine eşlenen bazı Türkçe harfler (örneğin `j` ve `z` → `ζ`, `v` ve `va` bağlamı) bağlama bağlı olarak farklılaşabilir.
