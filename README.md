# Hepsiburada Datahon - Adres Sınıflandırma Projesi

Bu proje, **Hepsiburada Datahon** yarışması kapsamında geliştirilmiş bir adres sınıflandırma ve eşleştirme çözümüdür. Proje, Türkçe adres verilerini normalize ederek ve derin öğrenme modelleri kullanarak benzer adresleri aynı etiketlerle sınıflandırmayı amaçlamaktadır.

## 📋 Proje Hakkında

E-ticaret platformlarında adres verilerinin tutarlılığı ve doğruluğu kritik önem taşır. Bu proje, farklı formatlarda yazılmış adresleri standartlaştırarak ve semantik benzerliklerini analiz ederek, aynı lokasyonu temsil eden adresleri gruplandırır.

## 🎯 Ana Özellikler

### 1. **Adres Normalizasyonu**
- Türkçe karakter desteği
- Kısaltmaların açılması (mh → Mahallesi, sk → Sokak, cd → Caddesi, vb.)
- Fazla boşlukların temizlenmesi
- Sessiz harf gruplarının filtrelenmesi
- Tutarsız formatlardaki rakam ve harf geçişlerinin düzeltilmesi
- Regex tabanlı akıllı adres ayrıştırma

### 2. **BERT Tabanlı Model Eğitimi**
- **SentenceTransformers** kütüphanesi kullanılarak derin öğrenme modeli
- **Contrastive Learning** yaklaşımı ile aynı etiketli adreslerin embedding uzayında yakınlaştırılması
- GPU desteği ile hızlandırılmış eğitim
- Checkpoint sistemi ile model kaydetme
- Veri dengeleme ve örnekleme stratejileri

### 3. **Tahmin ve Sınıflandırma**
- **FAISS** (Facebook AI Similarity Search) kullanılarak hızlı benzerlik araması
- Multiple KNN stratejileri (k=1, k=5, k=10)
- **LightGBM** ile ensemble tahmin modeli
- Logistic Regression ve diğer ML teknikleri ile hibrit yaklaşım
- F1-Score bazlı performans ölçümü
- Batch processing ile büyük veri setlerinde verimli çalışma

## 📁 Proje Yapısı

```
/workspace/
├── data_normalization.ipynb      # Adres normalizasyonu işlemleri
├── model_training.ipynb           # BERT model eğitimi
├── inference_prediction.ipynb     # Test verisi üzerinde tahmin
└── README.md                      # Proje dokümantasyonu
```

## 🛠️ Kullanılan Teknolojiler

### Temel Kütüphaneler
- **Python 3.x** - Ana programlama dili
- **pandas** - Veri manipülasyonu ve analizi
- **numpy** - Sayısal hesaplamalar

### Derin Öğrenme ve NLP
- **sentence-transformers** - BERT tabanlı embedding modelleri
- **torch (PyTorch)** - Derin öğrenme framework'ü
- **transformers** - Hugging Face Transformers kütüphanesi

### Makine Öğrenmesi
- **scikit-learn** - Geleneksel ML algoritmaları ve metrikler
- **lightgbm** - Gradient Boosting modeli
- **faiss-cpu** - Hızlı benzerlik araması

### Veri İşleme
- **regex (re)** - Düzenli ifadeler ile metin işleme
- **tqdm** - İlerleme göstergeleri

## 🚀 Kurulum

### Gereksinimler

```bash
# Temel kütüphaneleri yükleyin
pip install -r requirements.txt
```

### Manuel Kurulum

```bash
# Pandas ve NumPy
pip install pandas numpy

# Deep Learning
pip install torch sentence-transformers transformers

# Machine Learning
pip install scikit-learn lightgbm

# Benzerlik Araması
pip install faiss-cpu

# Yardımcı Araçlar
pip install tqdm
```

## 📊 Kullanım

### 1. Veri Normalizasyonu

Öncelikle ham adres verilerinizi normalize edin:

```python
# data_normalization.ipynb notebook'unu çalıştırın
# - Ham adresleri yükler
# - Normalizasyon fonksiyonlarını uygular
# - Temizlenmiş verileri kaydeder
```

**Özellikler:**
- CSV dosyalarından veri okuma
- Adres kısaltmalarını tam metne dönüştürme
- Gereksiz karakterlerin temizlenmesi
- Standart formata dönüştürme

### 2. Model Eğitimi

BERT modelini eğitmek için:

```python
# model_training.ipynb notebook'unu çalıştırın
```

**Eğitim Süreci:**
1. Eğitim verisini yükler (`train.csv` veya `train_log_balanced_500k.csv`)
2. Her etiket için pozitif örnekler oluşturur
3. Contrastive loss ile modeli fine-tune eder
4. Checkpoint'leri kaydeder
5. Model performansını değerlendirir

