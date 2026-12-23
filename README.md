# roze's world — Dijital Sirk

> Bir bilgisayarın içinde kurulmuş, sabaha kadar ışıkları sönmeyen küçük bir sirk.

**roze's world**, Rozerin Aktaş'ın kişisel web sitesi. Site ziyaretçiyi bir sirk çadırının önüne getirir. Ziyaretçi aşağı kaydırdıkça çadıra yaklaşır, kapıdan içeri girer ve sahnede sırayla hakkımdaki bilgileri, projelerimi, fotoğraflarımı ve yazılarımı görür. Site Türkçe ve İngilizce iki dilde, her sayfası ayrı bir HTML dosyası olarak hazırlandı.

---

## İlham

Çıkış noktası "dijital sirk" fikriydi: parlak, oyuncak gibi, biraz da tekinsiz bir eğlence dünyası. Bu atmosferi en çok **The Amazing Digital Circus**'ta sevdim ve sitenin ruh hâlini oradan aldım. Sitedeki bütün çizimler, karakterler ve sahneler projeye özel olarak tasarlandı.

Bunun yanında şu kaynaklardan beslendim:

- **Klasik sirk afişleri:** kalın serifli başlıklar, ampullü marki yazılar, kırmızı-krem çadır şeritleri.
- **Lunapark ve panayır objeleri:** gişe ve bilet, güç ölçer kuleleri, hokkabaz topları, cambaz ipi.
- **Eski oyun ekranları:** karakter seçme ekranı, pikselli yazılar, tarama çizgileri ve 8-bit sesler.
- **Gün batımı ışığı:** mordan pembeye, oradan turuncuya akan gökyüzü.

## Tasarım dili

**Hareket.** Site "çizgi film gibi akan bir 2D" olarak düşünüldü. Düz renkli sticker görünümü yerine her yerde renk geçişleri, ışık, gölge ve yumuşak, kesintisiz hareket var. Animasyonlar sakin ve akışkan tutuldu. Hiçbir şey birden sıçramıyor.

**Renkler**

| Kullanım | Renk |
|---|---|
| Gökyüzü geçişi | `#0E0726 → #2A0D57 → #6A1B7A → #C6306E → #FF8A3D → #FFC66B` |
| Çadır kırmızısı | `#FF5A66 → #A3122A` |
| Altın ve ışık | `#FFC24B`, `#FFE7A3` |
| Gece moru (karo, zemin) | `#1A0B33`, `#140629` |
| Soğuk vurgu | `#7FE7FF` |

**Tipografi.** Her yazı tipinin sitede tek bir görevi var:

| Yazı tipi | Nerede |
|---|---|
| Alfa Slab One | Girişteki büyük isim (bordo boya lekeleriyle) |
| Abril Fatface | Bölüm başlıkları |
| Bungee | Küçük etiketler ve tabelalar |
| Pixelify Sans + VT323 | Projeler bölümü (oyun ekranı hissi) |
| Lora | Blog yazılarının metni |
| Monoton | Neon tabelalar |
| Mrs Saint Delafield | Footer'daki imza |
| Space Grotesk | Gövde metni |

**Tekrar eden motifler.** Bütün sayfalarda şu öğeler var:

- Ufku hafif kavisli, dünya gibi görünen karo zemin
- Sallanan spot ışıkları
- Düzensiz yanıp sönen ampuller
- Elle sarı kalemle çizilmiş çerçeveler
- Yıldız biçimli fare imleci
- Siteyi gezen maskot. Maskot ekranda dolaşır, imleç dokununca kaçar, menüdeki yazıları yiyip geri tükürür.

## Sayfalar

| Sayfa | Mekân | Öne çıkan etkileşim |
|---|---|---|
| Anasayfa | Çadırın önü ve içi | Kaydırdıkça çadır ortalanır, kapıya yaklaşılır ve içeri girilir |
| Hakkımda | Sahnedeki sanatçı | Süslü çerçeveli vesikalık. Eğitimde ipte yürüyen bir cambaz, yeteneklerde güç ölçer kuleleri, ilgi alanlarında hokkabaz topları |
| Projeler | Karo zeminli sahne | Araba seçme ekranı gibi dönen podyum, oyun paneli, 8-bit sesler, detay penceresi |
| Galeri | Karo duvar | Baklava karolar, ortadakileri büyüten "camgöz" etkisi, süzülen parıltılar. Tıklanan karo havaya kalkıp büyür |
| Blog | Pano | Bantla asılmış, rüzgârda dalgalanan afişler, bilet şeklinde kategori filtreleri. Yazılarda yanan fitil biçiminde okuma çubuğu |
| İletişim | Gişe | Bilet şeklinde form: gönderilince "GÖNDERİLDİ" damgası vurulur, koçan kopar. Ampullü çerçevede harita, neon tabelalar |

## Teknik

- **Kod:** Saf HTML, CSS ve JavaScript. Harici bir kütüphane ya da derleme aracı yok.
- **Diller:** Türkçe sayfalar `tr/`, İngilizce sayfalar `en/` klasöründe, dosya adları aynı. Kökteki `index.html` ziyaretçiyi tarayıcısının diline göre yönlendirir.
- **Görseller:** Çizimlerin çoğu (çadır, zemin, çerçeveler) kodun içine SVG olarak yazıldı. Fotoğraflar WebP formatında.
- **Kurulum gerekmez:** Klasörü indirip `index.html`'e çift tıklamak yeterli. Fontlar da proje içinde, yani internet olmadan da çalışır. Sadece iletişim formunun gönderimi ve harita internet ister.
- **Ekran uyumu:** Telefonda, tablette ve masaüstünde çalışır. Telefonda ağır efektler sadeleşir, menü perde gibi açılır.
- **Erişilebilirlik:** Site klavyeyle gezilebilir. Görünür odak çerçeveleri, "İçeriğe geç" bağlantısı ve açıklayıcı alt metinler var. Sistem ayarlarında "hareketi azalt" seçiliyse animasyonlar durur.

```
index.html        → dil yönlendirmesi
tr/  en/          → sayfalar (index, about, projects, gallery, blog, blog-1..3, contact)
assets/css/       → stiller
assets/js/        → etkileşimler ve veri listeleri
assets/fonts/     → yerel yazı tipleri
assets/img/       → görseller, maskot, logo, imleç
```

## Süreç

Tasarım önce ekran ekran önizleme olarak çizildi ve her sayfa onaylandıktan sonra koda aktarıldı. Bu süreçte yapay zekâ araçlarıyla (Claude ve Claude Code) birlikte çalıştım. Tasarım kararları ve son denetim **Impeccable** skill'i ile yapıldı. Denetim raporu `impeccable-raporu.md` dosyasında.

Site, bir dersin vize projesi olarak hazırlandı.

## Yazı tipleri

Bütün yazı tipleri Google Fonts'tan alındı ve SIL Open Font License ile ücretsiz kullanılabiliyor: Alfa Slab One, Abril Fatface, Bungee, Pixelify Sans, VT323, Lora, Monoton, Mrs Saint Delafield, Space Grotesk.

---

© 2026 roze's world
