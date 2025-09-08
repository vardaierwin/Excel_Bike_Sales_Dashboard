# 📘 Extended Description (English)
## 🏢 Dashboard Purpose & Structure
The **Bike Sales Dashboard** is a data visualization tool designed to analyze customer demographics and purchasing behavior for a fictional bike sales company. Built using a spreadsheet application (Excel), it consolidates key metrics such as income, age brackets, commute distance, marital status, region, education, and bike purchase counts. The dashboard leverages raw data processing, data cleaning, and advanced charting to provide actionable insights for sales and marketing strategies.

The structure is interactive, featuring slicers for dynamic filtering and a clean layout to highlight trends in customer profiles and purchasing patterns.

## 🗃️ Data Components Overview
* **Raw Data**
Contains initial customer data including marital status, region, education, gender, age, income, commute distance, and purchase status (Yes/No).

* **Processed Data**
Derived from raw data after cleaning, filtering, and categorization (age into brackets, gender coded as Male/Female).

* **Visual Elements**
- **Average Income Per Purchase**: Bar chart comparing income by gender and purchase status.
- **Customer Age Bracket**: Line chart showing purchase counts across age groups (Young, Middle Age, Old).
- **Customer Commute**: Line chart illustrating commute distance distribution by gender.
- **Count of Purchased Bike**: Bar chart for purchase frequency.
- **Slicers**: Interactive filters for Marital Status, Region, Education, Gender, Age Brackets, Purchased Bike, and Commute Distance.

## ⚙️ Development Process
### ✅ Data Preparation
- **Copy of Raw Data**: Imported initial dataset for analysis.
- **Data Cleaning**: Removed inconsistencies, handled missing values, and ensured data integrity.
- **Filter Data Overview**: Applied filters to focus on relevant subsets (active customers).
- **Remove Duplicates**: Eliminated redundant entries to maintain accuracy.
- **Find and Replace**: Standardized gender coding (M to Male, F to Female).
- **Age - Age Brackets**: Categorized ages into Young (0-30), Middle Age (30-60), and Old (60+) using IF statements.

#### 📊 Chart Creation
- **Average Income Per Purchase**: Bar chart with income averages for Male/Female, split by purchase status (Yes/No).
- **Customer Commute**: Line chart plotting commute distance (0-1, 1-2, 2-5, 5-10, >10 miles) by gender.
- **Customer Age Bracket**: Line chart tracking purchase counts across age brackets by purchase status.

#### 🖥️ Dashboard Building
- **Creating Header**: Added "Bike Sales Dashboard" title with a distinctive orange design.
- **Alignment**: Arranged charts and slicers for a balanced, professional layout.
- **Change Design**: Applied a dark theme with contrasting colors for readability.
- **Insert Slicer**: Integrated interactive filters for dynamic data exploration.
- **Final Thoughts**: Reviewed dashboard for usability, ensuring insights are easily accessible for decision-making.

# 📗 Extended Description (magyarul)
## 🏛️ Dashboard célja és szerkezete
A **Bike Sales Dashboard** egy adatvizualizációs eszköz, amelyet egy fiktív kerékpárértékesítő cég ügyfél-demográfiai és vásárlási szokásainak elemzésére terveztek. Egy táblázatkezelő alkalmazás (pl. Excel) segítségével készült, amely kulcsfontosságú mutatókat, például jövedelmet, korcsoportokat, ingázási távolságot, családi állapotot, régiót, végzettséget és kerékpárvásárlási számokat egyesít. A Dashboard a nyers adatfeldolgozást, tisztítást és fejlett diagramkészítést használja az értékesítési és marketingstratégiákhoz szükséges betekintések biztosítására.

A szerkezet interaktív, szeletezőkkel (slicerek) dinamikus szűrésre alkalmas, és tiszta elrendezéssel hangsúlyozza az ügyfélprofilok és vásárlási minták trendjeit.

## 🗃️ Adatkomponensek összefoglalása
* **Nyers adatok**
Tartalmazza az ügyfelek kezdeti adatait: családi állapot, régió, végzettség, nem, kor, jövedelem, ingázási távolság és vásárlási státusz (Igen/Nem).

* **Feldolgozott adatok**
A nyers adatokból származik a tisztítás, szűrés és kategorizálás (pl. korcsoportok, nemek kódolása Férfi/Nő) után.

* **Vizuális elemek**
- **Jövedelem átlag vásárlásonként**: Oszlopdiagram a nemek és vásárlási státusz szerinti jövedelem-átlagokkal.
- **Ügyfél korcsoport**: Vonal diagram a vásárlási számok korcsoportok (Fiatal, Középkorú, Idős) szerinti eloszlásával.
- **Ügyfél ingázás**: Vonal diagram az ingázási távolság (0-1, 1-2, 2-5, 5-10, >10 mérföld) nemek szerinti megoszlásával.
- **Vásárolt kerékpárok száma**: Oszlopdiagram a vásárlási gyakoriságról.
- **Szeletelők**: Interaktív szűrők a családi állapot, régió, végzettség, nem, korcsoportok, vásárolt kerékpár és ingázási távolság számára.

## ⚙️ Fejlesztési folyamat
### ✅ Adat-előkészítés
- **Nyers adat másolata**: Az eredeti adatkészlet importálása elemzés céljából.
- **Adattisztítás**: Inkonzisztenciák eltávolítása, hiányzó értékek kezelése, adatintegritás biztosítása.
- **Adatok szűrése áttekintéshez**: Szűrők alkalmazása a releváns alhalmazokra (pl. aktív ügyfelek).
- **Duplikátumok eltávolítása**: Redundáns bejegyzések törlése a pontosság érdekében.
- **Keresés és csere**: Nemek standardizálása (M → Férfi, F → Nő).
- **Kor - Korcsoportok**: Korszakok kategorizálása Fiatal (0-30), Középkorú (30-60), Idős (60+) IF utasításokkal.

#### 📊 Diagramkészítés
- **Jövedelem átlag vásárlásonként**: Oszlopdiagram a Férfi/Nő jövedelem-átlagokkal, vásárlási státusz (Igen/Nem) szerint.
- **Ügyfél ingázás**: Vonal diagram az ingázási távolság (0-1, 1-2, 2-5, 5-10, >10 mérföld) nemek szerinti eloszlásával.
- **Ügyfél korcsoport**: Vonal diagram a vásárlási számok korcsoportok szerinti eloszlásával vásárlási státusz szerint.

#### 🖥️ Műszerfal építése
- **Fejléc készítése**: "Bike Sales Dashboard" cím hozzáadása narancssárga dizájnnal.
- **Igazítás**: Diagramok és slicerek elrendezése kiegyensúlyozott, professzionális kinézet érdekében.
- **Dizájnváltoztatás**: Sötét téma alkalmazása kontrasztos színekkel a olvashatóságért.
- **Szeletelő beszúrása**: Interaktív szűrők integrálása a dinamikus adatfeltáráshoz.
- **Végső gondolatok**: A Dashboard használhatóságának áttekintése, biztosítva az könnyen hozzáférhető betekintéseket a döntéshozatalhoz.
