# uber-rides-eda
Exploratory data analysis of Uber trip data — cleaning, feature engineering, and visualization using Python (pandas, matplotlib, seaborn), with data staged via Power BI.

🚕 Uber Rides — Where Are We Actually Going?

Every Uber trip tells a small story — a meeting across town, a quick pickup, a late-night ride home. This project digs into a real Uber trip log to find the patterns hiding underneath: when people ride, why they ride, and how far they go.

🔍 The Question

If you handed me a spreadsheet of Uber trips with no context, could I tell you how this person/business actually moves? That's the challenge this project tackles.

🛠️ The Pipeline

This wasn't just "load CSV, make chart." It's a full mini data pipeline:

Raw data (Kaggle) → Cleaned & staged in Power BI → Exported to Excel → 
Deep-dive EDA in Python (pandas, matplotlib, seaborn)

Going through Power BI first meant the dataset was already structured before a single line of Python was written — closer to how real analytics workflows actually look.

📊 What's in the Data

Trip-level records with timestamps, category (Business/Personal), origin & destination, distance, and purpose — plus engineered time features (Year, Month, Day, Hour) for deeper time-based analysis.

ColumnWhat it tells usSTART_DATE / END_DATEWhen the trip happenedCATEGORYBusiness or PersonalSTART / STOPWhere it began and endedMILESHow farPURPOSEWhy (e.g. Meeting)Hour / MonthWhen, at a finer grain

🧹 What I Actually Did

Cleaned the mess: hunted down missing values, killed duplicates, fixed data types
Engineered new signal: calculated trip duration and average speed from raw timestamps + distance — the dataset didn't hand these to me, I had to build them
Asked the data questions:

When do people actually ride — which hours, which months?
Business trips or personal — which dominates, and how do they differ in distance?
Where do most trips start and end?
Do distance and duration move together the way you'd expect?


📸 The Findings, Visually
<img width="452" height="302" alt="image" src="https://github.com/user-attachments/assets/a8c6dc6b-afa5-4d06-b1fe-9ef401e74376" />
<img width="860" height="364" alt="image" src="https://github.com/user-attachments/assets/f13905fb-0bef-4d68-87fc-bd246de0fe90" />
<img width="704" height="350" alt="image" src="https://github.com/user-attachments/assets/883d5e76-6fec-41f8-a328-c8f78c3bb760" />
<img width="1410" height="703" alt="image" src="https://github.com/user-attachments/assets/f352876d-1f57-432d-8407-b547135d0a78" />
<img width="1550" height="774" alt="image" src="https://github.com/user-attachments/assets/0c6f37b9-9224-4169-a00d-ab9329cccbe2" />
<img width="620" height="451" alt="image" src="https://github.com/user-attachments/assets/4bb07ef0-ff92-4dc6-9c1c-abd470f4d78f" />
<img width="727" height="358" alt="image" src="https://github.com/user-attachments/assets/d367b68b-b47a-492f-8cb0-eaa4222321f2" />

💡 What I Learned

(This is the section worth spending real time on — write 2-3 sentences on the single most surprising or useful thing you found. e.g. "Most trips cluster in a narrow morning window, suggesting a fairly routine commute pattern rather than random usage.")

🧰 Built With

Power BI · Python · pandas · numpy · matplotlib · seaborn · Jupyter Notebook

📁 In This Repo


Uberdataanalysis.ipynb — the full analysis, start to finish
Uber_Dataset.xlsx — the dataset
images/ — exported charts
