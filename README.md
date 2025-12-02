# Medical Data Visualizer

## 📌 Project Description
This project analyzes medical examination data using **Pandas**, **Seaborn**, and **Matplotlib**.  
The dataset was collected during medical checkups and includes body measurements, blood test results, and lifestyle choices.  
The goal is to explore the relationship between cardiovascular disease (`cardio`) and factors such as body weight, blood pressure, cholesterol, glucose, smoking, alcohol intake, and physical activity.

---

## 📂 Files
- **medical_examination.csv**: The dataset file.
- **medical_data_visualizer.py**: Contains the functions for visualization and data processing.
- **main.py**: Used to run the project locally and test outputs.
- **test_module.py**: Unit tests to verify correctness of the project.

---

## 🧾 Dataset Description
| Column       | Type        | Values |
|--------------|-------------|--------|
| age          | Objective   | Age in days |
| height       | Objective   | Height (cm) |
| weight       | Objective   | Weight (kg) |
| gender       | Objective   | Gender code |
| ap_hi        | Examination | Systolic blood pressure |
| ap_lo        | Examination | Diastolic blood pressure |
| cholesterol  | Examination | 1: normal, 2: above normal, 3: well above normal |
| gluc         | Examination | 1: normal, 2: above normal, 3: well above normal |
| smoke        | Subjective  | 0: non-smoker, 1: smoker |
| alco         | Subjective  | 0: does not drink, 1: drinks |
| active       | Subjective  | 0: inactive, 1: active |
| cardio       | Target      | 0: no cardiovascular disease, 1: has cardiovascular disease |

---

## ⚙️ Steps Implemented
1. **Load the dataset** from `medical_examination.csv`.
2. **Add an `overweight` column**:
   - Calculate BMI = weight / (height in meters)^2.
   - If BMI > 25 → `overweight = 1`, else `overweight = 0`.
3. **Normalize cholesterol and glucose**:
   - If value = 1 → set to 0 (good).
   - If value > 1 → set to 1 (bad).
4. **Categorical Plot**:
   - Use `sns.catplot()` to show counts of cholesterol, gluc, smoke, alco, active, and overweight split by `cardio`.
5. **Heatmap**:
   - Clean data by removing invalid entries (e.g., diastolic > systolic, extreme height/weight).
   - Compute correlation matrix and visualize with `sns.heatmap()`.

---

## 📊 Outputs
- **Categorical Plot**: Displays counts of good/bad outcomes for lifestyle and health indicators, split by cardiovascular disease presence.
- **Heatmap**: Shows correlations between all variables after cleaning the dataset.

---

## ▶️ Running the Project
To run locally:
```bash
python main.py
