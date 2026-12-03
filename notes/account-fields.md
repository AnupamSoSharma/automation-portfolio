# New Account Data Fields – Brokerage (study notes)

| Field | Why needed | Example  |
|---|---|---|
| Account_ID | Unique ID | ACC1001 |
| Client_Name | Rule 4512 / CIP | Maria Lopez |
| Date_of_Birth | CIP, legal age | 1985-04-12 |
| Address | Rule 4512 / CIP | 12 Main St, Jersey City, NJ |
| SSN_Provided (Y/N) | Rule 4512 / CIP | Y |
| ID_Verified (Y/N) | CIP | Y |
| Account_Type | Individual / Joint / IRA / Trust | IRA |
| Advisor_ID | Rep responsible (4512) | ADV07 |
| Occupation_Employer | Rule 4512 | Teacher / JC Schools |
| Works_at_Other_BD (Y/N) | Rule 4512 | N |
| Annual_Income | Suitability | 85000 |
| Net_Worth | Suitability | 250000 |
| Risk_Tolerance | Suitability | Moderate |
| Investment_Objective | Suitability | Growth |
| Trusted_Contact (Y/N) | Rule 4512 | N |
| Principal_Approved (Y/N) | Account accepted (4512) | Y |
| Open_Date | Tracking | 2026-11-02 |

## Exception rules (NIGO checks) – to automate in Alteryx
1. SSN_Provided = N → "Missing SSN"
2. ID_Verified = N → "CIP not verified"
3. Age < 18 on Open_Date → "Not legal age"
4. Principal_Approved = N → "Missing principal approval"
5. Trusted_Contact = N → "Request trusted contact" (warning only)
6. Income, Net_Worth or Risk_Tolerance blank → "Suitability incomplete"
7. (My rule) ...
