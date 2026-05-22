# Smart Fitness Watch Campaign Prediction

## Project Overview

Project ini bertujuan untuk membantu tim marketing dalam mengoptimasi campaign peluncuran produk baru berupa **Smart Fitness Watch** menggunakan pendekatan data analytics dan machine learning.

Perusahaan ingin:
- Mengidentifikasi customer yang paling potensial membeli produk baru.
- Mengoptimalkan budget campaign marketing.
- Memahami karakteristik customer potensial.
- Membuat strategi campaign berbasis data.

Project ini menggunakan dataset transaksi e-commerce/marketplace yang terdiri dari:
- Data transaksi penjualan
- Data customer
- Data coupon/promo
- Data pajak

---

# Business Problem

Tim marketing akan meluncurkan produk baru bulan depan berupa:

## Smart Fitness Watch

Permasalahan utama:

- Tidak semua customer memiliki potensi membeli produk tersebut.
- Campaign ke seluruh customer akan menyebabkan pemborosan budget.
- Perusahaan membutuhkan pendekatan data-driven untuk meningkatkan conversion campaign.

---

# Business Objective

Project ini bertujuan untuk:

1. Mengidentifikasi customer potensial untuk campaign smartwatch.
2. Memahami behavior customer.
3. Mengurangi biaya campaign marketing.
4. Meningkatkan conversion rate.
5. Membuat predictive customer targeting.

---

# Dataset Information

Dataset terdiri dari beberapa file:

| File | Description |
|---|---|
| Online_Sales.csv | Data transaksi customer |
| CustomersData.xlsx | Informasi customer |
| Discount_Coupon.xlsx | Informasi coupon/promo |
| Tax_amount.xlsx | Informasi pajak |
| Marketing_Spend.xlsx | Informasi marketing spend |

---

# Workflow Project

```text
Data Understanding
    ↓
Data Cleaning
    ↓
Data Merging
    ↓
Feature Engineering
    ↓
Exploratory Data Analysis (EDA)
    ↓
Customer Segmentation
    ↓
Machine Learning Modeling
    ↓
Model Evaluation
    ↓
Campaign Recommendation
```

---

# 1. Data Cleaning

Tahapan data cleaning dilakukan untuk memastikan kualitas data sebelum analisis dan modeling.

## Cleaning Process

### Missing Value Check
Dilakukan pengecekan missing values pada seluruh kolom.

Hasil:
- Missing values hanya sekitar 0.27%.
- Missing terjadi pada beberapa kolom transaksi.
- Missing values dihapus menggunakan `dropna()` karena jumlahnya sangat kecil.

### Duplicate Check
Dilakukan pengecekan duplicate transaction.

Hasil:
- Tidak ditemukan duplicate rows.

### Data Type Validation
Kolom `Transaction_Date` awalnya bertipe object.

Dilakukan konversi menjadi:

```python
pd.to_datetime()
```

---

# 2. Data Merging

Karena dataset terdiri dari beberapa file terpisah, dilakukan proses merge menggunakan:

```python
merge()
```

Dataset customer digabung dengan:
- transaction data
- tax data
- coupon data

Menggunakan key utama:

```text
CustomerID
```

---

# 3. Outlier Validation

Dilakukan pengecekan outlier pada:

- Quantity
- Delivery Charges
- Spending

## Findings

Ditemukan transaksi dengan:
- Quantity sangat besar
- Delivery charges tinggi

Namun setelah divalidasi:
- transaksi masih masuk akal secara bisnis
- kemungkinan bulk order/corporate order
- bukan data corruption

Kesimpulan:

Outlier dipertahankan karena masih valid secara business logic.

---

# 4. Feature Engineering

Feature engineering dilakukan untuk mengubah raw transaction data menjadi customer behavior dataset.

---

## Feature 1 — Total Spending

```python
Quantity × Avg_Price
```

Digunakan untuk menghitung total nilai transaksi customer.

---

