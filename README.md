# ⚡ Vibe Pomodoro & Daily Task Tracker

Vibe, odak seanslarını ve günlük görevleri aynı ekranda yönetmenizi sağlayan tek sayfalık bir Pomodoro uygulamasıdır. Kömür siyahı ve kırık beyaz temalar arasında geçiş yapabilirsiniz.

Görevler, seçili görev, istatistikler ve tercihler tarayıcının LocalStorage alanında saklanır. Önceki kayıtlarınıza erişmek için aynı tarayıcı profilini ve adresi kullanın. Sayfayı yenilemek çalışan sayacı sıfırlar.

## 🚀 Özellikler

- ⏱️ **Pomodoro Zamanlayıcı:**
  - **25 dk** Odaklanma Modu
  - **5 dk** Kısa Mola Modu
  - **15 dk** Uzun Mola Modu
  - SVG tabanlı yumuşak dairesel ilerleme halkası (*Circular Progress Ring*)
  - Dinamik sekme başlığı bildirimi (Kalan süre ve mod gösterimi)
- 📋 **Günlük Görev Takipçisi (Daily Task Tracker):**
  - Görev ekleme, tamamlama, silme ve filtreleme (Tümü / Aktif / Bitenler)
  - **"Buna Odaklan" Özelliği:** Zamanlayıcıyı doğrudan belirli bir göreve bağlayabilme
  - Her göreve ait tamamlanan odak seansı rozeti (🔥 seans sayacı)
  - Tamamlanan tüm görevleri tek tıkla temizleme
- 🔔 **Ses ve Bildirimler:**
  - **Web Audio API** ile sentezlenen dinlendirici akustik zil sesi (Harici MP3 yüklemesi gerektirmez, CORS hatası vermez)
  - Ekran içi durum bildirimleri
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
- **CSS:** Tema değişkenleri ve duyarlı yerleşim
- **Vanilla JavaScript ve SVG:** Zamanlayıcı, ilerleme kadranı ve görev yönetimi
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
