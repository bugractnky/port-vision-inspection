# Plaka ve Konteyner Kontrol Uygulaması (SANKO Port)

Python + Ultralytics YOLO tabanlı, Tkinter arayüzlü masaüstü uygulaması.
Tek bir arayüz üzerinden aşağıdaki işlemleri yapar:

- Araç plakası tespiti ve karakter bazlı plaka okuma
- Konteyner ISO numarası bölgesi tespiti ve ISO 6346 formatına normalize edilmiş okuma
- Konteyner mühür (seal) var/yok kontrolü
- Konteyner hasar tespiti ve hasar türü raporlama
- Görsel ve video üzerinde çalışma

## Öne Çıkan Özellikler

- YOLO tabanlı plaka tespiti (`plaka/detector.py`)
- OCR yerine karakter YOLO modeli ile okuma (`plaka/character_detector.py`)
- Konteyner numarası okuma + ISO 6346 check-digit doğrulama/normalizasyon (`plaka/container_detector.py`, `plaka/container_number.py`)
- Mühür tespiti için hem detection hem classification model desteği (`plaka/seal_detector.py`)
- Hasar tespiti için hem detection hem classification model desteği (`plaka/damage_detector.py`)
- Tkinter GUI + (opsiyonel) drag&drop (`tkinterdnd2` kuruluysa)
- Video akışında periyodik tespit ve stabil sonuç mantığı
- İşlem logları, bbox çizimleri ve sonuç kaydetme

## Proje Yapısı

```text
main.py                    # Uygulama giriş noktası
plaka/gui.py               # Tkinter GUI (ana ekran + video + işlem butonları)
plaka/detector.py          # Plaka tespit + plaka okuma pipeline
plaka/character_detector.py# Karakter seviyesinde YOLO okuma
plaka/container_detector.py# Konteyner numara ROI tespit + okuma + fallback modeller
plaka/container_number.py  # ISO 6346 normalize/validation yardımcıları
plaka/seal_detector.py     # Mühür var/yok tespiti
plaka/damage_detector.py   # Hasar tespiti ve hasar türü özetleme
models/                    # YOLO model ağırlıkları
scripts/                   # Test/eğitim yardımcı scriptleri
docs/                      # Kurulum/GPU optimizasyon notları
```

## Gereksinimler

