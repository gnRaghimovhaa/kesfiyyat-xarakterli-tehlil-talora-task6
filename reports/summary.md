# Kəşfiyyat xarakterli təhlil (EDA) Summary

## Dataset icmalı

Təmizlənmiş və yeni sütunlarla genişləndirilmiş (`clean_task6.csv`) və 30 sətirlik test nümunəsi (`sample30.csv`) üzərində kəşfiyyatçı məlumat analizi aparıldı.

### Sətir və sütun strukturu

Əsas dataset 100 sətir və 6 sütundan (`application_id`, `created_at`, `status`, `score`, `program`, `age`) ibarətdir. Nümunə yoxlaması üçün əlavə olaraq 30 sətirlik `sample30.csv` faylı yaradıldı.

### Boş dəyərlər (Missing Values)

`isnull().sum()` yoxlaması zamanı `created_at` sütununda boş dəyərlərin mövcud olduğu aşkarlandı və boş tarixli sətirlər ayrıca filtrlənərək təhlil edildi. Digər sütunlarda boş dəyər qeydə alınmadı.

### Statistik göstəricilər və paylanma

Ədədi dəyişənlər (`score` və `age`) üzrə ümumi təsviri statistika (orta, median, minimum, maksimum, standart meyl) və `program` istiqamətləri üzrə median dəyərlər hesablandı. `status` sütunu üzrə müraciət sayları qruplaşdırıldı, aylar üzrə müraciət paylanması və yaş göstəriciləri qrafiklərlə vizuallaşdırıldı.

### Kənar dəyərlər (Outliers)

`age` sütununda IQR (Interquartile Range) metodu tətbiq edilərək ekstremal yaş göstəriciləri müəyyən edildi. Həm 100 sətirlik əsas dataset, həm də 30 sətirlik `sample30.csv` nümunəsi üzərində kənar dəyərlər boxplot qrafiki və statistik sərhədlərlə təsdiqləndi.

## Fakt və Fərziyyə Ayrımı

- **Fakt 1 (İstiqamətlərarası fərqlər):** `program` sütunu üzrə hesablanan median göstəricilər və `istiqametlerarasi_ferq_boxplot.png` qrafiki istiqamətlər arasında `score` və yaş paylanmasının fərqli olduğunu göstərir.

  - **Fərziyyə 1:** Bəzi texniki istiqamətlərə (məsələn, Data Analytics) daha təcrübəli və ya hazırlıqlı namizədlərin müraciət etməsi nəticələrin yüksək olmasına səbəb ola bilər.

- **Fakt 2 (Zaman üzrə paylanma):** `aylar_uzre_paylanma.png` qrafikinə əsasən, müraciətlərin sayı aylar üzrə bərabər paylanmayıb və müəyyən aylarda artım müşahidə olunur.
  
  - **Fərziyyə 2:** Müraciət artımı tədris və ya təcrübə proqramlarının qəbul elanlarının aktivləşdiyi dövrlərlə əlaqəli ola bilər.

- **Fakt 3 (Yaş üzrə kənar dəyərlər):** `yas_boxplot.png` qrafiki və IQR hesablaması `age` sütununda normal aralıqdan kənara çıxan ekstremal dəyərlərin mövcud olduğunu təsdiqləyir.
  
  - **Fərziyyə 3:** Bu kənar dəyərlər ya karyerasını dəyişən daha yuxarı yaşlı real namizədləri, ya da qeydiyyat zamanı edilən daxiletmə xətasını əks etdirir.

## Əsas Tapıntılar və Məhdudiyyətlər

1. **Yaş paylanması və kənar dəyərlər (Outliers):**
   - **Əsaslandırma:** `yas_histogrami.png` və `yas_boxplot.png` qrafikləri əksər namizədlərin gənc yaş qrupunda cəmləşdiyini, lakin IQR sərhədlərindən kənara çıxan ekstremal yaş dəyərlərinin olduğunu göstərir. Bu dəyərlər avtomatik silinməyib, mümkün real müraciət halları kimi saxlanılıb.
   - **Məhdudiyyət:** Dataset sintetik olduğu və cəmi 100 sətirdən ibarət olduğu üçün kənar dəyərlərin real insan xətası, yoxsa təsadüfi generasiya nəticəsi olduğunu dəqiq ayırd etmək mümkün deyil.

2. **İstiqamətlər üzrə qiymət fərqləri:**
   - **Əsaslandırma:** `program_median.png` cədvəli və `istiqametlerarasi_ferq_boxplot.png` qrafiki hər istiqamət üzrə median `score` dəyərlərinin və yayılma genişliyinin fərqləndiyini sübut edir.
   - **Məhdudiyyət:** Hər bir `program` kateqoriyasına düşən müraciət sayı az olduğu üçün kiçik nümunə ölçüsü medianın stabilliyinə təsir göstərə bilər.

3. **Zaman üzrə müraciət dinamikası və boş tarixlər:**
   - **Əsaslandırma:** `aylar_uzre_paylanma.png` qrafiki aylıq müraciət aktivliyini əks etdirir, `bos_deyerler.png` isə `created_at` sütununda boş dəyərlərin qaldığını göstərir.
   - **Məhdudiyyət:** `created_at` dəyəri boş olan sətirlər aylıq qruplaşdırmaya daxil edilmədiyi üçün zaman üzrə paylanma ümumi müraciətlərin 100%-ni əhatə etmir.


## Nəticə

Kəşfiyyatçı data analizi mərhələsi uğurla tamamlandı. Datasetin statistik paylanması, boş tarix qeydləri, istiqamətlər üzrə fərqlər və IQR əsaslı kənar dəyərlər müəyyən edilərək qrafik və cədvəllərlə sənədləşdirildi.
