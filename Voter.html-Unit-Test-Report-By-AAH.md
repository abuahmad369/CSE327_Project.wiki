# **Voter.html Unit Test Report By AAH**

**Date:** 03 December 2025  
**Author:** Abu Ahmad(AAH)

## **1\. Introduction**

This report documents the unit testing performed on the **CampusCast voter-side helper functions**, which are responsible for authentication checks, localStorage handling, and status badge rendering.  
The functions under test are sourced from the project's helper module , while the tests are implemented using a lightweight browser-based test runner contained in **tests.html** and **tests.js** .

The purpose of these tests is to ensure functional correctness, stability, and predictable behavior of core utilities used across the voter dashboard (voter.html, vote.html, voter-result.html, etc.).

## **2\. Scope of Testing**

This unit test focuses on the following functions:

**getCurrentUser()**

- Reads and parses user data from localStorage.
- Handles valid data, missing data, and malformed JSON.

**requireVoter()**

- Validates that the logged-in user has the "voter" role.
- Redirects unauthorized users to the login page.

**shortStatus(status)**

- Converts election status values to short Bangla labels.

**badgeColor(status)**

- Returns the appropriate background color for status badges.

All functions tested originate from **voter-helpers.js** .

## **3\. Testing Environment**

The tests are executed in a **browser environment** using a custom minimal testing framework. No external libraries are required.

**Environment Components**

- **Test Runner:** Implemented using custom test(), assertEqual(), and assertNull() utilities.
- **Execution Method:** Opening tests.html directly in any browser.
- **Storage Layer:** Browser localStorage API used to simulate user sessions.
- **Navigation Safety:** For requireVoter(), window.location is temporarily mocked to prevent real redirects.

The full test suite resides in:

- **tests.html** (UI, runner, embedded tests)
- **tests.js** (stand-alone test logic alternative)

<img alt="Screenshot 2025-12-04 115332" src="https://github.com/user-attachments/assets/fc3b1848-cebc-42d4-923c-ab0bb3807039" />
<img alt="Screenshot 2025-12-04 115428" src="https://github.com/user-attachments/assets/61c6ae74-cff1-4f3a-b79b-fbf917543ba1" />
<img alt="Screenshot 2025-12-04 115448" src="https://github.com/user-attachments/assets/6b8e6f68-92fc-4216-afbd-77a44ff9f461" />


## **4\. Test Cases & Expected Behavior**

## **4.1. shortStatus()**

| **Input** | **Expected Output** |
| --- | --- |
| "active" | "চলমান" |
| "closed" | "সমাপ্ত" |
| "", null, undefined | "অজানা" |
| "pending" | "pending" |

## **4.2. badgeColor()**

| **Input** | **Expected Output** |
| --- | --- |
| "active" | #dcfce7 |
| "closed" | #fee2e2 |
| Other values | #e5e7eb |

## **4.3. getCurrentUser()**

Conditions tested:

- **Missing localStorage key** → returns null
- **Valid JSON** → returns parsed object
- **Invalid JSON** → returns null

## **4.4. requireVoter()**

- If user exists and role is "voter" → returns user object
- If not a voter → redirects to /login/login.html

Redirection is mocked to avoid interrupting test flow.

## **5\. Test Results**

After running the tests in **tests.html**, the results are shown in a clear console-style output inside the page.  
All implemented tests passed successfully.
<img alt="voter unit test 2" src="https://github.com/user-attachments/assets/a8b2a76e-26f5-4109-bbf4-ff9f63d098cc" />


## **Summary**

- **Total Tests:** 13
- **Passed:** 13
- **Failed:** 0

This confirms that all helper functions behave exactly as expected across valid, invalid, and edge-case scenarios.

## **6\. Conclusion**

The helper functions for the CampusCast voter dashboard have passed all unit tests and demonstrate reliable behavior in all tested scenarios. This ensures that:

- User session handling works consistently.
- Unauthorized access is properly restricted.
- Election status displays are correct and localized.
- UI badge colors always match expected status categories.

The testing framework provided is lightweight, reproducible, and easy to extend with additional future tests.