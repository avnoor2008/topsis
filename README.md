# Title: TOPSIS Web Application

---

## 1. Methodology
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4fa6eb4e-55b3-430a-9f2e-6b7a2ac98e58" />


---

## 2. Description

- **Input Type:** CSV file containing alternatives and criteria values  
- **Decision Method:** TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)  
- **User Inputs:**  
  - Weights (comma-separated)  
  - Impacts (+ or -)  
  - Email ID  
- **Output:**  
  - CSV file with TOPSIS score and rank  
- **Platform:** Web-based (Flask)

---

## 3. Input / Output

### Sample Input
- CSV file with numeric criteria
- Weights: `1,1,1,1`
- Impacts: `+,+,-,+`

### Sample Output

| Alternative | Topsis Score | Rank |
|------------|--------------|------|
| A1         | 0.82         | 1    |
| A2         | 0.65         | 2    |
| A3         | 0.41         | 3    |

---


## 5. Author

Avnoor Kamboj


