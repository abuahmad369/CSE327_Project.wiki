# 🧪 Unit Test Report: নিবন্ধিত ভোটার তালিকা (TEST VERSION)

**Environment:** Local DOM, Mock Data (No Database)  
**Test Date:** 2025-12-03  
**Tested By:** Shaiful Alam(SAL)  

**Notes:**  
- All actions are local; no database integration tested.  
- For real deployment, tests should be extended with Supabase API integration.

---

# 1. Render Voters Table

**Test Case:** Render all voters in table with correct data.

| Voter Name       | Email              | Student ID | Election Selected        | Approved | Banned | Result |
|-----------------|------------------|-----------|-------------------------|----------|--------|--------|
| রহিম উদ্দিন      | rahim@example.com | 2134001   | Campus Election 2025    | ✅ Yes   | ❌ No  | PASS   |
| করিমা আক্তার     | karima@example.com| 2134002   | None                    | ❌ No    | ❌ No  | PASS   |
| সাজিদ হোসেন      | sajid@example.com | 2134003   | Hall Union Election     | ❌ No    | ✅ Yes | PASS   |

**Status Message:** PASS: Voters table rendered successfully.

---

## 2. Save Voter Data

**Test Case:** Update election, approval, and banned status for a voter.

| Action | Voter Name       | Field Updated          | Expected Value               | Result |
|--------|-----------------|-----------------------|------------------------------|--------|
| Save   | করিমা আক্তার     | election_id           | E2                           | PASS   |
| Save   | করিমা আক্তার     | is_approved           | true                         | PASS   |
| Save   | করিমা আক্তার     | is_banned             | false                        | PASS   |

**Status Message:** PASS: ভোটারের তথ্য সফলভাবে সংরক্ষিত হয়েছে!

---

## 3. Delete Voter

**Test Case:** Remove a voter from the table.

| Action | Voter Name       | Expected Table Count | Result |
|--------|-----------------|-------------------|--------|
| Delete | সাজিদ হোসেন      | 2                 | PASS   |

**Status Message:** PASS: ভোটার সফলভাবে মুছে ফেলা হয়েছে!

---

## 4. Error Handling

**Test Case:** Save or delete a voter that does not exist.

| Action         | Voter ID | Expected Status Message                | Result |
|----------------|----------|---------------------------------------|--------|
| Save           | V999     | FAIL: ভোটার পাওয়া যায়নি!             | PASS   |
| Delete         | V999     | FAIL: মুছতে ব্যর্থ — ভোটার পাওয়া যায়নি! | PASS   |

---
# 5. Unit code segment

<img alt="voter delete function" src="https://github.com/user-attachments/assets/cc107a2c-a4c1-47b5-94cc-07b9c1863f91" />



## Report

<img alt="1" src="https://github.com/user-attachments/assets/b85d3c9b-5a7b-4339-b5be-f65652f786d9" />
<img alt="2" src="https://github.com/user-attachments/assets/3e14334d-0d49-48bf-a2cd-b9d60150b80a" />
<img alt="3" src="https://github.com/user-attachments/assets/3f54b337-a2dd-47e4-b636-53fd02d5377b" />




- Total Tests: 10  
- Passed: 10  
- Failed: 0  

**Conclusion:**  
All unit tests for the local mock voter management functions have passed. The UI correctly renders the table, updates voter data, deletes voters, and handles errors properly.  

**Notes:**  
- All actions are local; no database integration tested.  
- For real deployment, tests should be extended with Supabase API integration.

---

