# Agricultural Dosage Calculator (MVP)

> A robust prototype ensuring calculation consistency and input validation for agricultural field operations.

![System Interface Preview](assets/interface-preview.png)

## 🎯 The Problem
Field technicians were facing data inconsistency issues when calculating product dosages. The previous workflow relied on unprotected spreadsheets that suffered from:
- **Formula distortion** across different Operating Systems (Windows/macOS/Linux).
- **Human error** due to lack of input validation.
- **Broken references** caused by accidental editing of core data.

## 💡 The Solution
I developed a **Minimum Viable Product (MVP)** using a **Separation of Concerns** architecture within a spreadsheet environment to validate the logic before full software implementation.

The solution features:
- **Frontend/Backend Separation:** User Interface is isolated from Data and Calculation logic.
- **Input Validation:** Strict typing and range checking (preventing negative numbers or text in calculation fields).
- **Environment Agnostic:** References standardized to prevent `#NAME?` or `#REF!` errors across LibreOffice and Excel.
- **Security:** Locked calculation layer to prevent accidental formula corruption.

## 🛠️ Architecture (MVC Pattern applied to Spreadsheet)
- **Model (Hidden):** Database of products, dosages per liter, and application rates per hectare.
- **View (Interface):** Clean UI with dropdowns and validated input fields. No visible formulas.
- **Controller (Calculation):** Intermediate hidden layer processing inputs and returning results to the View.

## 🚀 Next Steps
This MVP successfully standardized the process. The project is now moving towards:
- [ ] Migration to a Java/Swing Application.
- [ ] Implementation of a local database (SQLite).
- [ ] Mobile version for field usage.

## 👤 Author
Rodrigo Fratin Medina
*Analyst & Developer in Training*