# 📧 Email Notification Flow

## Account Creation
When a teacher account is created:
- Credentials are sent to the teacher’s email using **SendGrid API**.

## Login Alerts
Each time a teacher logs in:
- A security email is sent to their registered email address.

## Excel Attendance Export
When a teacher requests attendance for a specific date:
- The system generates an **Excel file** and sends it as an email attachment.

## Technology Used
- **SendGrid API** for sending emails
- **Python** for integration and automation
