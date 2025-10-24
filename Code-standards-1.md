[![⬇️ Download CS 01](https://img.shields.io/badge/⬇️_Download_Code_Standards_01-059669?style=for-the-badge&logo=microsoftword&logoColor=white)](https://github.com/user-attachments/files/23113507/Coding.Standard.1.pdf)

[![📄 Open CS 01](https://img.shields.io/badge/Open_Code_Standards_01-FF0000?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://github.com/abuahmad369/CSE327_Project/blob/main/docs/Meeting/Meeting%201/Meeting%20Agenda/Meeting%20Agenda%2001.pdf)

<p align="center">
  <img width="320" height="320" alt="online-voting" src="https://github.com/user-attachments/assets/2422ca95-a33d-4f51-9e25-f25ae51952da" />
</p>


**Coding Standard 1**

**Project: University E-Voting System**

**Primary Language: Python (with support for JS, HTML/CSS)**

**Version: 1.0**

**Last Updated: 24 October 2025**

**Author: Tamim Ahmed Rijan (TAR)**

**1\. General Guidelines**

- Code should be clean, consistent, and well documented.
- Each file must have a header comment describing its purpose, author, and last modified date.
- Use meaningful variable and function names, avoid one-letter variables except in loops (i, j).
- Keep lines under 80-100 characters for better readability.
- Always use 4 spaces for indentation (no tabs).
- Comment logic, not the obvious (why, not what).
- Remove unused imports, dead code, and print/debug statements before committing.

**2\. Python Coding Standards:**

| Element | Convention | Example |
| --- | --- | --- |
| Variables | snake_case | total_votes, user_count |
| Functions | snake_case() | calculate_result(), get_voter_info() |
| Classes | PascalCase | ElectionManager, VoteCounter |
| Constants | ALL_CAPS | MAX_USERS, TOKEN_EXPIRY |
| Private Members | \_leading_underscore | \_connect_db() |
| File Names | lowercase_with_underscores | vote_handler.py, user_auth.py |

**Additional:**

| Element | Convention | Examples | Notes |
| --- | --- | --- | --- |
| Modules / Files | **lowercase_with_underscores** | **data_loader.py, config_parser.py** | Keep names short & descriptive. |
| Packages / Directories | **lowercase** | **utilities, core** | Avoid special characters. |
| Private Members | **\_leading_underscore** | **\_helper_function, \_internal_var** | Indicates internal use only. |
| Strongly Private | **\__double_leading_underscore** | **\__password** | Prevents name conflicts (mangling). |
| Global Variables | **snake_case** | **global_cache, app_version** | Use only when necessary. |
| Instance Variables | **snake_case** | **self.user_name** | Same as normal variables. |
| Class Variables | **snake_case** | **counter = 0** | Declared inside class, outside methods. |

**3\. JavaScript / Frontend Standards**

| Element | Convention | Example |
| --- | --- | --- |
| Variables | camelCase | voteCount, userToken |
| Functions | camelCase() | handleVote(), fetchResults() |
| Constants | UPPER_CASE | MAX_RETRIES, BASE_URL |
| React Components | PascalCase | VoteButton, AdminDashboard |

**4\. HTML / CSS Standards**

**4.1 HTML**

- Use semantic HTML tags **(&lt;header&gt;, &lt;section&gt;, &lt;article&gt;, &lt;footer&gt;).**
- Maintain proper indentation (2 spaces per level).
- Close all tags properly.
- Use lowercase for all tags and attributes.
- Avoid inline styles; use external CSS or utility classes.

![Coding Standard 1-images-0](https://github.com/user-attachments/assets/e3e08475-9c96-499e-ab1f-62438a02c707)
![Coding Standard 1-images-1](https://github.com/user-attachments/assets/da826f28-e057-4dc3-a607-3b973f3613a2)
![Coding Standard 1-images-2](https://github.com/user-attachments/assets/98801a54-254d-4687-9c87-a4bb4a1dc405)
![Coding Standard 1-images-3](https://github.com/user-attachments/assets/83f934e1-4a8b-48b6-8621-a0dcabbe34bc)
![Coding Standard 1-images-4](https://github.com/user-attachments/assets/966be51a-0062-4f42-bcda-f10a7702902f)

