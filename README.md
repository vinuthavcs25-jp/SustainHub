# SustainHub – modified project

Flask + SQLite prototype with separate User, NGO and Admin login pages and a direct-to-NGO donation workflow.

## What's changed
- Separate role-specific login URLs: `/login?role=user`, `/login?role=ngo`, `/login?role=admin`.
- Login checks the selected role as well as email/password.
- NGO registration remains subject to admin approval.
- The Share an Item page includes **Donate directly to an NGO** and lists only approved NGOs.
- A direct NGO donation creates a linked donation record. It appears in the selected NGO's dashboard and the donor's dashboard.
- Approved NGOs can Accept or Reject incoming direct donation requests. The donor dashboard shows the status.
- Admin dashboard can approve/reject NGO registrations and view donation activity.
- Existing SQLite database was copied into this ZIP as `sustainhub.db`; the app adds the new donation fields/table on first run. Keep a backup of your original DB before replacing anything.

## Run on Windows / VS Code
1. Extract this ZIP.
2. Open the extracted `sustainhub_modified` folder in VS Code.
3. In Terminal run:

```powershell
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
python app.py --create-admin
python app.py
```

Create the admin only once. If an admin account already exists in the included database, skip `python app.py --create-admin` and use that account. Open `http://127.0.0.1:5000`.

## Main pages
- Home: `/`
- User login: `/login?role=user`
- NGO login: `/login?role=ngo`
- Admin login: `/login?role=admin`
- User registration: `/register`
- NGO registration: `/ngo/register`
- Browse items: `/browse`

## Direct NGO donation test
1. Log in as admin and approve at least one NGO application.
2. Log in as an individual user and open **Share an item**.
3. Select **Donate directly to an NGO**, choose an approved NGO and publish.
4. Log in to that NGO account. The request appears in **Incoming direct donations**.
5. The NGO accepts or rejects it. The donor can see the updated status in their dashboard.

## Notes
This is an educational local prototype. Before public deployment, add CSRF protection, secure cookie settings, HTTPS, rate limiting, robust file scanning/validation, privacy controls and a verified collection/hand-over process. The included database is a starting copy of the database supplied with the project; do not overwrite your only original backup.
