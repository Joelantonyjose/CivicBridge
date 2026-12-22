
# CivicBridge — Requirements Checklist

## 1. Authentication
- [ ] A new user can register.
- [ ] Duplicate usernames are rejected.
- [ ] A registered user can log in.
- [ ] Invalid login credentials are rejected.
- [ ] Users can log out securely.
- [ ] Passwords are stored securely using hashing.

## 2. Citizen Module
- [ ] A Citizen can submit a report.
- [ ] A Citizen can view their own reports.
- [ ] A Citizen can edit their own Pending reports.
- [ ] A Citizen cannot edit another user's reports.
- [ ] A Citizen cannot edit Resolved reports.
- [ ] A Citizen can delete their own Pending reports.
- [ ] A Citizen cannot delete another user's reports.
- [ ] A Citizen cannot delete Resolved reports.

## 3. Representative Module
- [ ] A Representative can access the Representative dashboard.
- [ ] A Representative can view submitted reports.
- [ ] A Representative can resolve Pending reports.
- [ ] A Representative cannot resolve an already Resolved report.
- [ ] A Citizen cannot access Representative-only functionality.

## 4. Issues and Search
- [ ] Users can view the issues listing.
- [ ] Users can search for reports.
- [ ] Users can filter reports by status.
- [ ] Search and filters return appropriate results.

## 5. Security
- [ ] Unauthorized users cannot access protected pages.
- [ ] Users cannot bypass ownership restrictions through direct URLs.
- [ ] State-changing operations reject unauthorized requests.
- [ ] Forms enforce CSRF protection.
- [ ] Invalid and oversized inputs are handled safely.

## 6. User Interface
- [ ] Home page displays correctly.
- [ ] Issues page displays correctly.
- [ ] Citizen pages display correctly.
- [ ] Representative dashboard displays correctly.
- [ ] Layout works on smaller screens.
- [ ] Buttons, navigation links and forms work correctly.
