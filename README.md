
# 🚀 **Bank Data Analytics Pipeline — Yakuniy Loyiha**

👤 **Talaba:** **Ozodbek Ochilov**  
🏫 **O‘quv Markaz:** MAAB Academy  
📘 **Guruh:** F29  
🧑‍🏫 **Ustozlar:** M. Asadullo, M. Muxtorxon  
📅 **Loyiha muddati:** *14.11.2025 — 28.11.2025*  

---

## 🏦 **Loyiha haqida qisqacha**

Ushbu loyiha bank tizimidagi mijozlar, tranzaktsiyalar va filial loglari ustida **to‘liq Data Engineering pipeline** yaratishni o‘z ichiga oladi.  
Loyihada quyidagi texnologiyalar qo‘llanildi:

- 🐍 **Python (Pandas, Regex, Scikit-learn)**
- 🗄 **SQL Server (DDL, DML, ETL, SCD Type 2)**
- 📊 **Power BI (Dashboard va Vizualizatsiya)**
- ⚙️ **SQL Agent Job (Avtomatlashtirish)**

---

## 🧩 **Pipeline Arxitekturasi (Bronze → Silver → Gold)**

### 🥉 **Bronze Layer**
📥 Fayllardan xom ma’lumotlarni olish:
- `customers.csv`
- `transactions.json`
- `branch_logs.txt`

Python orqali:
- CSV → Stg_Customers  
- JSON → Stg_Transactions  
- TXT (regex) → Stg_BranchLogs  

---

### 🥈 **Silver Layer**
Ma’lumotlarni tozalash:

- Noto‘g‘ri yosh → filtr  
- Salbiy summa → ABS  
- Sana → `TRY_CONVERT`  
- Matn → `LTRIM/RTRIM/UPPER`  
- Null qiymatlar → `ISNULL/COALESCE`  

📌 Silver loader: `usp_Load_Silver`

---

### 🥇 **Gold Layer**
Transformatsiya + Fakt/O‘lcham jadvallari:

- `Dim_Date` (2022–2025)
- `Dim_Branch`
- `Dim_Customer` (SCD Type 2 + 6)
- `Fact_Transactions`

📌 Gold loader: `usp_Load_Gold`

---

## 🧠 **SCD Type 2 + Type 6 — Dim_Customer**

Tarixiy o‘zgarishlarni saqlash uchun:

- `CustomerSK`
- `EffectiveStartDate`
- `EffectiveEndDate`
- `IsCurrent`
- `Old_Address`

📌 Protsedura: `usp_UpdateCustomerAddress`

---

## 🤖 **Machine Learning — Bashorat modeli**

`prediction_model.py`:

- SQL’dan Age, Income, TotalAmount ni oladi  
- `LinearRegression` bilan model quradi  
- Natija → `predictions.json`  
- Har bir mijozning **yillik xarajatini bashorat qiladi**

---

## 📊 **Vizualizatsiya — Power BI Dashboard**

Python skript eksport qiladi:

- `branches_for_powerbi.csv`
- `monthly_trend_for_powerbi.csv`
- `income_vs_spend_for_powerbi.csv`

Power BI’da 3 ta asosiy grafik yaratildi:

- 🟦 **Bar Chart** — filiallar bo‘yicha tranzaktsiya soni  
- 📈 **Line Chart** — oylik trend  
- 🔵 **Scatter Plot** — daromad vs bashorat qilingan xarajat  

---

## 📁 **Papka Struktura**

```
bank_project/
│
├── data/
├── sql_scripts/
├── python_scripts/
├── output/
├── PowerBI/
└── README.md
```

---

## 📦 **Yakuniy natijalar**

- ✔ Bronze / Silver / Gold pipeline  
- ✔ Tozalangan va transform qilingan ma’lumotlar  
- ✔ SCD Type 2 ishlaydigan Dim_Customer  
- ✔ Machine learning prediktsiya  
- ✔ Power BI dashboard  
- ✔ SQL Job (02:00) orqali avtomatik ETL  

---

## 🎉 **Xulosa**

Ushbu loyiha orqali **Data Engineering**, **Data Analytics**, **Machine Learning**, **ETL**, **SQL va Power BI** bo‘yicha to‘liq real ish jarayoni amalga oshirildi.

Loyiha professional darajada yakunlandi. 🚀
