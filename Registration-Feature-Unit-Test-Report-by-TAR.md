<div align="center">
  <h1 style="color: #4A90E2">CampusCast</h1>
  <h2 style="color: #333333">Registration Feature Unit Test Report by TAR</h2>
</div>

<p align="center">
  <img width="320" height="320" alt="online-voting" src="https://github.com/user-attachments/assets/2422ca95-a33d-4f51-9e25-f25ae51952da" />
</p>


# **1. Introduction**

The registration page of the CampusCast system allows users to create a new account by providing their name, date of birth, email, password, and role. Before sending this information to the database, the inputs must be checked for correctness. A separate JavaScript file named **regValidation.js** was created to handle this validation.

The objective of this unit test is to confirm that incorrect or incomplete registration input is rejected properly and only valid data is accepted.


# **2. Files Used**

- **regValidation.js**  
  Contains the validation function for checking name, date of birth, email, password, and role.

![Screenshot (123)](https://github.com/user-attachments/assets/965a8162-122b-4617-ada3-25f87c904ad3)

- **reg-tests.html**  
  Browser based test runner that executes the registration test cases and prints the results.

![Screenshot (122)](https://github.com/user-attachments/assets/541a3f98-0885-427c-93dd-7161471defb3)

# **3. Validation Logic Summary**

The registration validation function performs the following checks:

### **Name**
- Cannot be empty
- Must be at least 3 characters

### **Date of Birth**
- Must be selected
- Cannot be empty

### **Email**
- Cannot be empty
- Must follow a valid email format

### **Password**
- Cannot be empty
- Must be at least 6 characters

### **Role**
- Cannot be empty
- Must be one of the allowed options: candidate, voter, public

If any of these checks fail, the function returns **ok: false** with the error messages.  
If all inputs are valid, it returns **ok: true**.


# **4. Test Environment**

- Tests were executed in a standard web browser.
- No external testing libraries were used.
- Output was displayed directly inside the HTML test page using a custom test script.



# **5. Test Cases and Results**

### **Test Case R1: Missing Name**
- Input: name empty, dob valid, email valid, password valid, role valid  
- Expected: ok=false, error for name  
- Result: Passed

### **Test Case R2: Name Too Short**
- Input: name length less than 3 characters  
- Expected: ok=false, error message  
- Result: Passed

### **Test Case R3: Missing Date of Birth**
- Input: dob empty with all other fields valid  
- Expected: ok=false, error for dob  
- Result: Passed

### **Test Case R4: Invalid Email Format**
- Input: email without proper format (example: wrongemail)  
- Expected: ok=false, email error  
- Result: Passed

### **Test Case R5: Missing Password**
- Input: password empty  
- Expected: ok=false, password error  
- Result: Passed

### **Test Case R6: Weak Password**
- Input: password less than 6 characters  
- Expected: ok=false, password length error  
- Result: Passed

### **Test Case R7: Missing Role**
- Input: role empty  
- Expected: ok=false, role error  
- Result: Passed

### **Test Case R8: Valid Input**
- Input: all fields correct  
- Expected: ok=true  
- Result: Passed

<img alt="Screenshot (119)" src="https://github.com/user-attachments/assets/abf45d9e-0d79-4ea3-b0ad-ea001883458d" />
<img alt="Screenshot (120)" src="https://github.com/user-attachments/assets/fd107007-862b-483b-8234-2bb92c0b1764" />

# **6. Conclusion**

All eight test cases passed successfully. The registration validation function correctly identifies missing or invalid inputs and returns the appropriate error messages. Valid input passes without issues.

This confirms that the CampusCast registration form is capable of preventing incorrect data from reaching the database and ensures proper data integrity before user creation.
