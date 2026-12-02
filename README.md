# Task-6: Kəşfiyyat Xarakterli Təhlil (EDA)


## Layihə haqqında

Bu layihə Talora Data Analytics təcrübə proqramının 3-cü həftəsi (Task #6) çərçivəsində hazırlanmışdır. Layihədə application məlumatları üzərində kəşfiyyat xarakterli data analizi (Exploratory Data Analysis — EDA) aparılmış, məlumatların təmizlənməsi, statistik göstəricilərin çıxarılması, anomaliyaların (outlier) aşkarlanması və nəticələrin vizuallaşdırılması həyata keçirilmişdir.


## Layihənin məqsədi

- Məlumat dəstinin ümumi strukturunu, paylanmasını və keyfiyyətini (boş dəyərlər, kənarlaşmalar) qiymətləndirmək
- Ərizələrin aylıq dinamikasını və proqramlar üzrə bölgüsünü vizual qrafiklərlə göstərmək
- Statistik üsullarla (IQR metodu) data içərisindəki anormal yaş dəyərlərini müəyyən etmək
- Nümunə (sample) seçimi üzərində əlavə yoxlamalar apararaq əsas data ilə müqayisəli analiz etmək.


## Həll edilən problemlər

- **Məlumat dəstinin genişləndirilməsi:** Mövcud 100 sətirlik ilkin dataya analiz imkanlarını artırmaq üçün yeni `program` və `age` sütunları əlavə edilərək təmizlənmiş `clean_task6.csv` faylı yaradıldı.

- **Boş dəyərlərin aşkarlanması:** `created_at` sütununda mövcud olan boş (`NaN`) sətirlər müəyyən edildi və ayrıca filtrasiya olunaraq yoxlanıldı.

- **Anomaliyaların (Outlier) tapılması:** `age` sütununa daxil edilmiş kənar yaş göstəriciləri həm vizual (Boxplot), həm də riyazi (IQR) üsulla aşkarlandı.


## Nümunə üzərində test və yoxlama (Sample Analysis)

Əsas datanın davranışını daha kiçik kəsimdə test etmək üçün 30 sətirlik təsadüfi nümunə (`sample30`) ayrıldı və üzərində aşağıdakı yoxlamalar aparıldı:
- `sample30` daxilində sütunlar üzrə boş dəyərlərin (`isnull().sum()`) yoxlanılması
- Nümunə dəstindəki `age` sütunu üçün kvartillərin ($Q_1, Q_3$) və kvartillərarası diapazonun ($IQR = Q_3 - Q_1$) hesablanması
- Aşağı və yuxarı sərhədlərdən kənara çıxan outlier yaş dəyərlərinin filtrlənib çıxarılması



## Məlumat dəsti (Dataset)

Layihədə 100 sətirdən ibarət sintetik ərizə məlumatları (`clean_task6.csv`) istifadə olunmuşdur. 

Əsas sütunlar:
- `id` — müraciətçinin unikal identifikatoru
- `status` — müraciətin cari vəziyyəti
- `created_at` — müraciətin yaradılma tarixi (bəzi sətirlərdə boş dəyərlər mövcuddur)
- `program` — müraciət edilən proqram istiqaməti
- `age` — müraciətçinin yaşı 

(test məqsədilə kənar göstəricilər əlavə edilmişdir).



## Hesablanan göstəricilər və vizuallaşdırmalar

- **Təsviri statistika:** Bütün ədədi və kateqorik sütunlar üzrə ümumi statistik xülasə (`describe()`)

- **Tezlik bölgüsü:** Kateqorik sütunlar (`status`, `program`) üzrə dəyərlərin sayı (`value_counts()`)

- **Çatışmayan məlumatlar:** Hər bir sütun üzrə boş dəyərlərin cəmi və `created_at` dəyəri boş olan sətirlərin siyahısı

- **IQR Outlier hesabı:** `sample30` üzrə $Q_1$, $Q_3$, $IQR$, alt sərhəd ($Q_1 - 1.5 \times IQR$) və üst sərhəd ($Q_3 + 1.5 \times IQR$) dəyərləri;

- **Qrafiklər:**
    -Aylar üzrə müraciət sayını göstərən sütunlu diaqram (**Bar Chart**)
    -Yaş paylanmasını və kənarlaşmaları göstərən qutu diaqramı (**Boxplot**).



## İstifadə olunan alətlər

- **Python** — əsas proqramlaşdırma dili
- **pandas** — məlumatların yüklənməsi, təmizlənməsi, filtrasiyası və statistik hesablamalar
- **Matplotlib** — bar chart və boxplot vizuallaşdırmalarının qurulması
- **Jupyter Notebook / VS Code** — kodların yazılması və icrası.

## Layihə strukturu
```
task_6/
├── .ipynb_checkpoints/
│   └── eda_analysis-checkpoint.ipynb
|
├── .jupyter/
├── data/
│   ├── clean.csv
│   ├── clean_tas6.csv
│   └── sample30.csv
├── reports/
│   ├── figures/
│   │   ├── aylar_uzre_paylanma.png
│   │   ├── istiqametlerarasi_ferq_boxplot.png
│   │   ├── yas_boxplot,png
│   │   └── yas_histogrami.png
│   └── summary.md
├── screenshots/
│   ├── bos_deyerler.png
│   ├── program_median.png
│   ├── status_sayi.png
│   └── umumi_statistika.png
├── Data_Dictionary.md
└── README.md
```

## Qeyd

Bu layihə tədris və praktiki təcrübə məqsədilə hazırlanmışdır. İstifadə olunan məlumat dəsti anonimləşdirilmiş/sintetik əsaslıdır və nəticələr EDA iş axınının (workflow) nümayişi üçün nəzərdə tutulmuşdur.
