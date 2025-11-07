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

### 🧩 Overview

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

### 🧮 Core Design Notes

- Implements **inheritance** for `User → Admin, Voter`.  
- Uses **associations** between `Election`, `Candidate`, and `Vote`.  
- Maintains **encapsulation** for user data and voting operations.  
- Ensures **data integrity** through validation in the `Vote` class.  
- Facilitates **extendability** for future features like audit logs and result analytics.

---

### 📘 Related Resources

- **Lucidchart UML Diagram:** [View Here](https://lucid.app/lucidchart/9f74a9a6-7897-4ca7-9db4-3aa9060d05cf/edit?invitationId=inv_3e2bae16-9f19-4a03-bcd0-688847c2af90&page=HWEp-vi-RSFO#)
- **PDF Version (GitHub):** [Open PDF](https://github.com/abuahmad369/CSE327_Project/blob/main/docs/SDS/UML%20class.pdf)
- **Campuscast Website:** [https://campuscast.netlify.app](https://campuscast.netlify.app)

![UML class](https://github.com/user-attachments/assets/01877925-d236-49b6-8a8e-1f8053efc8a7)
<img width="1920" height="1080" alt="Screenshot (82)" src="https://github.com/user-attachments/assets/db7add88-d238-4e7f-b250-d51af55f8048" />
<img width="1920" height="1080" alt="Screenshot (83)" src="https://github.com/user-attachments/assets/fff61b4d-8489-499e-8440-78229e03c202" />
<img width="1920" height="1080" alt="Screenshot (84)" src="https://github.com/user-attachments/assets/fb7caebc-66bc-4b92-b398-0a806e5e8f3f" />
<img width="1920" height="1080" alt="Screenshot (85)" src="https://github.com/user-attachments/assets/f0b2e7bf-9a06-4b1b-8d9a-3137854b35a3" />
<img width="1920" height="1080" alt="Screenshot (86)" src="https://github.com/user-attachments/assets/d2628a03-276a-464d-8846-04194fa4281f" />
<img width="1920" height="1080" alt="Screenshot (87)" src="https://github.com/user-attachments/assets/dda96a95-6475-466a-991e-db39de72efc3" />
<img width="1920" height="1080" alt="Screenshot (88)" src="https://github.com/user-attachments/assets/0912bbb1-fbd2-4223-a18d-83c0620cd05e" />
<img width="1920" height="1080" alt="Screenshot (89)" src="https://github.com/user-attachments/assets/d3244727-a72f-40a9-8793-b3e18d5ecbb4" />
<img width="1920" height="1080" alt="Screenshot (90)" src="https://github.com/user-attachments/assets/a54fff36-d8ae-4b0b-be80-acfa75771fe6" />

