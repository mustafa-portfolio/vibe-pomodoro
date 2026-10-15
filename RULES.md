# VIBE CODING ANAYASASI (RULES.md)

## 1. Teknoloji Yığını (Varsayılan)
Aksi belirtilmedikçe tüm projelerde şu iki yığından birini kullan:
- **Seçenek A (Web / Mikro-Araçlar):** Saf HTML5, Modern CSS3 (Tailwind CSS CDN veya temiz CSS değişkenleri) ve Vanilla JavaScript (ES6+). Dış kütüphane gerekiyorsa CDN üzerinden (Lucide Icons, Chart.js vb.) çek.
- **Seçenek B (AI / Veri / Otomasyon):** Python 3.x. Arayüz gerekiyorsa Streamlit, Gradio veya FastAPI + HTML şablonu.
- **Veri Kaydı:** Küçük araçlarda tarayıcı `LocalStorage` veya Python tarafında yerel `SQLite` / `JSON`.

## 2. Kodlama ve Mimari Kurallar
- **Sıfır Yarım İş:** Tek seferde çalışan, modüler ve temiz kod yaz. `// TODO` veya `# TODO` bırakıp kodu yarım kesmek YASAKTIR.
- **Tasarım:** Tüm arayüzler varsayılan olarak **Dark Mode (Karanlık Tema)** ve **Responsive (Mobil/Masaüstü uyumlu)** olmak zorundadır.
- **Hata Yönetimi:** Tüm kritik işlemlerde `try/catch` (veya Python'da `try/except`) kullan. Kullanıcıya ham hata kodu yerine şık bildirimler (toast notification) göster.

## 3. GitHub ve Teslimat Kuralları
- Her proje kök dizininde profesyonel bir `README.md` ve `.gitignore` bulundurmak ZORUNLUDUR.
- API anahtarlarını ASLA koda açık gömme; `.env` dosyasından çek ve `.env.example` şablonu oluştur.