**Hiperparametreler:**
- Batch size: 16
- Epochs: 1-3
- Warmup steps: 100
- Evaluation steps: 500
- Model: `sentence-transformers/paraphrase-xlm-r-multilingual-v1`

### 3. Tahmin ve Değerlendirme

Test verisi üzerinde tahmin yapmak için:

```python
# inference_prediction.ipynb notebook'unu çalıştırın
```

**Tahmin Stratejileri:**
1. **FAISS-based KNN**: Hızlı benzerlik araması ile en yakın k komşu bulma
2. **Ensemble Voting**: Çoklu k değerleri ile tahmin birleştirme
3. **LightGBM**: Embedding vektörleri üzerinde gradient boosting
4. **Logistic Regression**: Ölçeklendirilmiş embedding'lerle sınıflandırma

## 📈 Veri Formatı

### Eğitim Verisi (train.csv)
```csv
address,label
"gümüşlük mah erdal çerçi cad efekent site a-4 milas",1
"aydınlıkevler mahallesi umur sokak numara 7 daire 3",1
```

### Test Verisi (test.csv)
```csv
id,address
0,"Menderes mahallesi 1013 sok No.40"
1,"250. Sk. No:14 B Blok Kat:5"
```

### Çıktı Formatı (predictions.csv)
```csv
id,label
0,4547
1,6068
```

## 🔬 Metodoloji

### Adres Normalizasyonu Yaklaşımı

Normalizasyon pipeline'ı aşağıdaki adımlardan oluşur:

1. **Kısaltma Genişletme**: Yaygın adres kısaltmaları tam forma dönüştürülür
2. **Regex Temizleme**: Özel durumlar için düzenli ifadeler uygulanır
3. **Sessiz Harf Filtreleme**: Anlamsız karakter grupları kaldırılır
4. **Büyük/Küçük Harf Normalizasyonu**: Tüm metinler küçük harfe çevrilir
5. **Boşluk Standartizasyonu**: Fazla boşluklar temizlenir

### Model Eğitim Yaklaşımı

**Contrastive Learning** stratejisi kullanılır:

- **Pozitif Örnekler**: Aynı etiketli adres çiftleri (benzer olmalı)
- **Negatif Örnekler**: Farklı etiketli adresler (farklı olmalı)
- **Loss Fonksiyonu**: Contrastive Loss veya Triplet Loss
- **Optimizasyon**: AdamW optimizer ile fine-tuning

### Tahmin Yaklaşımı

1. **Embedding Oluşturma**: Her adres BERT modeli ile vektöre dönüştürülür
2. **Benzerlik Hesaplama**: FAISS kullanarak cosine similarity
3. **KNN Tahmin**: En yakın k komşunun etiketleri
4. **Voting/Ensemble**: Çoklu tahmin stratejilerinin birleştirilmesi

## 📊 Performans Metrikleri

- **F1-Score**: Ana metrik olarak kullanılır
- **Accuracy**: Genel doğruluk oranı
- **Classification Report**: Detaylı sınıf bazlı analiz

## 🔧 Optimizasyon Stratejileri

### Veri Dengeleme
- Her etiket için maksimum örnek sayısı sınırlandırılmıştır
- Logaritmik ölçekleme ile dengesiz sınıflar dengelenmiştir
- Random sampling ile çeşitlilik sağlanmıştır

### Hesaplama Optimizasyonu
- GPU/CUDA desteği aktif edilmiştir
- Batch processing ile bellek kullanımı optimize edilmiştir
- FAISS ile vektör araması hızlandırılmıştır

### Model İyileştirmeleri
- Checkpoint sistemi ile incremental training
- Early stopping ile overfitting önleme
- Multiple model ensemble ile robust tahmin

## 🤝 Katkıda Bulunma

Bu proje **Hepsiburada Datahon** yarışması için geliştirilmiştir. Geliştirmeler ve öneriler için pull request gönderebilirsiniz.

## 📝 Notlar

- Veri dosyaları (`train.csv`, `test.csv`) projeye dahil değildir ve yarışma organizatörleri tarafından sağlanmaktadır
- Model checkpoint'leri büyük olduğu için repository'e dahil edilmemiştir
- Google Colab üzerinde geliştirilmiştir, Google Drive entegrasyonu mevcuttur

## 🏆 Yarışma Bilgileri

- **Yarışma**: Hepsiburada Datahon
- **Problem**: Adres Sınıflandırma ve Eşleştirme
- **Veri Seti**: Türkçe e-ticaret adresleri
- **Değerlendirme**: F1-Score

## 📧 İletişim

Proje ile ilgili sorularınız için GitHub Issues kullanabilirsiniz.

## 📄 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

---

**Geliştirici**: Hepsiburada Datahon Katılımcısı  
**Son Güncelleme**: 2025-10-26
