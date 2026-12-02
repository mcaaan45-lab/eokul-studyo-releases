# 📸 e-Okul & Stüdyo Fotoğraf Kırpıcı

![Latest Release](https://img.shields.io/github/v/release/mcaaan45-lab/eokul-studyo-releases?label=Son%20S%C3%BCr%C3%BCm&color=blue)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-lightgrey)

Okul ve stüdyo fotoğraf çekim süreçlerini uçtan uca otomatikleştiren, e-Okul standartlarına (**960 × 1280 px, 600 DPI**) tam uyumlu masaüstü ve mobil saha yardımcı uygulamasıdır.

> 🔒 **Not:** Bu depo yalnızca derlenmiş Windows kurulum paketlerinin (**Releases**) ve sürüm notlarının dağıtımı içindir.

---

## ⬇️ İndir ve Kur (v1.0.5)

- **Doğrudan İndir:** [**eOkul_Studyo_Kirpici_Kurulum.exe (Son Sürüm)**](https://github.com/mcaaan45-lab/eokul-studyo-releases/releases/latest/download/eOkul_Studyo_Kirpici_Kurulum.exe)
- **Tüm Sürümler & Sürüm Notları:** [Releases Sayfasını Aç](https://github.com/mcaaan45-lab/eokul-studyo-releases/releases)

### 📦 Kurulum Adımları
1. Yukarıdaki **`eOkul_Studyo_Kirpici_Kurulum.exe`** bağlantısına tıklayarak kurulum dosyasını indirin.
2. İndirilen `.exe` dosyasını çalıştırıp kurulumu tamamlayın (Windows SmartScreen uyarısı çıkarsa *Ek Bilgi → Yine de çalıştır* seçebilirsiniz).
3. Kurulumdan sonra masaüstü kısayolundan uygulamayı başlatabilirsiniz. Yeni sürümler uygulama içindeki güncelleyici ile otomatik kurulur.

---

## ✨ Öne Çıkan Özellikler

1. **Otomatik Yüz Hizalama & Kırpma:** Fotoğrafları tek tıkla **960 × 1280 px (600 DPI)** e-Okul standardında kırpar ve şube klasörlerine yerleştirir.
2. **Eksik Öğrenci Tarayıcı:** Sınıf listeleriyle çekilen fotoğrafları karşılaştırıp eksikleri tespit eder ve `EKSIKLER.json` üretir.
3. **Canlı Çekim İstasyonu:** USB/Tether bağlantılı kamera çekimleri ve e-Okul Excel listeleriyle senkron çalışır.
4. **Sıra Düzenleme & Akıllı Kayma Dedektörü:** Saha çekiminden gelen JSON kayıtlarını arka planda ilerleme çubuğuyla dağıtır; EXIF saat serisi ve sıra uyumsuzluğu tespit ederse anlaşılır **PDF Kontrol Raporu** üretir.
5. **Mobil Saha Çekim Aracı (PWA):** Telefonda internetsiz çalışan saha çekim arayüzüyle 1. çekim ve 2. eksik çekim takibini kolaylaştırır.

---

## 🆕 v1.0.5 Yenilikleri
- **Akıllı Kayma Dedektörü & PDF Kontrol Raporu:** Dağıtım öncesi EXIF saat serisi, JSON sıralama deseni ve sayı farklarını kontrol ederek sorun varsa Türkçe PDF raporu üretir ve düzeltilmiş kopya hazırlar.
- **Arka Plan Dağıtım & İlerleme Penceresi:** 4. sekmede `Telefondan Geleni Dağıt` işlemi arka plan iş parçacığına taşındı; aktif şube/öğrenci, yüzde ve tahmini kalan süre göstergesi eklendi.
- **PWA 2. Eksik Çekim Başlatma:** Kısmen çekilmiş Eksik Çekim JSON dosyalarında kalan eksikler için Poz `#1`'den yeni (2.) Eksik Çekim başlatma seçeneği eklendi.