## 1️⃣ Task 1: Data Cleaning & Feature Engineering ([01_data_cleaning.ipynb](https://github.com/AmrWahbaQC/titanic_project/blob/acd85537ba338b43da94c44bdee307b89b0fa71b/notebooks/01_data_cleaning.ipynb)) (Amr Rashwan)
مش محتاجة شرح بس ماشي
- هتشوف ال missing data و تتأكد أن مافيش duplicates
- تعوض القيم الناقصة في ال age عن طريق حساب ال median لكل فئة حسب النوع و درجة التذكرة sex & pclass و تملا ال Embarked بال mode
- تطلع features جديدة زي FamilySize = SibSp + Parch + 1 و Is Alone و HasCabin و اللقب Title: Mr, Mrs, Miss, Master, Rare من عمود الاسم
- تحفظ الداتا النهائية النضيفة في مسار [data/processed/titanic_clean.csv](https://github.com/AmrWahbaQC/titanic_project/tree/acd85537ba338b43da94c44bdee307b89b0fa71b/data/processed)
## 2️⃣ Task 2: Demographic Analysis ([02_demographics_eda.ipynb](https://github.com/AmrWahbaQC/titanic_project/blob/acd85537ba338b43da94c44bdee307b89b0fa71b/notebooks/02_demographics_eda.ipynb)) (Youssef Roshdy)
عايزين نختبر مقولة النساء و الأطفال أولا و نشوف هل السفر مع العيلة كان بيساعد على النجاة ولا بيعطلها
- احسب نسب النجاة حسب ال sex و ال age لفئات senior , adult teen, child و شوف نسبة نجاة كل فئة
- حلل تأثير ال familiy size و هل الشخص المسافر لوحده is alone على فرصة نجاى اعلى؟ يعني العيلة الكبيرة اعلى من الفرد الواحد ولا لا
- توثق أهم الملاحظات اللي طلعت بيها في ال Markdown 
## 3️⃣ Task 3: Socio-Economic Analysis ([03_socioeconomic_eda.ipynb](https://github.com/AmrWahbaQC/titanic_project/blob/acd85537ba338b43da94c44bdee307b89b0fa71b/notebooks/03_socioeconomic_eda.ipynb)) — [Amr Elsikilly]
عايزين نعرف هل الفلوس و مستوى التذكرة و مكان الركوب فرقوا في مين عاش و مين غرق ولا لا
- تقارن ال survival rates بين درجات التذاكر التلاتة الاولى و التانية و التالتة
- ترسم توزيع اسعار التذاكر ال fares بين الناس الي نجت و الي غرقت باستخدام ال box plots  violin plots مثلا يعني شوف الأنسب لشغلك
- حلل نسبة النجاة حسب الميناء الي الركاب طلعوا منه
- اكتب في ال markdown تحت كل رسمة احنا استنتجنا ايه من الرسمة دي
## 4️⃣ Task 4: Statistical Hypothesis Testing ([04_statistical_tests.ipynb](https://github.com/AmrWahbaQC/titanic_project/blob/acd85537ba338b43da94c44bdee307b89b0fa71b/notebooks/04_statistical_tests.ipynb)) (Omar Bekhit)
هتثبت بالإحصاء أن استنتاجات يوسف و السقيلي صح
- هتعمل Chi-Square X^2 Test لل Categorical Variables زي sex, pclass, Embarked قصاد ال survived علشان نعرف فيه علاقة حقيقية بينهم ولا لا
- اعمل Mann-Whitney U او T-Test حسب الأنسب علشان تقارن متوسطات و أرقام ال age , سعر التذكرة fare بين الناجين و الي غرقوا
- تعمل جدول ملخص في الآخر فيه (Test Statistic) والـ p-value
## 5️⃣ Task 5: Predictive Modeling & Project Integration ([05_modeling.ipynb](https://github.com/AmrWahbaQC/titanic_project/blob/acd85537ba338b43da94c44bdee307b89b0fa71b/notebooks/05_modeling.ipynb)) (Amr Wahba)