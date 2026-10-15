# ⚡ Vibe Pomodoro & Daily Task Tracker

Modern, ultra şık ve karanlık temalı tek sayfalık Pomodoro zamanlayıcısı ve günlük görev takipçisi mikro-web uygulaması.

---

## 🌟 Proje Açıklaması

**Vibe Pomodoro**, derin odaklanma (*Deep Work / Flow State*) seanslarınızı en üst düzeye çıkarmak için tasarlanmış minimalist ve estetik bir mikro-uygulamadır. Pomodoro tekniği (25dk Odaklanma, 5dk Kısa Mola, 15dk Uzun Mola) ile günlük yapılacaklar listenizi kusursuz bir uyum içinde birleştirir.

Tüm veriler tarayıcınızın `LocalStorage` alanında güvenle saklanır, sunucu bağımlılığı yoktur ve harici ses dosyalarına ihtiyaç duymadan **Web Audio API** ile doğal ses sentezlemesi sunar.

---

## 🚀 Özellikler

- ⏱️ **Pomodoro Zamanlayıcı:**
  - **25 dk** Odaklanma Modu (Elektrik Mavisi Aurası)
  - **5 dk** Kısa Mola Modu (Zümrüt Yeşili Aurası)
  - **15 dk** Uzun Mola Modu (Mor/Lavanta Aurası)
  - SVG tabanlı yumuşak dairesel ilerleme halkası (*Circular Progress Ring*)
  - Dinamik sekme başlığı bildirimi (Kalan süre ve mod gösterimi)
- 📋 **Günlük Görev Takipçisi (Daily Task Tracker):**
  - Görev ekleme, tamamlama, silme ve filtreleme (Tümü / Aktif / Bitenler)
  - **"Buna Odaklan" Özelliği:** Zamanlayıcıyı doğrudan belirli bir göreve bağlayabilme
  - Her göreve ait tamamlanan odak seansı rozeti (🔥 seans sayacı)
  - Tamamlanan tüm görevleri tek tıkla temizleme
- 🔔 **Ses ve Bildirimler:**
  - **Web Audio API** ile sentezlenen dinlendirici akustik zil sesi (Harici MP3 yüklemesi gerektirmez, CORS hatası vermez)
  - Şık cam efektli (*Glassmorphic*) Toast bildirim sistemi
  - Ses açma / kapama ve anlık zil deneme özelliği
- 📊 **Verimlilik İstatistikleri:**
  - Tamamlanan Pomodoro seans sayısı
  - Toplam derin odaklanma süresi (dakika bazında)
  - Günlük görev tamamlama oranı
- ⌨️ **Klavye Kısayolları:**
  - `Boşluk (Space)`: Zamanlayıcıyı Başlat / Durdur
  - `Alt + R`: Zamanlayıcıyı Sıfırla
- 💾 **Yerel Veri Kaydı (LocalStorage):**
  - Sayfa yenilense bile tüm görevler, seans istatistikleri ve ses tercihleri korunur
  - İstenildiğinde tek tıkla tüm verileri sıfırlama seçeneği

---

## 🛠️ Kullanılan Teknolojiler

- **HTML5:** Anlamsal, temiz ve erişilebilir işaretleme
- **Tailwind CSS (CDN):** Modern Dark Aesthetic (`#09090b`, `#18181b`, `#27272a`), cam efekti ve responsive ızgara mimarisi
- **Vanilla JavaScript (ES6+):** Sıfır kütüphane bağımlılığı ile saf, modüler ve yüksek performanslı betik
- **Lucide Icons:** Vektörel ve minimalist ikon seti
- **Web Audio API:** Tarayıcı içi harmonik ton sentezleme (Oscillator & Gain Envelopes)
- **Browser LocalStorage API:** Çevrimdışı ve güvenli yerel veri kalıcılığı

---

## 📦 Kurulum ve Çalıştırma Adımları

Uygulama herhangi bir derleme aracı (*build tool*) veya Node.js bağımlılığı gerektirmez:

### 1. Dosyayı Doğrudan Açma:
`index.html` dosyasını favori tarayıcınızda çift tıklayarak açabilirsiniz.

### 2. Canlı Sunucu (Opsiyonel):
VS Code Live Server eklentisiyle veya Python basit HTTP sunucusuyla çalıştırabilirsiniz:
```bash
# Python 3 ile yerel sunucu başlatmak için:
python3 -m http.server 8080
```
Ardından tarayıcınızdan `http://localhost:8080` adresine gidin.

---

## 🚢 Tek Komutla GitHub'a Yayına Alma

Projeyi GitHub reponuza tek hamlede aktarmak için terminalde şu komutu çalıştırabilirsiniz:

```bash
git init && git add . && git commit -m "feat: initial vibe release" && gh repo create vibe-pomodoro --public --source=. --remote=origin --push
```

---

## 📄 Lisans

MIT Lisansı altında özgürce kullanılabilir ve geliştirilebilir.
