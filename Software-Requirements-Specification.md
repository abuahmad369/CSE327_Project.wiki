<div align="center">

# **🗳️ Software Requirements Specification (SRS)**  

<p align="center">
  <img width="320" height="320" alt="online-voting" src="https://github.com/user-attachments/assets/2422ca95-a33d-4f51-9e25-f25ae51952da" />
</p>

**CampusCast - University E Voting System**
</div>
<div align="center">

**Project Title:** University E-Voting System  
**Course:** CSE 327 - Software Engineering  

</div>

<div align="center">

**Prepared By**

| Student ID | Name | Role |
|-----------|-----------------------|--------------------------|
| 2111346642 | Imtiaz Ahmed | Developer / Team Member |
| 2121725042 | Abu Ahmad | Developer / Team Member |
| 2121833642 | Tamim Ahmed Rijan | Developer / Team Member |
| 2132537642 | Md. Shaiful Alam | Developer / Team Member |

**Date:** 19<sup>th</sup> October 2025

</div>

<div align="center">

### **Chapter 01: Introduction**

</div>

**1.1 Purpose**

This Software Requirements Specification (SRS) defines all functional and non functional requirements of **CampusCast**, a secure cloud powered University E Voting System developed using HTML, CSS, JavaScript, and Supabase PostgreSQL.

The document ensures that developers, testers, supervisors, students, and university officials have a clear understanding of how the system works, how data flows, and who has what role.

**1.2 Intended Audience**

- **Developers** implement UI and integrate Supabase backend  
- **Testers or QA** verify requirements and test workflows  
- **Supervisors** manage elections and approvals  
- **Students** candidates or voters  
- **Public Users** view results and candidates  
- **University Election Committee** ensures fairness  
- **Academic Evaluators** review project compliance  

**1.3 Intended Use**

This SRS will be used to:

- Guide UI and dashboard development  
- Design database schema and RLS  
- Test workflows like registration, login, approval, and voting  
- Verify election lifecycle  
- Provide documentation  

**1.4 Product Scope**

CampusCast includes:

- User registration  
- Login  
- Supervisor dashboard  
- Candidate approval  
- Voter approval  
- Election creation  
- Candidate assignment  
- Vote casting  
- Result viewing  
- Public list  
- Real time metrics  

This system improves fairness, accuracy, transparency, and speed.

**1.5 Definitions, Acronyms, and Abbreviations**

| Term | Meaning |
|------|---------|
| RLS | Row Level Security |
| SHA 256 | Hashing algorithm |
| Candidate | Student applying |
| Voter | Eligible student |
| Supervisor | Administrator |
| Public | Viewer |
| Supabase | Cloud PostgreSQL backend |
| Election | Voting event |

---

<div align="center">

### **Chapter 02: Overall Description**

</div>

**2.1 System Perspective**

CampusCast is a **browser based system** using:

- HTML, CSS, JavaScript  
- Supabase PostgreSQL  
- Client side hashing  
- RLS policies  
- Browser localStorage sessions  
- Cloud backend  

**2.2 User Classes and Characteristics**

**2.2.1 Supervisor**

- Creates elections  
- Approves candidates  
- Approves voters  
- Assigns elections  
- Views dashboards  
- Manages polls  
- Deletes or bans voters  
- Has full authority  

**2.2.2 Candidate**

- Registers  
- Added to candidate table  
- Needs approval  
- Assigned later  
- Can vote  
- Sees approved list  

**2.2.3 Voter**

- Registers  
- Added to voters table  
- Needs approval  
- Can vote once  
- Sees results  

**2.2.4 Public**

- No registration  
- Views candidates and results  

**2.3 Operating Environment**

- Any modern browser  
- Supabase backend  
- Windows, macOS, Linux, Android, iOS  

**2.4 Design and Implementation Constraints**

- Must use Supabase  
- Password hashing using SHA 256  
- RLS required  
- Only supervisors have full write access  
- One vote per voter  

**2.5 Assumptions**

- Users understand internet usage  
- Supervisor is authorized  
- System stays online  
- Users enter correct info  

---

<div align="center">

### **Chapter 03: System Features (Functional Requirements)**

</div>

**3.1 User Registration**

Users can register as candidate, voter, or public.

**Functional Requirements**

- FR 1: Provide basic details  
- FR 2: Password hashed  
- FR 3: Insert new user  
- FR 4: If candidate insert into candidates  
- FR 5: If voter insert into voters  

**3.2 Login**

- FR 6: Validate credentials  
- FR 7: Save session  
- FR 8: Redirect by role  

**3.3 Supervisor Dashboard**

Includes:

- FR 9: Total elections  
- FR 10: Active elections  
- FR 11: Candidate list  
- FR 12: Voter list  
- FR 13: Polls  
- FR 14: Approve or reject candidates  
- FR 15: Assign elections  
- FR 16: Approve or reject voters  
- FR 17: Delete or ban voters  
- FR 18: Create elections  
- FR 19: Supervisor only access  

**3.4 Election Management**

- FR 20: Create elections  
- FR 21: Save in elections table  
- FR 22: Auto updated candidate dropdown  
- FR 23: Show assigned candidates  

**3.5 Voting System**

- FR 24: Only approved voters vote  
- FR 25: Only approved candidates visible  
- FR 26: One vote allowed per voter  
- FR 27: Store vote in votes table  

**3.6 Public and Voter Viewing**

- FR 28: Public sees approved candidates  
- FR 29: Voters see ballot and results  
- FR 30: Results visible to everyone  
- FR 31: Supervisor sees live results  

**3.7 Security Requirements**

- FR 32: Hash all passwords  
- FR 33: Secure session  
- FR 34: RLS blocks unauthorized writes  
- FR 35: Public only has read access  

---

<div align="center">

### **Chapter 04: Non Functional Requirements**

</div>

**4.1 Performance Requirements**

- Handle 1000 requests  
- Dashboard under 3 seconds  
- Queries under 2 seconds  

**4.2 Security Requirements**

- HTTPS  
- SHA 256  
- RLS enforced  
- Anonymous votes  
- No direct voter to vote link  

**4.3 Usability Requirements**

- Bangla supported  
- Fully responsive  
- Same theme  

**4.4 Reliability Requirements**

- 99 percent uptime  
- Auto backups  
- Safe vote storage  

**4.5 Maintainability Requirements**

- Modular JS  
- UI and logic separation  
- Clear schema  

---

<div align="center">

### **Chapter 05: Database Requirements**

</div>

**5.1 Tables**

- users  
- candidates  
- voters  
- elections  
- polls  
- votes  
- public view  

---

<div align="center">

### **Chapter 06: Interface Requirements**

</div>

- Clean UI  
- Same branding  
- Bangla labels  
- Consistent tables  

---

<div align="center">

### **Chapter 07: Workflow Diagrams**

</div>

(Available on request)

- Use Case Diagram  
- Activity Diagram  
- DFD  
- ER Diagram  
- Sequence Diagram  

---

<div align="center">

### **Chapter 08: Future Enhancements**

</div>

- OTP verification  
- Mobile app  
- Realtime WebSocket  
- Blockchain trust system  
- Department wise elections  

---

<div align="center">

### **Conclusion**

</div>

This SRS defines the complete feature set of CampusCast including:

- Automatic registration  
- Supervisor approval  
- Election creation  
- Public viewing  
- Secure vote casting  
- Bangla supported interface  
- Supabase RLS and hashing  