- Python 3.8+ (önerilen: 3.10+)
- `tkinter` (Linux'ta ayrıca sistem paketi gerekebilir)
- (Opsiyonel) CUDA destekli GPU

Bağımlılıklar `requirements.txt` içinde:

- `ultralytics`
- `opencv-python`
- `pillow`
- `numpy`
- `torch`, `torchvision`
- `tkinterdnd2` (opsiyonel özellikler için)

## Kurulum

### Windows

```powershell
py -3 -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Linux (Ubuntu/Debian örneği)

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip python3-tk
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Model Dosyaları (Kod ile Uyumlu Varsayılanlar)

Uygulama farklı modüller için farklı model dosyaları kullanır. Bazıları fallback (yedek) mantığıyla yüklenir.

### 1) Plaka tespiti ve plaka karakter okuma

- `models/find_plate_best.pt` (varsayılan plaka tespit modeli, önerilen)
- `models/character_best.pt` (plaka karakter okuma modeli)

### 2) Konteyner ISO numarası tespiti/okuma

`plaka/container_detector.py` şu sırayla model arar:

- Tespit modeli: `models/cnrs_detection.pt` (öncelikli)
- Fallback tespit modeli: `models/konteyner_ROI.pt`
- Ek fallback tespit modeli: `models/find_knt_ISO_best.pt` (varsa)

Karakter okuma tarafı:

- `models/konteyner_karakter_best.pt` (varsa kullanılır)
- `models/cnrs_recognition.pt` (fallback karakter modeli)
- `models/character_best.pt` (genel fallback karakter modeli)

### 3) Konteyner mühür kontrolü

`plaka/seal_detector.py` şu sırayla arar:

- `models/weight_seal.pt` (öncelikli)
- `models/muhur_bulma.pt` (fallback)
- `models/container_seal.pt` (fallback)

### 4) Konteyner hasar kontrolü

`plaka/damage_detector.py` şu sırayla arar:

- `models/konteyner_hasar.pt` (öncelikli)
- `models/container_damage.pt` (fallback)

Notlar:
- Kişisel/portfolyo repo için model ağırlıklarını (`.pt`) repoya koymak yerine `models/` klasörüne lokal olarak eklemek daha sağlıklıdır.
- GitHub dosya boyutu limiti 100 MB olduğu için model dosyaları büyürse `Git LFS` düşünülmelidir.

## Çalıştırma

```bash
python main.py
```

## GUI Kullanım Akışı

### Görsel modu

1. `Resim Yükle` ile görüntü seçin.
2. `Plakayı Tespit Et` ile bbox tespiti yapın.
3. `Metni Oku` ile karakter modelini çalıştırın.
4. Gerekirse `Kaydet` ile sonuç görüntüsünü kaydedin.
5. Konteyner işlemleri bölümünden:
   - `ISO alanı bul / oku`
   - `Mühür kontrolü`
   - `Hasar kontrolü`

### Video modu

1. `Video Yükle`
2. `Oynat`
3. Uygulama belirli frame aralıklarında tespit yapar.
4. Stabil sonuç yakalandığında sağ panelde sonuçlar güncellenir.

## Kod ile Kullanım Örnekleri

### Plaka tespiti ve okuma

```python
from plaka.detector import PlakaDetector

model = PlakaDetector(
    model_path="models/find_plate_best.pt",
    use_character_model=True,
    character_model_path="models/character_best.pt",
)

result = model.detect_plate("/path/to/image.jpg", conf_threshold=0.25, read_text=True)
print(result["success"], result.get("plate_texts"))
```

### Konteyner numarası tespiti ve okuma

```python
from plaka.container_detector import ContainerNumberDetector

detector = ContainerNumberDetector()
result = detector.detect_container_number("/path/to/container.jpg", read_text=True)
print(result["success"], result.get("number_texts"))
```

## Teknik Notlar (İnceleme Sonucu)

- `main.py` yalnızca GUI giriş noktasıdır; ana iş mantığı modüler olarak `plaka/` altında toplanmıştır.
- Plaka ve konteyner okuma OCR yerine karakter dedektörü ile yapılır.
- Konteyner numarası tarafında birden fazla karakter modeli arasında seçim yapılır ve sonuç ISO 6346 formatına normalize edilir.
- Hasar/mühür modülleri hem detection hem classification tipindeki YOLO modelleriyle çalışabilecek şekilde yazılmıştır.
- GUI tarafında video işleme için stabil sonuç (aynı okumanın tekrar teyidi) yaklaşımı kullanılmıştır.

## Test ve Yardımcı Scriptler

`scripts/` klasöründe test ve eğitim yardımcı scriptleri bulunur.

Dikkat:
- Bazı test scriptlerinde yerel bilgisayara özel sabit dosya yolu vardır (`/home/bugra/...`).
- Bu yolları kendi örnek görsellerinize göre güncellemeniz gerekir.

Örnek dosyalar:
- `scripts/test_detector.py`
- `scripts/full_test.py`
- `scripts/train_container_damage_model.py`
- `scripts/train_character_model.py`

## Dokümantasyon

- `docs/KURULUM.md`
- `docs/GPU_OPTIMIZATION.md`

## Lisans / Not

Şirket içi model ağırlıkları veya veri setleri kullanıldıysa paylaşım yetkisini ayrıca doğrulayın. Repo'yu kişisel GitHub hesabınıza taşırken gerekirse model dosyalarını veya şirket içi çıktıları ayıklayın.
