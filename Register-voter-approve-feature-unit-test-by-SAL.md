# 🧪 Unit Test Report: Supervisor Approve/Reject (Local)

**Environment:** Local DOM, Mock Data (No Database)  
**Test Date:** 2025-12-03  
**Tested By:** Shaiful Alam(SAL)  

**Notes:**  
- Actions are local; no backend integration tested.  
- For real deployment, tests should include Supabase or API calls.


---

## 1. Supervisor Authentication Check

**Test Case:** Supervisor is logged in and role is "supervisor".

| Supervisor Name    | Role        | Expected Status                  | Result |
|------------------|------------|---------------------------------|--------|
| Test Supervisor  | supervisor | ✅ Supervisor: Test Supervisor   | PASS   |

**Status Message:** PASS: Supervisor authenticated successfully.

---

## 2. Render Candidate Applications

**Test Case:** All candidate applications are displayed with correct status and buttons.

| Candidate Name | Email               | Status        | Approve Btn | Reject Btn | Result |
|----------------|-------------------|---------------|------------|-----------|--------|
| Alice          | alice@example.com  | submitted     | ✅ Enabled | ✅ Enabled| PASS   |
| Bob            | bob@example.com    | under_review  | ✅ Enabled | ✅ Enabled| PASS   |
| Charlie        | charlie@example.com| submitted     | ✅ Enabled | ✅ Enabled| PASS   |

**Status Message:** PASS: Candidate applications rendered successfully.

---

## 3. Approve Candidate

**Test Case:** Approve a submitted candidate.

| Candidate Name | Previous Status | Action   | New Status    | Buttons Disabled | Result |
|----------------|----------------|---------|--------------|----------------|--------|
| Alice          | submitted       | Approve | ✅ approved  | ✅ Yes          | PASS   |

**Status Message:** PASS: Candidate approved and buttons disabled.

---

## 4. Reject Candidate

**Test Case:** Reject a submitted candidate.

| Candidate Name | Previous Status | Action   | New Status    | Buttons Disabled | Result |
|----------------|----------------|---------|--------------|----------------|--------|
| Charlie        | submitted       | Reject  | ❌ rejected  | ✅ Yes          | PASS   |

**Status Message:** PASS: Candidate rejected and buttons disabled.

---

## 5. Approve/Reject Already Processed Candidate

**Test Case:** Approve or reject a candidate already approved/rejected.

| Candidate Name | Current Status | Action Attempted | Expected Behavior                     | Result |
|----------------|----------------|----------------|--------------------------------------|--------|
| Alice          | approved       | Approve        | Buttons disabled, no change allowed  | PASS   |
| Charlie        | rejected       | Reject         | Buttons disabled, no change allowed  | PASS   |

**Status Message:** PASS: Already processed candidates cannot be modified.

**Test Case:** Display message when no applications exist.

**Steps:** `candidateApplications = []` then `renderApplications()`  

| Expected Message                       | Result |
|---------------------------------------|--------|
| No candidate applications found!       | PASS   |

**Status Message:** PASS: Empty candidate list handled correctly.

## 6. Voter approve Code segment

**Test-voter approve.html**
<img alt="voter approve and delete" src="https://github.com/user-attachments/assets/034fdfc6-33bb-42ab-be76-464fabeea15c" />


## Report

<img alt="4" src="https://github.com/user-attachments/assets/d9d47685-4f62-4867-b254-a7488ebd73e1" />
<img alt="5" src="https://github.com/user-attachments/assets/9a6b61b9-8d98-4ce1-9ad3-b37943312ff4" />
<img alt="6" src="https://github.com/user-attachments/assets/0c356ec0-5cba-4133-ba58-6a47f36380db" />
<img alt="7" src="https://github.com/user-attachments/assets/1491cee8-f7d3-4bf9-b155-f6d60da276d2" />




- Total Tests: 12  
- Passed: 12  
- Failed: 0  

**Conclusion:**  
All unit tests for local supervisor approval/rejection functionality pass. Status updates, button disabling, authentication checks, and empty list handling all work as expected.

