# Kharij Platform 🎓

![Project Banner](https://via.placeholder.com/1200x400/10b981/ffffff?text=Kharij+Platform)

## 📌 Overview

**Kharij Platform** is an integrated web-based information system developed to address the gap between academic preparation and labor market requirements. The platform connects female students and graduates of **King Khalid University** with cooperative training entities and recruitment companies.

This project was completed as a graduation requirement for the Bachelor of Science in Computer Science at King Khalid University (Academic Year 2025–2026).

---

## 🚀 Features

### 👩‍🎓 Student Features
- Digital portfolio management with graduation projects showcase
- Skills self-assessment and taxonomy-based registration
- Job and training opportunity browsing
- Smart application with automatic **match-score calculation**
- Application history and status tracking

### 🏢 Company Features
- Company profile management
- Job and training opportunity posting
- Required skills specification
- Application review with match-score visibility
- Candidate selection and status management

### 👨‍💼 Admin Features
- User account management
- Skills taxonomy maintenance
- Job posting oversight
- Platform monitoring

### 🧠 Skills Matching Algorithm
The platform uses a **Jaccard similarity-based algorithm** to calculate match scores:

> **Match Score = (|Required Skills ∩ Student Skills| / |Required Skills|) × 100**

This ensures objective, data-driven matching between student competencies and job requirements.

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | HTML5, CSS3 (Flexbox/Grid), JavaScript, Google Fonts Tajawal |
| **Backend** | PHP 8 (PDO, bcrypt, prepared statements) |
| **Database** | MySQL 8 (8 tables, Third Normal Form) |
| **Architecture** | Three-tier (Presentation, Application, Data) |
| **Security** | Password hashing, SQL injection prevention, role-based access |

---

## 📊 Database Schema

The database consists of **8 normalized tables**:

- `users` – Central user registry with role-based authentication
- `student_profiles` – Extended academic information
- `company_profiles` – Company/Training entity details
- `skills` – Skills taxonomy (28 skills, 6 categories)
- `student_skills` – Junction table for student skill registration
- `projects` – Graduation and personal projects
- `jobs` – Job and training opportunities
- `applications` – Job applications with match scores
- `job_required_skills` – Required skills per job posting

![ER Diagram](https://via.placeholder.com/800x400/1e3a5f/ffffff?text=ER+Diagram)

---

## 🖼️ Interface Screenshots

| Homepage | Student Dashboard |
|----------|-------------------|
| ![Homepage](https://via.placeholder.com/400x250/10b981/ffffff?text=Homepage) | ![Dashboard](https://via.placeholder.com/400x250/1e3a5f/ffffff?text=Dashboard) |

| Job Opportunities | Digital Portfolio |
|-------------------|-------------------|
| ![Jobs](https://via.placeholder.com/400x250/10b981/ffffff?text=Jobs+Page) | ![Portfolio](https://via.placeholder.com/400x250/1e3a5f/ffffff?text=Portfolio) |

---

## 📈 Testing Results

All core modules passed functional testing:

| Test Case | Expected Result | Status |
|-----------|-----------------|--------|
| Student registration | Account created, redirect to dashboard | ✅ PASS |
| Company registration | Account created, redirect to company dashboard | ✅ PASS |
| Skill addition | Skill added to profile | ✅ PASS |
| Job application | Match score computed correctly | ✅ PASS |
| Match score (3/5 skills) | Score = 60% | ✅ PASS |
| Match score (0/5 skills) | Score = 0% | ✅ PASS |

---

## 📚 Documentation

A **58-page technical report** is available documenting:

- Requirements analysis
- System design
- Database design
- Implementation details
- Testing methodology
- Future work recommendations

---

## 🚧 Future Enhancements

- [ ] File upload integration (CVs, project images)
- [ ] Real-time notifications (WebSocket)
- [ ] Weighted skills matching
- [ ] Multi-university support
- [ ] Mobile application (PWA)
- [ ] Analytics dashboard for administrators

---

## 🧑‍💻 Team Members

| Student Name | ID |
|--------------|-----|
| ALAA ALI H ASIRI | 446814956 |
| ARWA MOHAMMED J ALMALKI | 446807208 |
| EB TISAM ALI A ALELYANI | 446817618 |
| JAMILA FAYA M ALSHAHRANI | 446816471 |
| JAYANA HASSAM A JLALAH | 446808410 |
| JOUD SALIH S SHAHRANI | 446806275 |
| KHOLOUD ABDULLAH Y QAHHAT | 446817585 |
| LAMA WALID M ASIRI | 446810069 |
| MONA HASSAN A ALMASHGLY | 446812319 |
| NUJUD AWAD M ALQAHTANI | 446815831 |
| OLA SAEED M ALSHAHRANI | 446806349 |
| RUOOF MOFAREH A ASIRI | 446806177 |
| SALHAH MOFREH N ASIRI | 446812158 |
| SARAH AHMED S ALHRYSY | 446814475 |
| SHR WQ NASEER D ALSHRANY | 446806214 |

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Contact

For any inquiries or collaboration opportunities, feel free to reach out:

- **GitHub:** [@yourusername](https://github.com/yourusername)
- **Email:** your.email@example.com

---

⭐ If you find this project interesting, don't forget to give it a star!
