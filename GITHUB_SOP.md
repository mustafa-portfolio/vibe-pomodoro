# GITHUB STANDART OPERASYON PROSEDÜRÜ (GITHUB_SOP.md)

Projeyi GitHub'a hazırlarken şu adımları uygula:
1. **Commit Mesajları:** Anlamlı ve standartlara uygun yaz (`feat: ilk sürüm ve ana arayüz eklendi`, `fix: localstorage kayıt hatası giderildi`).
2. **README.md Şablonu:** Her projede; Proje Başlığı, Kısa Açıklama, Özellikler (Madde madde), Kurulum/Çalıştırma Adımları ve Kullanılan Teknolojiler bölümleri yer almalı.
3. **Tek Komutla Yayına Alma:** Proje bittiğinde terminalde çalıştırılacak komut:
   `git init && git add . && git commit -m "feat: initial vibe release" && gh repo create <proje-adi> --public --source=. --remote=origin --push`
