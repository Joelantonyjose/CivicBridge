# 🌉 CivicBridge — Foundation v1.0

**Report. Track. Resolve.**

CivicBridge is a Flask-based web application that enables citizens to report civic issues such as potholes, water leakage, damaged streetlights and other public infrastructure problems.

The platform connects citizens and representatives through a simple issue-reporting and tracking system. Citizens can submit and monitor reports, while representatives can review reported issues and update their resolution status.

> **Foundation v1.0** establishes the core functionality, user roles, report management and security foundations for the future development of CivicBridge.

---

## ✨ Features

### 👤 User Management
- Citizen registration and login
- Password hashing for secure credential storage
- Role-based access for Citizens and Representatives
- Session management and logout

### 📝 Report Management
- Submit new civic issue reports
- View all reported issues
- View personal reports through My Reports
- Edit own Pending reports
- Delete own Pending reports
- Prevent editing or deleting reports belonging to other users
- Prevent editing Resolved reports

### 🏛️ Representative Portal
- Dedicated Representative Dashboard
- View reported civic issues
- Monitor report statistics
- Resolve Pending reports
- Restrict dashboard access to authorized Representatives

### 🔍 Search and Filtering
- Search reports
- Filter reports by Pending and Resolved status

### 🛡️ Validation and Security
- Server-side input validation
- CSRF protection
- Role-based authorization
- Report ownership verification
- Defensive programming and appropriate error handling

### 📱 User Interface
- Responsive layouts
- Consistent navigation
- Flash messages for user feedback
- Dedicated pages for reporting, viewing and managing issues

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Database |
| HTML5 | Page structure |
| CSS3 | Styling and responsive layouts |
| Jinja2 | Template rendering |
| Git & GitHub | Version control |

---

## 📁 Project Structure

```text
CivicBridge/
│
├── app/
│   ├── templates/
│   └── ...
│
├── static/
│   └── style.css
│
├── testing/
│   ├── requirements_checklist.md
│   ├── test_plan.md
│   ├── CivicBridge - Test Execution Report.xlsx
│   └── test_summary_report.md
│
├── app.py
├── database.py
├── update_database.py
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Joelantonyjose/CivicBridge.git
cd CivicBridge
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app.py
```

### 6. Open in your browser

Visit:

```text
http://127.0.0.1:5000
```

---

## 🧪 Testing and Quality Assurance

CivicBridge underwent a dedicated manual QA testing phase.

### Testing Activities

- Requirement analysis and test planning
- Test case design
- Functional testing
- Negative testing
- Boundary value testing
- Basic security testing
- Defect identification and reporting
- Defect fixing and retesting
- Regression testing

### QA Results

- 25 manual test cases executed
- 1 defect identified, fixed and successfully retested
- 4 test cases partially verified
- Regression checks documented

Testing was performed manually. Automated testing has not yet been implemented.

### QA Documentation

The detailed testing documents are available in the [`testing/`](testing/) directory:

- [Test Execution and Regression Workbook](testing/CivicBridge%20-%20Test%20Execution%20Report.xlsx)
- [Final QA Summary Report](testing/test_summary_report.md)
- [Test Plan](testing/test_plan.md)
- [Requirements Checklist](testing/requirements_checklist.md)

---

## 📚 Key Learning Outcomes

Developing CivicBridge provided practical experience with:

- Flask application development
- Backend routing and request handling
- HTML templating using Jinja2
- SQLite database integration
- CRUD operations
- Authentication and authorization
- Session management
- Input validation and CSRF protection
- Role-based access control
- Git and GitHub workflow
- Manual software testing
- Test case design and defect lifecycle
- Regression testing and QA documentation

---

## 🔮 Future Enhancements

CivicBridge is envisioned as a scalable civic engagement platform. Potential future enhancements include:

- 📷 Image upload support
- 🗺️ Interactive maps and location-based reporting
- 🤖 AI-powered issue categorization
- 🔔 Email and push notifications
- 📊 Advanced dashboards and analytics
- ☁️ Cloud deployment and scalability
- 📱 Further improvements to the mobile experience
- 🔗 Integration with public authority systems

---

## 📌 Project Information

- **Project:** CivicBridge
- **Version:** Foundation v1.0
- **Development:** Individual project
- **Current Stage:** Core development and manual QA completed
- **Repository:** [Joelantonyjose/CivicBridge](https://github.com/Joelantonyjose/CivicBridge)

---

*Building a bridge between citizens and the authorities responsible for their communities.*