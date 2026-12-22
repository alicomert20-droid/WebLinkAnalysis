# Web Link Analysis (Proje 4.3)

Akıllı Bilgi Erişim Sistemleri ve Metin Analitiği dersi proje ödevi.
PageRank ve HITS algoritmalarını Python ile yazıp rastgele bir web grafiği üzerinde Spider Trap, Dead End ve sönümleme faktörü (α) deneyleri yaptım.

| Öğrenci No | Ad Soyad |
|---|---|
| 21YÖBİ1042 | Ali Cömert |

Proje raporu: [report/Proje_Raporu.pdf](report/Proje_Raporu.pdf) (Word: [report/Proje_Raporu.docx](report/Proje_Raporu.docx))

## Gereksinimler

- Python 3.10 veya üstü (3.12 ve 3.15 ile denendi)
- Harici sistem kütüphanesi, veri indirme ya da ortam değişkeni gerekmiyor. Veri seti kod içinde rastgele (sabit seed ile) üretiliyor.
- Python paketleri `requirements.txt` içinde: numpy, scipy, matplotlib, networkx, streamlit, pytest

## Kurulum

```bash
git clone https://github.com/alicomert20-droid/WebLinkAnalysis.git
cd WebLinkAnalysis
```

Sanal ortamı oluşturup bağımlılıkları kurun.

Windows (PowerShell):

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

PowerShell sanal ortamı açmaya izin vermezse önce `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` çalıştırın.

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Çalıştırma

Aşağıdaki komutlar proje klasöründe, sanal ortam açıkken çalıştırılır.

**1. Deneyler (ana komut):**

```bash
python main.py
```

Tüm deneyleri çalıştırır, sonuçları ekrana yazar ve grafik/tabloları `results/` klasörüne kaydeder (birkaç saniye sürer).

**2. Simülatör (arayüz):**

```bash
streamlit run app.py
```

Tarayıcıda `http://localhost:8501` adresi açılır. Sol menüden sayfa sayısı, α, Spider Trap ve Dead End ayarları değiştirilebilir.

**3. Testler:**

```bash
python -m pytest -q
```

## Dosyalar

- `main.py`: deneyleri çalıştıran ana dosya
- `app.py`: Streamlit simülatörü
- `src/graph.py`: rastgele graf oluşturma, Spider Trap ve Dead End ekleme
- `src/pagerank.py`: PageRank ve teleportation
- `src/hits.py`: HITS (hub / authority)
- `src/experiments.py`: deneyler ve grafikler
- `tests/`: testler
- `results/`: deneylerin grafik ve tabloları
- `report/`: proje raporu (PDF ve Word)
