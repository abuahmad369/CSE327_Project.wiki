# **Vote.html Unit Test Report by - AAH**

**Platform:** Browser-based DOM Testing  
**Test File:** vote.test.html  
**Date:** 03 December 2025  
**Author:** Abu Ahmad (AAH)

## **Introduction**

This report summarizes the results of unit tests executed against the vote.html page of the **CampusCast - Online Voting System**.  
The tests validate the **UI structure**, **critical DOM elements**, and **core JavaScript helper functions** responsible for maintaining the voter workflow.

All tests were executed using a custom browser-based runner, with no external dependencies (e.g., Jest, Cypress).

## **Test Categories**

The test suite evaluates the system in three main areas:

- **UI Integrity Tests**
- **DOM Availability Tests**
- **JavaScript Functionality Tests**

Each test is listed below with its individual pass/fail status.

## **Detailed Test Results**

## **1\. UI / Page Structure Tests**

| **#** | **Test Description** | **Status** |
| --- | --- | --- |
| 1   | Verify page title matches CampusCast - ভোট দিন | ✔️ PASS |
| 2   | Ensure election title element (#electionTitle) exists | ✔️ PASS |
| 3   | Ensure election description element (#electionDescription) exists | ✔️ PASS |
| 4   | Ensure election status text (#electionStatusText) exists | ✔️ PASS |

## **2\. Voting Form DOM Tests**

| **#** | **Test Description** | **Status** |
| --- | --- | --- |
| 5   | Voting form (#voteForm) is present | ✔️ PASS |
| 6   | Candidates list container (#candidatesList) exists | ✔️ PASS |
| 7   | Submit button (#submitBtn) exists | ✔️ PASS |

## **3\. JavaScript Helper Function Tests**

| **#** | **Test Description** | **Status** |
| --- | --- | --- |
| 8   | getCurrentUser() returns the expected voter object | ✔️ PASS |
| 9   | getElectionIdFromUrl() correctly parses election_id query parameter | ✔️ PASS |
| 10  | saveVoteHistoryEntry() successfully stores entries in cc_voteHistory | ✔️ PASS |
| 11  | Vote history entries contain the correct data structure | ✔️ PASS |




## **Report**

| **Metric** | **Result** |
| --- | --- |
| **Total Tests Executed** | 11  |
| **Tests Passed** | 11  |
| **Tests Failed** | 0   |
| **Overall Status** | ✔️ **ALL TESTS PASSED** |

<img alt="vote unit test 2" src="https://github.com/user-attachments/assets/75a5f0b1-950b-4a5e-b4fd-17e27a98b345" />


## **Notes & Recommendations**

- The page's DOM structure is stable and adheres to expected HTML layout.
- Helper functions correctly interact with localStorage and URL parameters.
- The voting interface loads as expected even inside a controlled iframe test environment.
- Future test expansions may include:
  - Candidate rendering logic
  - Submit-button disable/enable behavior
  - Supabase API mocking
  - Election state-based UI blocking
  - Form submission flow tests
<img alt="vote test" src="https://github.com/user-attachments/assets/c9eebbc7-b76a-4b04-b097-bae34212a44a" />



## **Conclusion**

The vote.html module demonstrates **full functional integrity** across all tested UI and JavaScript criteria.  
This component is verified as **stable, reliable, and production-ready** from a front-end perspective.