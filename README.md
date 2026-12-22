# Web Arama ve Bağlantı Analizi (PageRank & HITS) – Proje 4.3

Web sayfaları arasındaki bağlantı yapısından sayfaların popülerlik (PageRank), merkez (hub) ve otorite (authority) değerlerini hesaplayan PageRank ve HITS algoritmalarını Python ile yazdım. Rastgele oluşturulan bir web grafiği üzerinde Spider Trap ve Dead End durumlarının PageRank'i nasıl bozduğunu, teleportation'ın bunu nasıl çözdüğünü ve sönümleme faktörünün (α = 0.50, 0.85, 0.99) yakınsama hızına etkisini inceledim. Sonuçları denemek için Streamlit ile bir simülatör de hazırladım.

Akıllı Bilgi Erişim Sistemleri ve Metin Analitiği dersi proje ödevi.

| Öğrenci No | Ad Soyad |
|---|---|
| 21YÖBİ1042 | Ali Cömert |

Proje raporu: [report/Proje_Raporu.pdf](report/Proje_Raporu.pdf) (Word: [report/Proje_Raporu.docx](report/Proje_Raporu.docx))

## Ön Koşullar

- **Python:** `3.10` veya üzeri
- **Git:** Depoyu klonlamak için kurulu olmalıdır
- **Ek Sistem Bağımlılıkları:** Yok

## Kurulum

1. Depoyu klonlayın ve proje dizinine girin:
   ```bash
   git clone https://github.com/alicomert20-droid/WebLinkAnalysis.git
   cd WebLinkAnalysis
   ```

2. Sanal ortam oluşturun ve aktifleştirin:
   ```bash
   python -m venv .venv
   ```
   - **Linux / macOS:**
     ```bash
     source .venv/bin/activate
     ```
   - **Windows (PowerShell):**
     ```bash
     .venv\Scripts\Activate.ps1
     ```
     PowerShell izin vermezse önce `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` çalıştırın.

3. Gerekli Python paketlerini yükleyin:
   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

4. Ortam değişkenleri: **Gerekmez.** Proje API anahtarı veya `.env` dosyası kullanmaz.

## Veri ve Model Hazırlığı

**Gerekmez.** Dışarıdan veri seti veya model indirilmez. Web grafiği kod içinde sabit bir seed (42) ile rastgele üretilir, bu yüzden her çalıştırmada aynı sonuçlar elde edilir.

## Çalıştırma

Aşağıdaki komutlar proje dizininde, sanal ortam aktifken çalıştırılır.

**Deneyler (ana betik):**

```bash
python main.py
```

Beklenen çıktı:
- Konsolda networkx ile doğrulama farkları (~1e-12), Spider Trap, Dead End, α yakınsama ve HITS sonuçları yazdırılır.
- Grafikler (`.png`) ve tablolar (`.csv`) `results/` klasörüne kaydedilir. Çalıştırma birkaç saniye sürer.

**Simülatör (arayüz):**

```bash
streamlit run app.py
```

Beklenen çıktı: Tarayıcıda `http://localhost:8501` adresi açılır. Sol menüden sayfa sayısı, α, Spider Trap ve Dead End ayarları değiştirilerek PageRank, HITS ve yakınsama sonuçları görülür. Kapatmak için terminalde `Ctrl+C`.

**Testler:**

```bash
python -m pytest -q
```

Beklenen çıktı: tüm testlerin geçtiğini gösteren `26 passed`.

## Proje Yapısı

```text
WebLinkAnalysis/
├── README.md
├── requirements.txt
├── .gitignore
├── main.py              # ana betik: tüm deneyleri çalıştırır
├── app.py               # Streamlit simülatörü
├── src/
│   ├── graph.py         # rastgele graf, Spider Trap ve Dead End ekleme
│   ├── pagerank.py      # PageRank ve teleportation
│   ├── hits.py          # HITS (hub / authority)
│   └── experiments.py   # deneyler ve grafikler
├── tests/               # pytest testleri
├── results/             # deneylerin grafik ve tabloları
└── report/              # proje raporu (PDF ve Word)
```
