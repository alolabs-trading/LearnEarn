# Samiti Hostel Learn & Earn Tracker

## Project Context

This is a local web application for tracking students staying in an NGO hostel who are affiliated with the NGO's Learn & Earn initiative.

The application is implemented as a single static HTML file with embedded CSS and JavaScript:

- `index.html`

Data is stored in the browser using `localStorage`, so records remain available in the same browser until local storage is cleared.

## Current Features

### Role-Based Login

- Registration and login for three roles:
  - Student
  - Learn & Earn Department Head
  - Work Provider
- Role-restricted navigation after login.
- Department Head can manage hostels, attendance, documents, work approvals, applications, and reports.
- Student can access their own dashboard, profile, approved work opportunities, applications, and document checklist.
- Work Provider can submit work opportunities and view student applications for their approved work.

Demo accounts:

```text
head@samiti.example / demo123
provider@example.com / demo123
anjali@student.example / demo123
```

### Dashboard

- Active student count.
- Hostel-wise Learn & Earn participation summary.
- Monthly student earning summary.
- Recent student records.

### Student Profiles

- Add, edit, search, and delete student records.
- Store guardian details, village/city, education, institution, hostel allocation, Learn & Earn role, earnings, and notes.
- Track student statuses such as Active, Admission Pending, Alumni, Left Hostel, and Suspended.

### Hostel Management

- Multiple hostel names.
- Add hostels manually with hostel name, location, contact person, contact phone, and notes.
- Hostel-wise list of active Learn & Earn students.
- Student role, education, and monthly earning under each hostel.

### Attendance

- Daily hostel attendance by date.
- Work/training attendance for Learn & Earn tracking.
- Optional remarks per student.

### Learn & Earn Work Flow

- Work Provider submits work with type of work, location, payment per hour, hours, seats, contact person, requirements, and detailed work description.
- Submitted work goes to the Learn & Earn Department Head for checking.
- Department Head approves or rejects work with a review note.
- Approved work appears on student dashboards and in the student Learn & Earn section.
- Students can apply to approved work.
- Student application details are visible to both the Department Head and the Work Provider.

### Documents

- Checklist for Aadhaar, guardian consent, education proof, and bank details.
- Missing document count and completion labels.

### Reports

- Management summary cards.
- Consolidated report view.
- Hostel-wise report filter.
- Hostel-wise summary covering active students, Learn & Earn students, monthly earning, and pending documents.
- Student-wise report covering education, hostel, program, documents, and attendance.
- JSON export of all local data.

## How To Run Locally

Open Terminal and run:

```bash
cd "/Users/ryancomp/Documents/New project"
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open this URL in a browser:

```text
http://127.0.0.1:8000/
```

Keep the Terminal window open while using the app.

To stop the server, press:

```text
Ctrl+C
```

## Current Local Path

Project folder:

```text
/Users/ryancomp/Documents/New project
```

Main app file:

```text
/Users/ryancomp/Documents/New project/index.html
```

README file:

```text
/Users/ryancomp/Documents/New project/README.md
```

## Important Implementation Details

- This is a frontend-only prototype.
- No backend server or database is configured.
- Browser `localStorage` is used for persistence.
- Login and role restrictions are simulated in the browser and are not production authentication.
- Document upload is not implemented yet; the current version tracks document checklist status only.
- JSON export is available from the dashboard.

## Future Improvements

- Add login and role-based access for admin, warden, coordinator, and accountant.
- Add a backend API and database.
- Add secure document upload and storage.
- Add Excel/PDF exports.
- Add donor/sponsor mapping per student.
- Add SMS/WhatsApp/email notifications for absences and missing documents.
- Add audit logs for sensitive changes.
- Add import from spreadsheet for existing student records.

## Marathi Summary

हे अ‍ॅप NGO hostels मधील Learn & Earn initiative शी जोडलेल्या विद्यार्थ्यांचे tracking करण्यासाठी आहे. यात role-based login, student profiles, hostel-wise student lists, attendance, Learn & Earn work details, document checklist, consolidated reports, आणि hostel-wise reports आहेत. सध्या हे static frontend prototype आहे आणि data browser localStorage मध्ये save होते.
