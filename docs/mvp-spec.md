# Standard School Management System (SMS) – MVP Specification

## MVP Summary

A multi-tenant, web-based School Management System designed for Ugandan schools (Nursery-Primary and Secondary S1-S6). The MVP focuses on **core operational workflows**: student enrollment, attendance tracking, academic management, termly assessments with adaptable grading, fee management, and basic parent communication. The system auto-configures grade structures based on institution type during onboarding and provides role-based access for 8+ user types. Target: schools with 200-5,000 students seeking to digitize paper-based processes.

**Core Value Proposition:** Replace paper registers, manual report cards, and spreadsheet-based fee tracking with a unified, affordable, mobile-friendly platform that works in low-bandwidth environments.

---

## 1. MVP Goal & Scope

### What "Standard" Means for MVP

**In Scope (v1.0):**
- Multi-tenant architecture with complete data isolation
- Institution type-based configuration (Nursery-Primary vs Secondary)
- Student lifecycle: admission → enrollment → promotion → graduation/transfer
- Daily attendance tracking and basic reporting
- Termly assessment entry, grading, and report card generation (PDF)
- Fee structure setup, invoice generation, payment recording, balance tracking
- Teacher-subject-class assignments and simple timetable views
- Basic parent portal (view-only: results, fees, attendance)
- Bulk messaging prep (export contact lists for SMS/email)
- Role-based access control (RBAC) with 9 core roles
- Academic year and term management
- Audit logging for critical actions (finance, results publishing)

**Out of Scope for v1.0:**
- Advanced timetable auto-scheduling with conflict detection
- Library management (books, borrowing)
- Transport/bus management
- Inventory/asset tracking
- Payroll and advanced HR (leave, appraisals)
- Live SMS/WhatsApp API integrations (just export lists)
- Mobile native apps (mobile-responsive web only)
- Advanced analytics/dashboards (basic reports only)
- Online payment gateway integrations (manual payment recording)
- E-learning/LMS features (assignments, quizzes)
- Alumni management
- Hostel/boarding management

---

## 2. User Roles & Permissions (RBAC)

| Role | Key Permissions | Access Level |
|------|----------------|--------------|
| **Super Admin** | Platform-wide: manage all institutions, billing, system settings, white-label config | Global |
| **Institution Admin** | Full control within their school: settings, user management, all modules | Institution |
| **Head Teacher / Deputy** | Academic oversight: approve results, view all reports, manage staff assignments | Institution |
| **Bursar / Finance Officer** | Fee setup, invoices, payments, receipts, arrears reports, finance reports | Finance + View Students |
| **Registrar** | Student admissions, enrollment, promotions, class allocation, student records | Student Data |
| **Teacher** | Attendance for assigned classes, enter marks for assigned subjects, view students | Assigned Classes/Subjects |
| **Student** | View own profile, results, attendance, fee balance (via portal) | Self Only |
| **Parent/Guardian** | View children's profiles, results, attendance, fees, announcements | Linked Students Only |
| **Accountant** | Payment recording, receipt generation, financial reports (works under Bursar) | Finance (Limited) |

**Permission Matrix (Key Actions):**

| Action | Super Admin | Inst. Admin | Head Teacher | Bursar | Registrar | Teacher | Parent | Student |
|--------|-------------|-------------|--------------|--------|-----------|---------|--------|---------|
| Manage institution settings | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Enroll students | ✓ | ✓ | ✗ | ✗ | ✓ | ✗ | ✗ | ✗ |
| Assign classes | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ |
| Record attendance | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ (own) | ✗ | ✗ |
| Enter marks | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ (own) | ✗ | ✗ |
| Publish report cards | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Create fee invoices | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| Record payments | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| View financial reports | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| View own results | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✓ | ✓ |

---

## 3. Institution Onboarding + Account Setup

### Step-by-Step Onboarding Flow

**Phase 1: Registration (5 minutes)**
1. **Landing Page:** "Get Started" button → Registration form
2. **Capture:**
   - Institution name
   - Admin user (name, email, phone, password)
   - Country/Region (defaults: Uganda)
   - Institution type selection: **[ ] Nursery-Primary** or **[ ] Secondary (S1-S6)**
3. **Email verification:** Send OTP/link
4. **Create tenant:** Generate unique subdomain (e.g., `stmarys.sms.ug`) + database schema

**Phase 2: Institution Profile Setup (10 minutes)**
5. **Login → Setup Wizard (5 steps):**

   **Step 1: Basic Information**
   - Official institution name
   - Short name / Acronym
   - Physical address (district, subcounty, village)
   - Contact phone, email, website (optional)
   - Logo upload (PNG/JPG, max 2MB)
   - Motto, mission (optional)

   **Step 2: Academic Structure**
   - Select academic year start month (e.g., February)
   - Current academic year (e.g., 2026)
   - Number of terms per year: **[ ] 3 Terms** (default) or **[ ] 4 Quarters**
   - Term dates:
     - Term 1: Start date, End date
     - Term 2: Start date, End date
     - Term 3: Start date, End date
   - Mid-term break dates (optional)

   **Step 3: Grade Levels (Auto-configured based on institution type)**

   *If Nursery-Primary selected:*
   - **Pre-populated grades:** Baby Class, Middle Class, Top Class, P1, P2, P3, P4, P5, P6, P7
   - Allow admin to:
     - Remove unused grades (e.g., no Baby/Middle/Top)
     - Rename (e.g., "Nursery" instead of "Baby")
     - Add custom levels (e.g., "Reception")

   *If Secondary (S1-S6) selected:*
   - **Pre-populated grades:** S1, S2, S3, S4, S5, S6
   - Allow admin to:
     - Enable/disable O-Level (S1-S4) vs A-Level (S5-S6) separately
     - Add streams per grade (e.g., S1 East, S1 West)

   **Step 4: Grading & Assessment Defaults**
   - **Primary grading scale:**
     - Score ranges: 80-100 (Distinction 1), 70-79 (Distinction 2), 60-69 (Credit), 50-59 (Pass), 0-49 (Fail)
     - Customize labels and ranges
   - **Secondary grading scale:**
     - Aggregates system: 1 (Div I), 2-12 (Div II), 13-23 (Div III), 24-36 (Div IV), 37+ (Fail)
     - Point scale per subject: 1-9 (configurable)
   - Assessment types: Continuous Assessment, Mid-Term, End-of-Term Exam (customizable weights)

   **Step 5: Finance Configuration**
   - Currency: UGX (default), USD, other
   - Payment methods accepted: Cash, Mobile Money (MTN, Airtel), Bank Transfer, Cheque
   - Default late fee policy (optional)

