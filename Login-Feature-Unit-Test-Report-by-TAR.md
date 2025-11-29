<div align="center">
  <h1 style="color: #4A90E2">CampusCast</h1>
  <h2 style="color: #333333">Login Feature Unit Test Report by TAR</h2>
</div>

<p align="center">
  <img width="320" height="320" alt="online-voting" src="https://github.com/user-attachments/assets/2422ca95-a33d-4f51-9e25-f25ae51952da" />
</p>

# **1. Introduction**

The CampusCast system includes a login feature that allows users to enter their email, password, and role to access the platform. Before sending the information to the database, basic input validation is required to ensure the data is correct. For this purpose, a separate JavaScript file named **loginValidation.js** was created, and a set of unit tests was written to check if the validation logic works properly.

The goal of this test was to confirm that invalid inputs are rejected with proper error messages and only correct inputs are accepted.

# **2. Files Used**

- **loginValidation.js**  
  Contains the validation function used to check email, password, and role values.  

  ![Screenshot (116)](https://github.com/user-attachments/assets/57123148-a461-4e2b-8c21-496a9de742c4)

- **login-tests.html**  
  Browser-based test runner that executes the test cases and prints the results.  

  ![Screenshot (117)](https://github.com/user-attachments/assets/9c29c16a-77f9-43b6-aa85-a7fe3a7daaa9)

# **3. Validation Logic Summary**

The validation function checks the following:

- Email cannot be empty.
- Email must follow a basic valid email format.
- Password cannot be empty.
- Password must be at least 6 characters long.
- Role cannot be empty.
- Role must be one of the allowed values: supervisor, candidate, voter, public.

**If any rule fails, the function returns:**  
**ok: false** and the corresponding error messages.  

**If everything is correct, it returns:**  
**ok: true.**

# **4. Test Environment**

- Executed in a normal web browser.
- No external libraries were used.
- Test results were displayed using a custom test runner inside **login-tests.html.**

# **5. Test Cases and Results**

**Test Case L1: Missing Email**

- Input: email="", password="secret123", role="voter"
- Expected: ok=false, error for email
- Result: Passed

**Test Case L2: Missing Password**

- Input: email="[user@example.com](mailto:user@example.com)", password="", role="voter"
- Expected: ok=false, error for password
- Result: Passed

**Test Case L3: Missing Role**

- Input: email="[user@example.com](mailto:user@example.com)", password="secret123", role=""
- Expected: ok=false, error for role
- Result: Passed

**Test Case L4: All Fields Empty**

- Input: email="", password="", role=""
- Expected: ok=false, errors for email, password, and role
- Result: Passed

**Test Case L5: Valid Input**

- Input: email="[user@example.com](mailto:user@example.com)", password="secret123", role="voter"
- Expected: ok=true
- Result: Passed

All test cases matched the expected outcomes, and no unexpected behavior was observed.

![Screenshot (115)](https://github.com/user-attachments/assets/343180af-b39e-4eee-b16a-9ca8f961d66a)
![Screenshot (118)](https://github.com/user-attachments/assets/03a6e38f-632f-4d0e-bf53-7d76a9ea8eba)



# **6. Conclusion**

All five test cases passed successfully. The login validation function correctly handles both valid and invalid inputs. Errors are returned properly in Bangla, and the checks for email format, password length, and valid role selection are functioning as intended.

This unit testing confirms that the login form will prevent incorrect data from being submitted and only allow valid user credentials to move forward in the login process.
