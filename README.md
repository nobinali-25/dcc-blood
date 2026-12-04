# 🩸 DCC Blood Bank — Campus Blood Donor Management Portal

A mobile-responsive, zero-cost **Serverless Web Application** built for **Dhaka City College (CSE Department)** to streamline emergency blood requests, track donor availability, and coordinate support seamlessly.

🔗 **Live Portal:** [https://dccblood.netlify.app](https://dccblood.netlify.app)

---

## ✨ Key Features

- **Smart Eligibility & Priority Sorting:** Automatically calculates the 120-day post-donation cooldown period and sorts eligible donors at the top, followed by donors closest to becoming eligible again.
- **Instant Multi-Criteria Filtering:** Real-time search and filtering by blood group (`A+`, `A-`, `B+`, `B-`, `O+`, `O-`, `AB+`, `AB-`), batch, location/area, or donor name.
- **One-Tap Direct Call:** Normalized phone number handling (`01XXXXXXXXX`) ensuring leading zeros are preserved across Google Sheets, UI display, and mobile dialer links (`tel:`).
- **Admin-Protected Management:** Role-based authentication to securely add new donors and update last donation dates (`Mark Donated Today`) with instant cooldown activation.
- **Dynamic Emergency Help Directory:** Floating `Help` button fetching live coordinator contacts from Google Sheets with one-click Phone Call and WhatsApp (`wa.me`) integration.
- **Donor & Recipient Guidelines:** Bilingual safety checklists and instructions for both blood donors and patient attendants.

---

## 🛠️ Tech Stack & Architecture

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Hosted on **Netlify**)
- **Backend / REST API:** Google Apps Script (`doGet` & `doPost` JSON endpoints)
- **Database:** Google Sheets (`Donors`, `Admins`, and `Support` tabs)

```text
[ Netlify Frontend (index.html) ]
             │
             ▼  (Fetch API: GET / POST JSON)
[ Google Apps Script (Code.gs) ]
             │
             ▼  (SpreadsheetApp)
[ Google Sheets Database (Donors | Admins | Support) ]