6. **Confirmation Screen:**
   - Review all settings
   - "Launch School Dashboard" button

**Phase 3: Post-Setup Checklist**

After onboarding, admin sees a **Setup Checklist** dashboard:

- [ ] Add staff members (at least 1 Head Teacher, 1 Bursar, 1 Registrar)
- [ ] Create classes/streams for current academic year
- [ ] Add subjects for each grade level
- [ ] Assign teachers to subjects and classes
- [ ] Set up fee structures for each class
- [ ] Enroll first 10 students
- [ ] Record a test attendance session
- [ ] Enter sample marks and generate test report card
- [ ] Invite parents to portal

**Progress bar:** "7/9 Complete – 22% to Go Live"

---

## 4. Core MVP Modules

### A. Student Information System (SIS)

**Features:**
- Student admissions workflow
- Student profiles (bio-data, photo, medical info)
- Guardian/parent linkage (multiple guardians per student)
- Class allocation and transfers
- Promotion to next grade
- Student status management (Active, Suspended, Transferred Out, Graduated, Dropped Out)
- Student search and filtering

**User Stories:**

1. **As a Registrar**, I want to enroll a new student so they can join classes.
   - Navigate to "Students → Enroll New Student"
   - Enter: Name, Date of Birth, Gender, Admission Number, Admission Date
   - Select: Grade Level, Class/Stream
   - Add guardian details: Name, Phone, Email, Relationship, Primary Contact (Y/N)
   - Upload photo (optional)
   - Medical info: Blood group, allergies, conditions (optional)
   - Save → Auto-generate Student ID
   - System auto-creates fee invoice if fee structure exists for that class

2. **As a Registrar**, I want to promote students to the next grade at end of year.
   - Navigate to "Students → Promotions"
   - Select current grade (e.g., P3)
   - View list of all P3 students with attendance % and average score
   - Bulk select → Choose promotion action:
     - Promote to P4 (auto-assign to available P4 class)
     - Repeat P3
     - Graduate (for P7/S6)
   - Confirm → Update student records

3. **As an Institution Admin**, I want to transfer a student to another school.
   - Open student profile → Change status to "Transferred Out"
   - Enter: Transfer date, destination school name
   - System auto-generates transfer letter (PDF)
   - Student becomes inactive, removed from current class, fees frozen

