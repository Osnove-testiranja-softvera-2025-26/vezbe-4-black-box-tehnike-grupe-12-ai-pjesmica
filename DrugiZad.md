# QA Test Case Specification: Packaging Value Calculation

**Prompt Provided:**
Context: A company for the sale of IT equipment
Objective: Equivalence class that calculates the value of age and packaging relative to the value of the package
1) 1 - 1500 Output: 195din representative: 750
2) 1501 - 5000 Output: 295din representative: 2345
3) >=5001 Output: 0din representative: 5678
Valid equivalence classes: Integer positive numbers (5647)
Invalid equivalence classes: Negative numbers (-34), decimal numbers (3.4), letters (hex)

---

## Equivalence Class Table

| Partition | Input Range | Expected Output | Test Data (Rep) | Class Type |
| :--- | :--- | :--- | :--- | :--- |
| Low Value | 1 - 1500 | 195 din | 750 | Valid |
| Mid Value | 1501 - 5000 | 295 din | 2345 | Valid |
| High Value | >= 5001 | 0 din | 5678 | Valid |
| Negative | < 0 | Error | -34 | Invalid |
| Decimal | x.y | Error | 3.4 | Invalid |
| Alphanumeric| String | Error | hex | Invalid |