[![⬇️ Download UML Class Diagram](https://img.shields.io/badge/⬇️_Download_UML_Class_Diagram-059669?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://github.com/abuahmad369/CSE327_Project/raw/main/docs/SDS/UML%20class.pdf)

[![📄 Open UML Class Diagram](https://img.shields.io/badge/Open_UML_Class_Diagram-FF0000?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://github.com/abuahmad369/CSE327_Project/blob/main/docs/SDS/UML%20class.pdf)

[![🧠 View in Lucidchart](https://img.shields.io/badge/View_in_Lucidchart-FA6400?style=for-the-badge&logo=lucidchart&logoColor=white)](https://lucid.app/lucidchart/9f74a9a6-7897-4ca7-9db4-3aa9060d05cf/edit?invitationId=inv_3e2bae16-9f19-4a03-bcd0-688847c2af90&page=HWEp-vi-RSFO#)

[![🌐 Visit Campuscast](https://img.shields.io/badge/Visit_Campuscast_Website-000000?style=for-the-badge&logo=netlify&logoColor=white)](https://campuscast.netlify.app)

<p align="center">
  <img width="320" height="320" alt="online-voting" src="https://github.com/user-attachments/assets/2422ca95-a33d-4f51-9e25-f25ae51952da" />
</p>

---

**UML Class Diagram**

**Project:** Campuscast – *University E-Voting System*  
**Document Type:** UML Class Diagram  
**Version:** 1.0  
**Last Updated:** 5 November 2025  

---

### Overview

This UML Class Diagram represents the **object-oriented architecture** of the *Campuscast* university e-voting platform.  
It models the structural relationships among major system entities such as `User`, `Admin`, `Candidate`, `Election`, and `Vote`.

---

### ⚙️ Key Components

| Class | Description | Relationships |
|-------|--------------|----------------|
| **User** | Represents a system participant with login credentials and unique ID. | Base class for *Admin* and *Voter*. |
| **Admin** | Manages elections, candidates, and user permissions. | Inherits from *User*. |
| **Voter** | Participates in elections by casting votes. | Linked to *Election* and *Vote*. |
| **Candidate** | Represents an individual contesting in an election. | Associated with *Election* and *Vote*. |
| **Election** | Defines the configuration and timeline of a voting event. | Aggregates *Candidate* and *Vote*. |
| **Vote** | Records a single vote linked to a voter and a candidate. | Associated with *Voter* and *Candidate*. |

---

### Core Design Notes

- Implements **inheritance** for `User → Admin, Voter`.  
- Uses **associations** between `Election`, `Candidate`, and `Vote`.  
- Maintains **encapsulation** for user data and voting operations.  
- Ensures **data integrity** through validation in the `Vote` class.  
- Facilitates **extendability** for future features like audit logs and result analytics.

---
### 1. Use Case Diagram 
<img width="1274" height="298" alt="VLLDZvim4BqZyHz6zD3sW7h8hMghpL9khLej8jVAWLbYhMCZspIRVlptUWpn6X3bP3-_-V3p6t5dBDDsE8iqiQe7g-2eh5LdQBd6nd8bqoHDp1ENFTFi33rhdbY7bRqA168msGcC6OF1XXc4tsa2SAzqYxfGGcbujTljFEPIT5eDiftmiYpJv2_LUVtHVR1lhD86Q9qc" src="https://github.com/user-attachments/assets/362e242a-b5b3-4535-8781-d4ea72cfd5d2" />


---

### 2. Extended Use Case Diagram

<img width="940" height="1013" alt="ZLN1JXin4BtxAqPx0Gw1UqKZeYLjaLe9iIBNojaT5WklDxAzG5JrY_e9lV5btHrlp7eIrEH2visRiMVo_BXoNbhVDLfeVF3WMx2gVlHGAOkbLwqHxacPZRIoWOqidsIDXTzgX24jJQrH25dwraAsQZtQ3AI3rGugkWtQP-NQW1SxF9UcKfNqI71kAY5YFyYMixwLCZKK" src="https://github.com/user-attachments/assets/87c6b36c-7d23-4f16-9dc3-c6c4bd38a242" />

---

### 3. UML Diagram
![UML class](https://github.com/user-attachments/assets/01877925-d236-49b6-8a8e-1f8053efc8a7)

---
### 4. UI design 🎨
![UML class](https://github.com/user-attachments/assets/db7add88-d238-4e7f-b250-d51af55f8048)
![UML class](https://github.com/user-attachments/assets/fff61b4d-8489-499e-8440-78229e03c202)
![UML class](https://github.com/user-attachments/assets/fb7caebc-66bc-4b92-b398-0a806e5e8f3f)
![UML class](https://github.com/user-attachments/assets/f0b2e7bf-9a06-4b1b-8d9a-3137854b35a3)
![UML class](https://github.com/user-attachments/assets/d2628a03-276a-464d-8846-04194fa4281f)

---

### Related Resources

- **Lucidchart UML Diagram:** [View Here](https://lucid.app/lucidchart/9f74a9a6-7897-4ca7-9db4-3aa9060d05cf/edit?invitationId=inv_3e2bae16-9f19-4a03-bcd0-688847c2af90&page=HWEp-vi-RSFO#)
- **PDF Version (GitHub):** [Open PDF](https://github.com/abuahmad369/CSE327_Project/blob/main/docs/SDS/UML%20class.pdf)
- **Campuscast Website:** [https://campuscast.netlify.app](https://campuscast.netlify.app)

