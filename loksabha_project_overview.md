# Lok Sabha Members Data Verification Project

## 1. Overview

This project is designed to **verify data of Lok Sabha Members** automatically. We fetch the official data from **NIC (National Informatics Centre)** and compare it with the **Sansad portal API data** to ensure accuracy.  

Automation helps us avoid manual checks and quickly find mismatches between the NIC data and API responses. **Important:** We are comparing using **API responses**, not scraping the website manually.

---

## 2. DRY Principle

**DRY (Don’t Repeat Yourself)** principle means writing code in a way that **reuses logic instead of duplicating it**.  

- Example in this project: Instead of writing separate code to extract each field for every MP, we use loops and functions to fetch all details dynamically.  
- Impact: Less code, easier maintenance, fewer errors, and faster updates.

---

## 3. Brooks’ Law

**Brooks’ Law** states: *“Adding manpower to a late software project makes it later.”*  

- In our project, this teaches us **not to manually add too many people for small repetitive tasks**.  
- Automation (via Robot Framework and API calls) reduces human dependency and speeds up work without adding confusion or delays.

---

## 4. Why This Project is Important

- **Accuracy:** Ensures official data matches across sources (NIC vs API).  
- **Efficiency:** No manual checks needed; the system automatically verifies details.  
- **Maintainability:** Easy to update and extend because of the DRY principle.  
- **Insight:** Quickly identifies mismatches and errors.  
- **Visual Clarity:** HTML report provides easy-to-read visual verification of results.

---

## 5. How the Project Works

1. **Login to Environment:**  
   - Opens the chosen environment (`devportal` or `v2`).  (robot -v env:v2 lokSabha.robot )

   - Logs in automatically using NIC authentication.

2. **Fetch Data from NIC:**  
   - Retrieves personal details of MPs (party, father/mother name, state, DOB, etc.).  
   - Cleans and standardizes the data (e.g., lowercase, stripping unnecessary spaces).

3. **Fetch Data from Sansad Portal via API:**  
   - Uses the official **Sansad API** to get positions held and other profile details.  
   - Each MP is identified using the `mpno` (MP number) from the URL.  
   - **Important:** Data is compared with the **API response**, not the website content.

4. **Compare Data and Generate Reports:**  
   - Compares NIC data with Sansad API data field by field.  
   - Generates **CSV** (`loksabhadatacheck.csv`) and **HTML** (`loksabhadatacheck.html`) reports.  
   - Matches are shown in **green** and mismatches in **red** for easy visual verification.

---

## 6. Example Output

**HTML Report Example:**

| RowNum | MP.NO | NAME                              | TEST_STATUS | ACTUAL_PARTY_Npi | EXPECTED_PARTY_Sansad |
|--------|-------|----------------------------------|------------|-----------------|----------------------|
| 1      | 5640  | Shri Aashtikar Patil Nagesh Bapurao | FAIL       | shiv sena       | shiv sena             |
| 2      | 5621  | Shri Rahul Sharma                 | PASS       | congress        | congress              |

- Green text = Data matches  
- Red text = Data mismatch  

Reports are **fully visual** (HTML) and also stored in CSV for detailed row-by-row data.

---

## 7. Code Reusability

- Loops and dictionaries are used to handle repetitive extraction tasks.  
- Keywords in Robot Framework make code modular.  
- This allows easier updates when API response format changes or new fields are added.

---

## 8. Your Role

In this project, your main focus is **code improvement**:

- Making existing code more **reusable and modular**.  
- Improving **efficiency and stability** of tests.  
- Reducing manual intervention by handling **login, waits, and data extraction** more effectively.  
- Ensuring reports (CSV/HTML) are **correctly generated and easy to understand**.  

You are **not scraping the website manually**, everything is automated via **API calls** and Robot Framework scripts.

---

## 9. Summary

This project ensures **official data is accurate, automated, and easily verifiable**. By using DRY principles and APIs:

- Work is faster and less error-prone.  
- Mismatches are clearly identified.  
- The codebase is maintainable and reusable.  

Your role focuses on **enhancing code efficiency, improving stability, and maintaining clear, automated reporting**.