## Feature 2 — Customer Aggregation

Data transaksi diubah menjadi:

```text
1 row = 1 customer
```

Feature yang dibuat:

| Feature | Description |
|---|---|
| total_spending | Total spending customer |
| total_transactions | Total transaksi customer |
| total_quantity | Total item dibeli |
| avg_product_price | Rata-rata harga produk |
| tenure_months | Lama customer |

---

## Feature 3 — Recency

Menghitung:

```text
berapa lama customer tidak bertransaksi
```

Feature:

```text
recency_days
```

Semakin kecil nilainya:
- customer semakin aktif
- customer lebih engaged

---

## Feature 4 — Coupon Usage Rate

Mengukur:

```text
seberapa sering customer menggunakan coupon
```

Feature:

```text
coupon_usage_rate
```

---

## Feature 5 — Tech Buyer Flag

Karena produk yang diluncurkan adalah smartwatch, dibuat feature untuk mengidentifikasi customer yang pernah membeli produk terkait teknologi.

Kategori yang dianggap tech-related:

- Nest-USA
- Nest
- Office
- Android
- Waze
- Google
- Accessories

Feature:

```text
tech_buyer_flag
```

---

## Feature 6 — Average Basket Size

Mengukur:

```text
rata-rata jumlah item per transaksi
```

Feature:

```text
avg_basket_size
```

---

## Feature 7 — High Spender

Customer dengan spending di atas percentile 75 dianggap sebagai:

```text
high spender
```

Digunakan untuk customer segmentation.

---

# 5. Exploratory Data Analysis (EDA)

EDA dilakukan untuk memahami behavior customer.

---

## Insight 1 — Spending Distribution

Distribusi spending bersifat:

```text
right-skewed
```

Artinya:
- sebagian besar customer memiliki spending rendah-menengah
- sedikit customer memiliki spending sangat tinggi

Kesimpulan:

Perusahaan memiliki segment VIP/high-value customers.

---

## Insight 2 — Loyalty vs Spending

Hasil visualisasi menunjukkan:

- customer lama tidak selalu memiliki spending tinggi
- tenure tidak memiliki korelasi kuat terhadap spending

Kesimpulan:

Loyalitas waktu tidak cukup untuk menentukan customer value.

---

## Insight 3 — Active Customers More Valuable

Feature `recency_days` memiliki korelasi negatif terhadap spending.

Artinya:

- customer yang lama tidak aktif cenderung memiliki spending rendah
- customer aktif lebih profitable

---

## Insight 4 — Tech Buyers Have Higher Spending

Rata-rata spending:

| Segment | Average Spending |
|---|---|
| Non Tech Buyer | ~112 |
| Tech Buyer | ~3407 |

Kesimpulan:

Customer yang pernah membeli produk teknologi memiliki spending jauh lebih tinggi.

---

# 6. Correlation Analysis

Dilakukan correlation analysis untuk memahami hubungan antar feature.

## Findings

### Strong Positive Correlation

| Features | Correlation |
|---|---|
| total_spending ↔ total_transactions | 0.93 |
| total_spending ↔ total_quantity | 0.87 |

Artinya:
- customer yang sering transaksi cenderung spending lebih besar
- quantity sangat memengaruhi revenue

---

### Negative Correlation

| Features | Correlation |
|---|---|
| recency_days ↔ total_spending | -0.21 |

Artinya:
- customer inactive memiliki spending lebih rendah

---

# 7. Target Variable Engineering

Karena dataset tidak memiliki target langsung:

```text
buy_smartwatch
```

Maka dibuat proxy target:

```text
potential_watch_buyer
```

Business logic:

Customer dianggap potensial membeli smartwatch jika:

- merupakan tech buyer
- sekaligus high spender

---

# 8. Machine Learning Modeling

## Algorithm

Model yang digunakan:

```text
Logistic Regression
```

Alasan:
- mudah diinterpretasikan
- cocok untuk binary classification
- baseline model yang baik

