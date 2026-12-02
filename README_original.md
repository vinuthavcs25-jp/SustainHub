# SustainHub – Reuse, Share & Donate

A Flask + SQLite educational web application. This updated version adds individual donor decisions, NGO registration and admin verification, and a pet-food sharing category.

## Roles and permissions

### Individual user / donor
- Register, log in and publish unused items.
- Browse and request items from other users.
- See incoming requests on the personal dashboard.
- **Only the owner/donor can Accept or Reject a request for their own item.**
- Track outgoing request status.

### NGO
- Register through **NGO registration** and submit organisation details plus a registration certificate (PDF/JPG/PNG, max 5 MB).
- NGO accounts remain Pending until an admin reviews and approves them.
- Only Approved NGOs can log in to the NGO dashboard and request available items.
- NGOs can view their donation request status. They cannot approve or reject their own NGO application.

### Admin
- Create the admin account using the command below.
- Review NGO registration details and certificate; Approve or Reject applications.
- View users, listings and request activity. Admin has no Accept/Reject controls for individual item requests; those belong to item owners.

## Pet Food & Animal Supplies
- Added as an item category.
- For this initial version, pet food listings must be sealed/unopened and have a future expiry date.
- Do not list opened, damaged, recalled, contaminated or expired food. The recipient should check suitability for their animal and follow storage instructions.

## Run in Windows / VS Code

Open this folder in VS Code → Terminal → New Terminal.

```powershell
python -m pip install -r requirements.txt
python app.py --create-admin
python app.py
```

Create the admin only once. The create-admin command asks for admin name, email and password. Then open:

- Website: http://127.0.0.1:5000
- User registration: http://127.0.0.1:5000/register
- NGO registration: http://127.0.0.1:5000/ngo/register
- Admin dashboard: http://127.0.0.1:5000/admin

Keep the terminal open while using the website. Press Ctrl+C to stop the server.

## Test workflow

1. Create an admin account and log in as admin.
2. Register a normal user and publish an item.
3. Register a second normal user and request the item.
4. Log in as the item owner: Accept or Reject the incoming request in **My dashboard**.
5. Register an NGO using the NGO registration page and upload a certificate.
6. As admin, open Admin → NGO verification and Approve or Reject the NGO.
7. After approval, log in with the NGO account, browse items and submit a request. The item owner makes the Accept/Reject decision.
8. To test pet food, choose **Pet Food & Animal Supplies**, select **Sealed / Unopened**, and enter an expiry date in the future.

## Project structure

- `app.py` – Flask routes, authentication, permissions and SQLite operations
- `templates/` – HTML pages
- `static/style.css` – styling
- `static/script.js` – item listing, filtering and request interactions
- `uploads/` – NGO certificates submitted for admin review
- `sustainhub.db` – created automatically on first run

## Notes

This is a local educational prototype, not production-ready. Before public deployment add CSRF protection, secure cookie settings, HTTPS, rate limiting, robust document validation, privacy controls and a proper organisation verification process. The certificate upload is stored locally and is only accessible to an admin in this prototype.