**Minimal Screens:**
- Student List (searchable table: photo, name, admission #, class, status, actions)
- Enrollment Form (multi-step: personal → guardian → class → medical)
- Student Profile (tabs: Bio, Guardians, Academic History, Attendance, Fees, Results)
- Bulk Promotion Tool (filter by grade → select students → promote)

---

### B. Staff & Teacher Management

**Features:**
- Staff registration and profiles
- Role assignment (Teacher, Head Teacher, Bursar, Registrar, etc.)
- Teacher assignment to subjects and classes
- Basic HR: employment date, contract type (permanent, temporary), status (active, on leave, resigned)
- Staff directory

**User Stories:**

1. **As an Institution Admin**, I want to add a new teacher so they can access the system.
   - Navigate to "Staff → Add New Staff"
   - Enter: Full name, Email, Phone, National ID
   - Select role: Teacher
   - Set employment details: Date joined, Employment type (Permanent/Contract/Part-time)
   - Assign subjects qualified to teach (multi-select)
   - Upload photo (optional)
   - Save → System sends invitation email with login credentials

2. **As a Head Teacher**, I want to assign a teacher to classes and subjects for the term.
   - Navigate to "Academics → Teacher Assignments"
   - Select teacher → View their qualified subjects
   - Assign to classes:
     - Class: P5 Red, Subject: Mathematics (5 periods/week)
     - Class: P5 Blue, Subject: Mathematics (5 periods/week)
   - Assign as class teacher (1 class only)
   - Save → Teacher can now access those classes for attendance and marks

**Minimal Screens:**
- Staff List (table: photo, name, role, subjects, status, actions)
- Add/Edit Staff Form
- Teacher Assignment Matrix (rows: teachers, columns: classes, cells: subjects assigned)

---

### C. Academics (Class, Subject, Timetable)

**Features:**
- Grade level and class/stream management
- Subject catalog per grade (different subjects for Primary vs Secondary)
- Teacher-subject-class assignments
- Simple timetable view (upload PDF or manual entry per class)

**User Stories:**

1. **As an Institution Admin**, I want to create classes for the new academic year.
   - Navigate to "Academics → Classes"
   - For each grade level, click "Add Class/Stream"
   - Example for Primary:
     - P1 → P1 Blue, P1 Red (capacity: 40 each)
     - P7 → P7 Green (capacity: 35)
   - Example for Secondary:
     - S1 → S1 East, S1 West, S1 North (capacity: 50 each)
     - S5 → S5 Arts, S5 Sciences (A-level combinations)
   - Save → Classes available for student allocation

2. **As an Academic Dean**, I want to define subjects for each grade.
   - Navigate to "Academics → Subjects"
   - Auto-populated based on institution type:
     - **Primary:** English, Mathematics, Science, Social Studies, Religious Education, Creative Arts, PE
     - **Secondary (O-Level):** Mathematics, English, Physics, Chemistry, Biology, History, Geography, CRE/IRE, Commerce, Entrepreneurship, etc.
     - **Secondary (A-Level):** Further Math, Economics, Literature, Luganda, etc.
   - Customize: Add new subjects, mark as compulsory/optional, set if it's practical/theory
   - Assign subjects to grade levels (e.g., Physics only for S1+)

3. **As a Head Teacher**, I want to upload a weekly timetable for a class.
   - Navigate to "Academics → Timetable"
   - Select class: P5 Blue
   - Option 1: Upload PDF timetable (view-only for teachers/students)
   - Option 2: Manual entry (simple grid: Monday-Friday, 8 periods/day)
     - Period 1 (8:00-9:00): Mathematics – Mr. Okello
     - Period 2 (9:00-10:00): English – Ms. Nakato
   - Save → Visible in teacher and student dashboards

**Minimal Screens:**
- Class Management (list of grades → expand to see classes → add/edit/archive)
- Subject Catalog (table: subject name, grade levels, type, status)
- Timetable Viewer/Uploader (per class, simple grid or PDF display)

---

### D. Attendance Tracking

**Features:**
- Daily attendance marking by class (Present, Absent, Late, Sick, Excused)
- Attendance summary reports (by student, by class, by date range)
- Late arrival and early departure notes
- Attendance percentage calculations

**User Stories:**

1. **As a Teacher**, I want to mark attendance for my class each morning.
   - Navigate to "Attendance → Mark Attendance"
   - Select my class: P3 Green, Date: Today
   - View student list (sorted alphabetically with photos)
   - Default: All "Present"
   - Mark exceptions:
     - John Okello → Absent (add reason: Sick)
     - Mary Apio → Late (time: 8:45 AM)
   - Save → Attendance recorded, notifications sent to parents (if enabled)

2. **As a Head Teacher**, I want to view attendance trends for the term.
   - Navigate to "Reports → Attendance Reports"
   - Select: Term 1, 2026
   - View:
     - Class-wise attendance rates (bar chart)
     - Top 10 absentees (table with days absent)
     - Daily attendance graph
   - Export to CSV

**Minimal Screens:**
- Attendance Marking Interface (class roster, checkboxes, date selector)
- Attendance Calendar View (class-level, color-coded: green=present, red=absent, yellow=late)
- Student Attendance History (within student profile, list view with dates and status)

---

### E. Assessments & Results

**Features:**
- Assessment/exam setup (type, weight, date)
- Mark entry by teachers (subject-wise)
- Grade calculation based on institution-defined scales
- Adaptable grading:
  - **Primary:** Subject scores + overall average + teacher's remarks + head teacher's comment
  - **Secondary:** Subject scores → aggregates/points → division (O-Level), subject combinations (A-Level)
- Report card generation (PDF, downloadable/printable)
- Results publishing workflow (draft → review → publish)

**User Stories:**

1. **As an Academic Dean**, I want to set up end-of-term exams.
   - Navigate to "Assessments → Create Assessment"
   - Enter: Assessment name (e.g., "End of Term 1 Exam"), Type: Exam
   - Select: Term 1, 2026, Date: March 20-27, 2026
   - Set weight: 70% (remaining 30% from continuous assessment)
   - Select grades: All (P1-P7 or S1-S6)
   - Save → Teachers can now enter marks

2. **As a Teacher**, I want to enter marks for my students.
   - Navigate to "Assessments → Enter Marks"
   - Select: End of Term 1 Exam, Subject: Mathematics, Class: P5 Red
   - View student list with input fields:
     - John Doe: 85/100
     - Jane Smith: 72/100
   - Save as draft → Submit for review
   - Head Teacher approves → Marks locked

3. **As a Head Teacher**, I want to generate and publish report cards.
   - Navigate to "Results → Generate Reports"
   - Select: Term 1, 2026, Grade: P5
   - Preview report card template (shows sample student):
     - **Primary Report Card:**
       - School logo, student photo, name, class
       - Subject table: Subject | Marks | Grade | Remarks
       - Overall Average: 78%
       - Position in class: 5/40
       - Teacher's comment: "Excellent progress in Math"
       - Head Teacher's comment: "Promoted to P6"
       - Term dates, signature fields
     - **Secondary Report Card:**
       - Similar layout + aggregates row
       - For O-Level: Total points, Division (e.g., Div II)
       - For A-Level: Principal passes, Subsidiary passes
   - Bulk generate PDFs for all students (processing queue)
   - Publish → Parents can view in portal, downloadable

4. **As a Registrar**, I want the system to adapt grading based on institution type.
   - **When institution type = Nursery-Primary:**
     - Mark entry: Simple score (0-100)
     - Grading: D1, D2, C, P, F (based on score ranges)
     - Report card: Subject scores + remarks + promoted/repeated
   - **When institution type = Secondary:**
     - Mark entry: Score (0-100) → converts to points (1-9)
     - Grading: Aggregates (sum of best 8 subjects for O-Level, 3 principal + 1 sub for A-Level)
     - Report card: Aggregates + Division/Grade
   - System automatically applies correct logic

**Minimal Screens:**
- Assessment Setup Form
- Mark Entry Interface (spreadsheet-like table, subject-class filter)
- Mark Review Dashboard (for Head Teacher approval)
- Report Card Preview (PDF viewer)
- Bulk Report Generation Tool (progress bar, download all as ZIP)

---

### F. Fees & Finance (MVP)

**Features:**
- Fee structure setup per class/grade (tuition, lunch, transport, etc.)
- Invoice generation (per student, per term)
- Payment recording (cash, mobile money, bank)
- Receipt generation and printing
- Fee balance tracking and arrears reports
- Payment history per student
- Financial reports: collections summary, arrears by class, daily cash book

**User Stories:**

1. **As a Bursar**, I want to set up fee structures for the term.
   - Navigate to "Finance → Fee Structures"
   - Create new structure: "Term 1 Fees 2026"
   - Add line items:
     - Tuition: UGX 450,000 (compulsory)
     - Lunch: UGX 120,000 (optional)
     - Transport: UGX 80,000 (optional)
     - Development Fee: UGX 50,000 (compulsory)
   - Assign to grades: P1-P7 (or customize per grade, e.g., S6 pays higher)
   - Set due date: March 15, 2026
   - Save → System auto-generates invoices for all enrolled students

2. **As an Accountant**, I want to record a payment from a parent.
   - Navigate to "Finance → Record Payment"
   - Search student: John Okello (shows outstanding balance: UGX 700,000)
   - Enter payment details:
     - Amount: UGX 350,000
     - Payment method: Mobile Money (MTN)
     - Reference number: MM123456789
     - Date: Feb 5, 2026
   - Allocate to invoice items (auto or manual)
   - Save → Generate receipt (PDF, print 2 copies: parent + school)
   - Update balance: UGX 350,000 remaining

3. **As a Bursar**, I want to view arrears and send reminders.
   - Navigate to "Finance → Arrears Report"
   - View table: Student name, class, total fees, paid, balance, days overdue
   - Filter: Balance > UGX 100,000, Overdue > 30 days
   - Select students → Export contact list (CSV) for SMS campaign
   - Send reminder: "Dear parent, your child X has an outstanding balance of UGX Y. Please clear by [date]."

**Minimal Screens:**
- Fee Structure Management (list of fee items, amounts, grade assignments)
- Invoice List (per student or bulk view, with status: Paid, Partial, Unpaid)
- Payment Recording Form (student selector, amount, method, allocation)
- Receipt Template (PDF: school header, student name, items paid, balance, QR code for verification)
- Financial Dashboard (cards: total collections today/this month/this term, arrears summary, graph)

---

### G. Communication (MVP)

**Features:**
- Announcements (post to portal, visible to all or specific roles)
- Bulk messaging preparation: Export contact lists filtered by class, payment status, etc.
- Message logs (track what was sent, when, to whom)
- Parent portal notifications (in-app alerts for new results, fees, announcements)

**User Stories:**

1. **As an Institution Admin**, I want to post an announcement.
   - Navigate to "Communication → Announcements"
   - Create new announcement:
     - Title: "Term 1 Opening Date"
     - Message: "All students to report on Feb 10, 2026 at 8:00 AM."
     - Target audience: All Parents, All Students
     - Priority: High
   - Post → Visible on parent/student portal dashboard

2. **As a Bursar**, I want to export parent contacts for fee reminders.
   - Navigate to "Communication → Export Contacts"
   - Filter: Students with balance > UGX 100,000
   - Select: Parent phone numbers
   - Export CSV with columns: Student name, Class, Parent name, Phone, Balance
   - Send to bulk SMS provider manually (or integrate in future)

3. **As a Teacher**, I want to notify parents when results are published.
   - Navigate to "Results → Publish Reports"
   - After publishing, system auto-generates notification:
     - "Dear parent, Term 1 results for [Student Name] are now available. Login to view."
   - Logged in "Communication → Message History"

**Minimal Screens:**
- Announcements Dashboard (create, edit, archive announcements)
- Contact Export Tool (filters, preview, download CSV)
- Message Log (table: date, sender, audience, subject, status)

---

### H. Parent/Student Portal (Basic)

**Features:**
- Secure login (unique credentials per parent, per student)
- View student profile (bio, photo, class, admission number)
- View attendance summary (monthly, termly)
- View fee balance and payment history
- Download report cards (current and past terms)
- View announcements
- Update contact information (parent only)

**User Stories:**

1. **As a Parent**, I want to check my child's fee balance.
   - Login to portal (email + password)
   - Dashboard shows all linked children (cards with photos)
   - Select child: Mary Nakato, P4 Blue
   - View fee summary widget:
     - Total fees: UGX 700,000
     - Paid: UGX 400,000
     - Balance: UGX 300,000
     - Last payment: Jan 15, 2026 (UGX 200,000)
   - Click "Payment History" → View detailed table
   - Download receipt for last payment

2. **As a Student**, I want to view my report card.
   - Login to portal (admission number + password)
   - Navigate to "My Results"
   - See list of available terms: Term 3 2025, Term 1 2026
   - Click "Term 1 2026" → PDF report card opens in browser
   - Download or print

3. **As a Parent**, I want to see my child's attendance.
   - Navigate to "Attendance" tab
   - View monthly calendar: Feb 2026
     - Days present: 18 (green)
     - Days absent: 2 (red) – hover shows reasons: "Sick", "Family emergency"
     - Days late: 1 (yellow)
   - Attendance percentage: 90%

**Minimal Screens:**
- Portal Login Page (email/admission # + password)
- Dashboard (child selector, summary cards: attendance %, fee balance, latest announcement)
- Profile Tab (view-only student bio, editable parent contact)
- Results Tab (list of terms, download report cards)
- Fees Tab (invoice summary, payment history, download receipts)
- Attendance Tab (calendar view, monthly summary)
- Announcements Tab (list of school notices)

---

## 5. Key Workflows

### Workflow 1: Institution Sign-Up → First Student Enrollment

**Step-by-Step:**

1. **School representative** visits website → Clicks "Start Free Trial"
2. **Registration form:**
   - Enter school name, admin email, phone, password
   - **Select institution type:** [ ] Nursery-Primary OR [ ] Secondary (S1-S6)
   - Submit
3. **Email verification:** Click link in email
4. **Login** → Redirected to Setup Wizard
5. **Setup Wizard (5 steps):**
   - Step 1: Basic info (address, logo, motto)
   - Step 2: Academic structure (year, terms, dates)
   - Step 3: Grade levels (auto-populated based on type, allow customization)
   - Step 4: Grading scales (defaults provided, allow edits)
   - Step 5: Finance config (currency, payment methods)
6. **Complete wizard** → Redirected to "Setup Checklist" dashboard
7. **Admin clicks "Add Staff":**
   - Adds Head Teacher, Bursar, Registrar (sends invites)
8. **Admin clicks "Create Classes":**
   - Navigates to Academics → Classes
   - Creates P1 Blue, P1 Red (for Primary) OR S1 East, S1 West (for Secondary)
9. **Admin clicks "Add Subjects":**
   - Reviews auto-populated subject list, adds any custom subjects
10. **Admin assigns teachers to subjects and classes**
11. **Admin clicks "Set Up Fees":**
    - Creates Term 1 fee structure, assigns to all classes
12. **Registrar clicks "Enroll First Student":**
    - Fills enrollment form (name, DOB, class: P1 Blue, guardian details)
    - Saves → Student ID generated, invoice auto-created
13. **Bursar records first payment:**
    - Searches student, records payment, prints receipt
14. **Teacher marks first attendance session:**
    - Selects class, marks students present/absent
15. **System prompts:** "Setup 90% complete! Ready to go live?"

**Outcome:** School is operational, first student enrolled, fee invoice generated, payment recorded.

---

### Workflow 2: Enroll Student → Assign Class → Generate Invoice → Record Payment → Print Receipt

**Step-by-Step:**

1. **Registrar** logs in → Navigates to "Students → Enroll New Student"
2. **Fills enrollment form:**
   - Personal Info: Full name (John Okello), Date of Birth (Jan 5, 2015), Gender (Male)
   - Admission Info: Admission Number (2026/0123), Admission Date (Feb 5, 2026)
   - Class Assignment: Grade (P2), Class (P2 Green)
   - Guardian Info:
     - Primary: Name (Mr. David Okello), Phone (+256 700 123 456), Relationship (Father)
     - Secondary: Name (Mrs. Sarah Okello), Phone (+256 701 234 567), Relationship (Mother)
   - Medical: Blood group (O+), Allergies (None)
   - Upload photo
3. **Clicks "Save & Enroll"**
4. **System actions:**
   - Generates Student ID: STU2026-0123
   - Assigns to P2 Green class
   - Checks if fee structure exists for P2
   - Auto-generates invoice:
     - Invoice #: INV-2026-T1-0123
     - Items: Tuition (UGX 400,000), Lunch (UGX 100,000)
     - Total: UGX 500,000, Due: March 15, 2026
   - Saves student record, status: Active
5. **Registrar** views confirmation page with Student ID and Invoice link
6. **Parent comes to pay fees:**
7. **Accountant** logs in → "Finance → Record Payment"
8. **Searches student:** John Okello (shows balance: UGX 500,000)
9. **Enters payment:**
   - Amount: UGX 250,000
   - Method: Mobile Money (Airtel)
   - Reference: AML123456789
   - Date: Feb 5, 2026
10. **Clicks "Record Payment"**
11. **System actions:**
    - Allocates UGX 250,000 to invoice (UGX 250,000 to tuition)
    - Updates balance: UGX 250,000 remaining
    - Generates receipt: REC-2026-0001
12. **Accountant clicks "Print Receipt":**
    - PDF opens with school logo, student name, amount paid, balance, payment method
    - Prints 2 copies (parent keeps 1, school files 1)
13. **Parent receives receipt, leaves satisfied**

**Outcome:** Student enrolled, fees partially paid, receipt issued.

---

### Workflow 3: Teacher Enters Marks → Head Verifies → Publish Report Cards

**Step-by-Step:**

1. **Academic Dean** creates assessment:
   - Navigates to "Assessments → Create Assessment"
   - Name: "End of Term 1 Exam"
   - Type: Exam, Weight: 70%, Dates: March 20-27, 2026
   - Grades: All (P1-P7 or S1-S6)
   - Saves
2. **Teachers notified** (in-app alert): "Marks entry open for Term 1 Exam"
3. **Teacher (Mr. Okello)** logs in → "Assessments → Enter Marks"
4. **Selects:**
   - Assessment: End of Term 1 Exam
   - Subject: Mathematics
   - Class: P5 Red (40 students)
5. **Enters marks** in spreadsheet view:
   - Student 1: 85/100
   - Student 2: 72/100
   - ... (all 40 students)
6. **Saves as draft** → Can edit later
7. **Submits for review** → Status changes to "Pending Approval"
8. **Notification sent to Head Teacher**
9. **Head Teacher** logs in → "Assessments → Review Marks"
10. **Views submitted marks:**
    - Class: P5 Red, Subject: Mathematics, Teacher: Mr. Okello
    - Reviews for outliers (e.g., all students scored <10 or >95)
    - Checks calculation: Average = 68%, Pass rate = 85%
11. **Approves marks** → Status: "Approved"
12. **Head Teacher** repeats for all subjects/classes
13. **Once all marks approved:**
    - Navigates to "Results → Generate Reports"
    - Selects: Term 1 2026, Grade: P5
14. **System calculates:**
    - For each student:
      - Subject averages (70% exam + 30% continuous assessment)
      - Overall average
      - Position in class
      - Grade (D1, D2, C, P, F) based on score ranges
15. **Preview report card** for sample student
16. **Clicks "Generate All Reports"** → Processing queue starts
17. **System generates 40 PDFs** (one per student in P5)
18. **Head Teacher reviews sample reports, adds comments:**
    - "Promoted to P6" or "Needs improvement in Math"
19. **Clicks "Publish Reports"**
20. **System actions:**
    - Marks results as "Published"
    - Sends notifications to parents: "Results available in portal"
    - Locks marks (no further edits)
21. **Parents log in to portal** → Download report cards
22. **School admin** can also print physical copies for distribution

**Outcome:** Marks entered, verified, report cards generated and published.

---

## 6. Data Model (High Level)

### Core Entities & Relationships

```
Institution (Tenant)
├── id, name, slug, type (Nursery-Primary | Secondary), logo, address, currency
├── AcademicYear[]
│   ├── id, year (2026), start_date, end_date, institution_id
│   └── Term[]
│       └── id, name (Term 1), start_date, end_date, academic_year_id
│
├── GradeLevel[] (auto-seeded based on institution type)
│   ├── id, name (P1, S1), code, display_order, institution_id
│   └── Class/Stream[]
│       ├── id, name (P1 Blue, S1 East), capacity, grade_level_id, academic_year_id
│       └── ClassTeacher (teacher_id)
│
├── Subject[]
│   ├── id, name (Mathematics), code, type (compulsory/optional), grade_levels[]
│   └── SubjectComponent[] (for Secondary, e.g., Paper 1, Paper 2)
│
├── Student[]
│   ├── id, admission_number, full_name, dob, gender, photo, status (Active, Transferred, etc.)
│   ├── current_class_id, institution_id
│   ├── Guardian[]
│   │   └── id, name, phone, email, relationship, is_primary
│   ├── AttendanceRecord[]
│   │   └── id, date, status (Present, Absent, Late), reason, class_id
│   ├── EnrollmentHistory[]
│   │   └── id, class_id, academic_year_id, promotion_status
│   ├── Mark[]
│   │   └── id, assessment_id, subject_id, score, grade, remarks
│   └── Invoice[]
│       ├── id, invoice_number, total_amount, paid_amount, balance, due_date
│       ├── InvoiceItem[]
│       │   └── id, fee_item_id, amount
│       └── Payment[]
│           └── id, amount, payment_method, reference, date, receipt_number
│
├── Staff[]
│   ├── id, full_name, email, phone, role (Teacher, Head, Bursar, etc.), employment_type
│   ├── TeacherProfile (if role = Teacher)
│   │   ├── subjects_qualified[]
│   │   └── TeacherAssignment[]
│   │       └── id, class_id, subject_id, academic_year_id, term_id
│   └── User (for login)
│       └── id, email, password_hash, role, permissions[]
│
├── Assessment[]
│   ├── id, name, type (Exam, CA), weight, date, term_id, grade_levels[]
│   └── Mark[] (linked to Student, Subject)
│
├── ReportCard[]
│   ├── id, student_id, term_id, overall_average, position, division (Secondary), status (Published)
│   ├── ReportCardItem[]
│   │   └── id, subject_id, score, grade, remarks
│   └── Comments (teacher_comment, head_teacher_comment)
│
├── FeeStructure[]
│   ├── id, name, academic_year_id, term_id, grade_levels[]
│   └── FeeItem[]
│       └── id, name (Tuition, Lunch), amount, is_compulsory
│
├── Announcement[]
│   └── id, title, message, target_audience (roles[]), priority, date_posted
│
└── AuditLog[]
    └── id, user_id, action (create_student, record_payment, publish_results), timestamp, details
```

**Key Relationships:**
- **Institution → AcademicYear → Term** (1:N:N hierarchy)
- **GradeLevel → Class** (1:N, class belongs to one grade)
- **Class → Student** (N:M via enrollment, but 1:N for current class)
- **Student → Guardian** (N:M, one student can have multiple guardians)
- **Teacher → Class/Subject** (N:M via TeacherAssignment)
- **Student → Assessment → Mark** (N:M:N via marks table)
- **Student → Invoice → Payment** (1:N:M)
- **ReportCard** is aggregated from Marks for a given term

---

## 7. Non-Functional Requirements

### Security
- **Multi-Tenancy:** Complete data isolation per institution (schema-per-tenant or row-level security)
- **Authentication:** Email + password (with optional 2FA for admins in future)
- **Authorization:** Role-based access control (RBAC) enforced at API level
- **Audit Logging:** All critical actions logged (user, timestamp, action, before/after state):
  - Student enrollment/transfer
  - Payment recording
  - Mark entry/approval
  - Results publishing
  - Fee structure changes
- **Data Encryption:** SSL/TLS for data in transit, encrypted DB backups
- **Password Policy:** Min 8 characters, must include uppercase, lowercase, number
- **Session Management:** Auto-logout after 30 minutes of inactivity

### Performance
- **Target Load:** 1,000-5,000 students per institution
- **Response Time:**
  - Page load: <2 seconds on 3G connection
  - Report generation: <5 seconds for single student, <2 minutes for batch (100 students)
- **Concurrent Users:** Support 100+ concurrent users per institution (peak during results day)
- **Database Optimization:** Indexes on frequently queried fields (student_id, class_id, date)
- **Caching:** Cache institution settings, grade levels, fee structures
- **File Storage:** Cloud storage (AWS S3, Google Cloud Storage) for PDFs, photos (max 5GB per institution in MVP)

### Offline/Low Bandwidth Considerations (Uganda Context)
- **Progressive Web App (PWA):** Works offline for read-only tasks (view cached attendance, results)
- **Compressed Assets:** Minified CSS/JS, optimized images (WebP format)
- **Lazy Loading:** Load components on demand (e.g., report card PDFs fetch on click)
- **Offline Attendance:** Teachers can mark attendance offline → syncs when online
- **SMS Fallback:** For parents without internet, critical notifications via SMS
- **Local Server Option:** Schools with no reliable internet can deploy on local server + periodic cloud sync

### Backups & Data Export
- **Automated Backups:** Daily incremental, weekly full backup to cloud + local copy
- **Retention:** 30 days rolling (daily), 6 months (weekly), 2 years (termly snapshots)
- **Data Export:** CSV export for all tables (students, marks, payments) for school records
- **Disaster Recovery:** Restore from backup in <4 hours

### Privacy & Compliance
- **Data Privacy:** Comply with local data protection laws (Uganda Data Protection Act)
- **Consent:** Parents opt-in for SMS/email notifications
- **Student Data Access:** Restricted to authorized staff only (teachers see only assigned classes)
- **Data Retention:** Archived students (graduated/transferred) retained for 7 years, then anonymized

### Logging & Monitoring
- **Error Logging:** All application errors logged (Sentry or similar)
- **Performance Monitoring:** Track page load times, API response times
- **Uptime Monitoring:** 99.5% uptime SLA (MVP target)

---

## 8. Tech & Architecture Suggestion

### Recommended Stack (Web-Based)

**Frontend:**
- **Framework:** React.js or Vue.js (responsive, mobile-first)
- **UI Library:** Tailwind CSS + Shadcn/UI or Material-UI (clean, accessible components)
- **State Management:** Redux or Zustand
- **PWA:** Service workers for offline support
- **PDF Generation:** jsPDF or react-pdf for client-side report generation (or server-side with Puppeteer)

**Backend:**
- **Framework:** Node.js (Express) OR Django/FastAPI (Python) OR Laravel (PHP)
- **API:** RESTful API (consider GraphQL for complex queries in future)
- **Authentication:** JWT tokens + refresh tokens
- **Background Jobs:** Bull (Node.js) or Celery (Python) for batch report generation, email queues

**Database:**
- **Primary:** PostgreSQL (robust, supports JSONB for flexible fields, good for multi-tenancy)
- **Caching:** Redis (session management, cache institution config)
- **File Storage:** AWS S3 or Google Cloud Storage (or MinIO for self-hosted)

**Deployment:**
- **Cloud:** AWS (EC2 + RDS), Google Cloud, DigitalOcean, or Heroku (MVP quick start)
- **Containerization:** Docker + Docker Compose (easy deployment, scaling)
- **CI/CD:** GitHub Actions or GitLab CI for automated testing and deployment
- **CDN:** Cloudflare for static assets (images, PDFs)

**Optional (Local Deployment):**
- **On-Premise:** Ubuntu server + Docker, local PostgreSQL, nginx reverse proxy
- **Sync:** Cron job to sync local DB to cloud nightly (for backup)

### Architecture Diagram (High Level)

```
┌─────────────────────────────────────────────────────────────┐
│                         FRONTEND                            │
│  React/Vue PWA (Web + Mobile-responsive)                    │
│  - Admin Dashboard  - Teacher Portal  - Parent Portal       │
│  - Student Portal   - Public Website                        │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTPS (REST API)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                      BACKEND API                            │
│  Node.js/Django + Express/FastAPI                           │
│  - Authentication (JWT)  - RBAC Middleware                  │
│  - Business Logic        - Validation                       │
│  - Background Jobs (Report Gen, Notifications)              │
└────────┬──────────────────────┬─────────────────────────────┘
         │                      │
         ▼                      ▼
┌─────────────────┐   ┌──────────────────┐
│   PostgreSQL    │   │   Redis Cache    │
│  (Multi-tenant) │   │  (Sessions, Cfg) │
└─────────────────┘   └──────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│       File Storage (S3/MinIO)           │
│  - Student photos, Report PDFs, Logos   │
└─────────────────────────────────────────┘

External Integrations (Future):
- SMS Gateway (Twilio, AfricasTalking)
- Email (SendGrid, AWS SES)
- Payment Gateway (Flutterwave, Pesapal)
```

### Multi-Tenancy Strategy

**Option 1: Schema-per-Tenant (Recommended for MVP)**
- Each institution gets its own database schema
- Pros: Strong data isolation, easier to scale individual schools
- Cons: More complex migrations

**Option 2: Row-Level Security**
- Single schema, `institution_id` column in all tables
- Pros: Simpler architecture, easier maintenance
- Cons: Risk of data leakage if query filters fail

**Chosen:** Schema-per-tenant for security, use tenant-aware connection pooling.

---

## 9. MVP Milestones

### Phase 1: Foundation & Onboarding (Weeks 1-4)

**Deliverables:**
- [ ] Multi-tenant infrastructure setup (DB schema, subdomain routing)
- [ ] User authentication and RBAC framework
- [ ] Institution onboarding wizard (5 steps)
- [ ] Admin dashboard with setup checklist
- [ ] Grade level and class management
- [ ] Staff/teacher registration and role assignment
- [ ] Subject catalog setup

**Acceptance Criteria:**
- An institution can sign up, complete setup, and create first class
- Admin can add users with different roles
- Teachers can log in and see assigned classes

---

### Phase 2: Core Student & Academic Management (Weeks 5-8)

**Deliverables:**
- [ ] Student enrollment workflow
- [ ] Student profile and guardian management
- [ ] Class allocation and transfers
- [ ] Teacher-subject-class assignments
- [ ] Attendance marking interface (daily, by class)
- [ ] Attendance reports (student summary, class trends)
- [ ] Simple timetable viewer (upload PDF or manual entry)

**Acceptance Criteria:**
- Registrar can enroll 50 students in <1 hour
- Teachers can mark attendance for 40-student class in <5 minutes
- Head teacher can view attendance reports by class

---

### Phase 3: Assessments, Results & Reports (Weeks 9-12)

**Deliverables:**
- [ ] Assessment setup (exams, continuous assessment)
- [ ] Mark entry interface (spreadsheet-like)
- [ ] Mark approval workflow (teacher submit → head review)
- [ ] Grade calculation engine (adaptable: Primary vs Secondary)
- [ ] Report card template (PDF):
  - [ ] Primary version (subject scores + remarks)
  - [ ] Secondary version (aggregates + division)
- [ ] Bulk report card generation (batch processing)
- [ ] Results publishing workflow

**Acceptance Criteria:**
- Teacher can enter marks for 40 students in <15 minutes
- System generates 100 report cards in <5 minutes
- Reports adapt correctly based on institution type

---

### Phase 4: Fees, Finance & Payments (Weeks 13-16)

**Deliverables:**
- [ ] Fee structure setup (per class, per term)
- [ ] Invoice auto-generation (on student enrollment)
- [ ] Payment recording interface
- [ ] Receipt generation (PDF, printable)
- [ ] Fee balance tracking (per student)
- [ ] Arrears report (filterable by class, amount, overdue days)
- [ ] Financial dashboard (collections summary, graphs)
- [ ] Payment history and export (CSV)

**Acceptance Criteria:**
- Bursar can set up fees for 10 classes in <30 minutes
- Accountant can record payment and print receipt in <2 minutes
- System accurately calculates balances and prevents double payments

---

### Phase 5: Parent Portal, Communication & Launch Prep (Weeks 17-20)

**Deliverables:**
- [ ] Parent/student portal (login, dashboard)
- [ ] Portal features:
  - [ ] View student profile
  - [ ] View attendance summary
  - [ ] View fee balance and payment history
  - [ ] Download report cards
  - [ ] View announcements
- [ ] Announcement posting (admin/head teacher)
- [ ] Contact export tool (for SMS campaigns)
- [ ] Audit logging (finance, results)
- [ ] Data export (CSV for all key tables)
- [ ] User documentation (admin guide, teacher guide, parent FAQ)
- [ ] Beta testing with 3-5 pilot schools
- [ ] Bug fixes and performance optimization

**Acceptance Criteria:**
- Parents can log in and view all child data
- System handles 500 concurrent users without slowdown
- All major bugs resolved, ready for public launch

---

## 10. Future Enhancements (Post-MVP)

### Phase 6: Advanced Features (v2.0)
- **Automated Timetable Scheduling:** AI-powered conflict detection and optimization
- **Library Management:** Book catalog, borrowing/return tracking, fines
- **Transport Management:** Bus routes, student allocation, driver assignment
- **Advanced Analytics:** Predictive insights (at-risk students, fee collection forecasting)
- **Mobile Apps:** Native iOS/Android apps for parents and teachers
- **E-Learning/LMS:** Assignment uploads, quizzes, video lessons
- **Online Payment Gateway:** Integrate mobile money APIs (MTN, Airtel), Flutterwave, Pesapal
- **Live SMS/WhatsApp Integration:** Direct messaging from platform
- **Hostel/Boarding Management:** Bed allocation, visitor logs

### Phase 7: HR & Operations (v3.0)
- **Payroll:** Salary calculation, tax deductions, pay slips
- **Leave Management:** Leave requests, approvals, balances
- **Performance Appraisals:** Staff evaluations, goal setting
- **Inventory & Assets:** Track books, computers, furniture
- **Procurement:** Purchase orders, supplier management

### Phase 8: Advanced Academics (v4.0)
- **Curriculum Mapping:** Align subjects to national curriculum standards
- **Lesson Planning:** Teachers create and share lesson plans
- **Discipline Tracking:** Incident reports, disciplinary actions
- **Alumni Management:** Graduate database, events, fundraising
- **Multi-Campus Support:** Manage multiple branches under one institution
- **AI-Powered Insights:** Student performance predictions, personalized learning paths

---

## Appendix: Sample Screens & Wireframes (Descriptions)

### 1. Institution Onboarding - Step 3: Grade Levels

**Layout:**
- Header: "Set Up Grade Levels" (Progress: 3/5)
- Instruction: "We've pre-populated grades based on your institution type. Customize as needed."
- **Left Panel:**
  - List of pre-populated grades (editable):
    - [ ] Baby Class (rename/delete)
    - [ ] Middle Class
    - [ ] Top Class
    - [x] P1
    - [x] P2
    - ... P7
  - Button: "+ Add Custom Grade"
- **Right Panel:**
  - Preview: "Your grade structure"
  - Tree view: Nursery → Primary (P1-P7)
- Footer: [Back] [Next: Grading Scales →]

---

### 2. Student Enrollment Form

**Layout:**
- Tabs: Personal | Guardian | Class | Medical
- **Personal Tab:**
  - Fields: Full Name*, Date of Birth*, Gender* (dropdown)
  - Admission Number* (auto-generate option), Admission Date*
  - Photo upload (drag & drop)
- **Guardian Tab:**
  - Primary Guardian: Name*, Phone*, Email, Relationship* (dropdown)
  - [+ Add Secondary Guardian]
- **Class Tab:**
  - Grade Level* (dropdown: P1-P7), Class/Stream* (dropdown: P1 Blue, P1 Red)
- **Medical Tab:**
  - Blood Group (dropdown), Allergies (text), Medical Conditions (text)
- Footer: [Cancel] [Save as Draft] [Enroll Student →]

---

### 3. Attendance Marking Interface

**Layout:**
- Header: Class: P3 Green | Date: Feb 5, 2026 [◄ Previous Day | Today | Next Day ►]
- Search: Filter students by name
- **Student List (Table):**
  - Columns: Photo | Name | Admission # | Status | Time | Notes
  - Rows (40 students):
    - John Okello | 2026/001 | [Present ✓ | Absent | Late] | 8:00 AM | [Add note]
  - Default: All "Present"
- **Summary Panel (Right):**
  - Total: 40 | Present: 38 | Absent: 2 | Late: 0
- Footer: [Cancel] [Save Attendance]

---

### 4. Report Card Template (Primary)

**PDF Layout:**
```
┌─────────────────────────────────────────────────────────────┐
│ [School Logo]          ST. MARY'S PRIMARY SCHOOL            │
│                     P.O. Box 123, Kampala                   │
│                  TERM 1 REPORT CARD - 2026                  │
├─────────────────────────────────────────────────────────────┤
│ Name: OKELLO JOHN         │ Class: P5 BLUE                  │
│ Admission #: 2026/0123    │ Position: 5/40                  │
├───────────────────┬─────────┬───────┬──────────────────────┤
│ SUBJECT           │ MARKS   │ GRADE │ TEACHER'S REMARKS    │
├───────────────────┼─────────┼───────┼──────────────────────┤
│ English           │ 78      │ D2    │ Good progress        │
│ Mathematics       │ 85      │ D1    │ Excellent            │
│ Science           │ 72      │ D2    │ Needs more practice  │
│ Social Studies    │ 80      │ D1    │ Very good            │
│ ...               │ ...     │ ...   │ ...                  │
├───────────────────┼─────────┼───────┼──────────────────────┤
│ TOTAL             │ 690/800 │       │                      │
│ AVERAGE           │ 78%     │       │                      │
├─────────────────────────────────────────────────────────────┤
│ Teacher's Comment: John has shown consistent improvement    │
│ throughout the term. Encourage him to read more.            │
├─────────────────────────────────────────────────────────────┤
│ Head Teacher's Comment: Promoted to P6. Well done!          │
├─────────────────────────────────────────────────────────────┤
│ Opening Date: May 6, 2026  │ Sign: ____________             │
└─────────────────────────────────────────────────────────────┘
```

---

### 5. Financial Dashboard

**Layout:**
- **Top Cards (Row):**
  - Today's Collections: UGX 5,400,000 (↑ 12%)
  - This Month: UGX 45,000,000 (Target: UGX 60M)
  - Total Arrears: UGX 12,000,000 (120 students)
  - Payment Rate: 75% (on time)
- **Middle Section:**
  - **Left:** Collections Graph (line chart, last 30 days)
  - **Right:** Arrears by Class (bar chart: P1: UGX 2M, P2: UGX 1.5M...)
- **Bottom Table:** Recent Payments
  - Columns: Date | Student | Class | Amount | Method | Receipt # | [View]
  - Example: Feb 5 | John Okello | P5 Red | UGX 250,000 | Mobile Money | REC-001

---

## Summary

This MVP specification provides a **complete blueprint** for a Standard School Management System tailored to Ugandan schools (Nursery-Primary and Secondary S1-S6). The system is **multi-tenant**, **adaptable** (auto-configures based on institution type), and covers **core workflows**: student enrollment, attendance, assessments, fees, and parent communication.

**Key Differentiators:**
- Institution type-driven configuration (Primary vs Secondary grading)
- Low-bandwidth optimizations (PWA, offline attendance)
- Ugandan context (mobile money, SMS fallback)
- Clear RBAC for 9+ user roles
- Scalable architecture (handles 1,000-5,000 students)

**Next Steps:**
1. Validate with 3-5 pilot schools
2. Build Phase 1 (Weeks 1-4) and iterate
3. Launch beta by Week 20

---

**End of Specification**
