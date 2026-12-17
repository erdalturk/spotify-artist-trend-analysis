# Spotify Sanatçı Popülerlik Eğilimi Analizi (`spotify-artist-trend-analysis`)

8.582 gerçek Spotify şarkı/sanatçı kaydı üzerinde **CRISP-DM** metodolojisiyle gerçekleştirilen keşifsel veri analizi (EDA), özellik mühendisliği ve makine öğrenmesi tabanlı popülerlik tahmin çalışması.

---

## 1. Proje Amacı

Bu proje, bir şarkı ve sanatçıya ait metadata bilgilerinin (sanatçı popülerliği, takipçi sayısı, şarkı süresi, albüm tipi, yayın yılı, tür vb.) **şarkı popülerliğini (`track_popularity`)** ne ölçüde açıklayabildiğini test etmeyi amaçlar.

- **Veri Seti:** `spotify_data clean.csv` (**8.582 kayıt**, 15 başlangıç sütunu → ön işleme sonrası **19 sayısal öznitelik**; 6.865 eğitim / 1.717 test).
- **Süreç (CRISP-DM):** Veri anlama, aykırı/eksik veri kontrolü, kategorik değişkenlerin kodlanması, görselleştirme, 3 farklı regresyon modelinin eğitilmesi ve eleştirel değerlendirme.
- **Eleştirel Sonuç:** En yüksek skoru veren Random Forest modelinde dahi $R^2 = 0.386$ elde edilmiştir. Bu bulgu, yalnızca temel metadata verileriyle sanatçı/şarkı popülerlik eğilimini yüksek doğrulukla tahmin etmenin sınırlı kaldığını (ses analizi, çalma listesi erişimi ve sosyal medya ivmesi gibi dış sinyallere ihtiyaç duyulduğunu) ortaya koymaktadır.

---

## 2. Kullanılan Teknolojiler

- **Dil & Veri İşleme:** Python 3, Pandas, NumPy
- **Makine Öğrenmesi:** Scikit-learn (`LinearRegression`, `RandomForestRegressor`, `GradientBoostingRegressor`)
- **Görselleştirme:** Matplotlib, Seaborn
- **Metodoloji & Ortam:** CRISP-DM, Jupyter Notebook (`start.ipynb`)

---

## 3. Analiz Çıktıları ve Grafikler

### Model Karşılaştırması

| Model | $R^2$ Skoru | RMSE |
| :--- | :---: | :---: |
| **Random Forest Regressor** | **0.386** | **19.11** |
| Gradient Boosting Regressor | 0.360 | 19.50 |
| Lineer Regresyon | 0.282 | 20.66 |

### Öne Çıkan Görseller

**Lineer Regresyon — Özelliklerin Popülerliğe Etki Yönü ve Gücü**
![Lineer Regresyon Etki Analizi](./assets/linear_regression_feature_effects.png)

**Random Forest — En Önemli Değişkenler**
![Random Forest Özellik Önemi](./assets/random_forest_feature_importance.png)

*(Tüm EDA grafikleri ve ara çıktılar doğrudan [`start.ipynb`](./start.ipynb) içerisinde kayıtlıdır.)*

---

## 4. Kurulum ve Çalıştırma

```bash
# 1. Repoyu klonlayın
git clone https://github.com/erdalturk/spotify-artist-trend-analysis.git
cd spotify-artist-trend-analysis

# 2. Sanal ortam oluşturup bağımlılıkları yükleyin
python -m venv .venv
.venv\Scripts\activate      # Windows
# source .venv/bin/activate # macOS / Linux

pip install -r requirements.txt

# 3. Notebook'u başlatın
jupyter notebook start.ipynb
```