---

# Train-Test Split

Dataset dibagi menjadi:

| Dataset | Percentage |
|---|---|
| Train | 80% |
| Test | 20% |

Menggunakan:

```python
stratify=y
```

untuk menjaga distribusi target tetap seimbang.

---

# 9. Model Evaluation

## Final Model Result

| Metric | Score |
|---|---|
| Accuracy | 95.6% |
| Precision | 94.2% |
| Recall | 87.8% |
| F1 Score | 90.9% |

---

## Business Interpretation

### Precision Tinggi

Artinya:

- model sangat baik dalam memilih target campaign
- false positive rendah
- budget marketing lebih efisien

---

### Recall Tinggi

Artinya:

- sebagian besar customer potensial berhasil terdeteksi

---

## Confusion Matrix

```text
[[216   4]
 [  9  65]]
```

Interpretasi:

| Result | Meaning |
|---|---|
| True Negative | 216 |
| False Positive | 4 |
| False Negative | 9 |
| True Positive | 65 |

---

# 10. Model Interpretation

Dilakukan interpretasi coefficient Logistic Regression.

## Most Important Features

| Feature | Impact |
|---|---|
| coupon_usage_rate | strongest positive impact |
| total_transactions | strong positive impact |
| avg_product_price | positive impact |
| recency_days | negative impact |

---

# Business Insights

## Insight 1 — Promo Sensitive Customers

Customer yang sering menggunakan coupon:
- lebih berpotensi membeli smartwatch
- cocok untuk discount campaign

---

## Insight 2 — Active Customers Are Better Targets

Customer yang aktif bertransaksi:
- lebih engaged
- lebih mudah convert

---

## Insight 3 — Inactive Customers Less Valuable

Semakin lama customer tidak aktif:
- kemungkinan conversion menurun

---

# 11. Final Campaign Target

Model berhasil mengidentifikasi:

```text
346 high potential customers
```

Dari total:

```text
1467 customers
```

Artinya:

sekitar:

```text
23.6% customer
```

memiliki potensi tinggi membeli Smart Fitness Watch.

---

# Final Business Recommendation

## Recommended Target Segment

Target utama campaign:

- Tech buyers
- High spending customers
- Active customers
- Promo-sensitive customers

---

# Recommended Marketing Strategy

## 1. Personalized Campaign

Lakukan personalized smartwatch campaign kepada:
- customer tech buyers
- active users

---

## 2. Coupon Strategy

Karena coupon usage berpengaruh besar:

Disarankan:
- exclusive smartwatch discount
- limited-time promo
- personalized coupon campaign

---

## 3. Retargeting Campaign

Fokus pada:
- customer dengan recency rendah
- customer aktif marketplace

---

## 4. VIP Campaign

Berikan:
- premium offers
- early access
- membership campaign

kepada high-value customers.

---

# Conclusion

Project ini berhasil membangun:

```text
predictive marketing targeting system
```

menggunakan:
- data cleaning
- feature engineering
- EDA
- customer segmentation
- machine learning

Hasil model menunjukkan bahwa:

- customer behavior dapat digunakan untuk memprediksi campaign potential
- targeted marketing dapat meningkatkan efisiensi campaign
- tech buyers dan active customers merupakan target utama yang paling potensial

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook

---

# Machine Learning Techniques

- Logistic Regression
- Feature Engineering
- Correlation Analysis
- Customer Segmentation
- Binary Classification

---

# Future Improvements

Beberapa pengembangan yang dapat dilakukan:

- Hyperparameter tuning
- Feature scaling
- Random Forest / XGBoost
- Cross Validation
- SHAP Explainability
- Customer Lifetime Value (CLV)
- Recommendation System
- Real-time prediction system
- Dashboard visualization

---

# Author

Project dibuat untuk pembelajaran:

```text
Marketing Analytics & Customer Prediction
```

menggunakan workflow end-to-end data analyst & machine learning project.

