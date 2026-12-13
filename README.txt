HARTEK CNF MANAGEMENT SYSTEM — QUICK START

FILES (all in the ZIP root; no subdirectories)
- index.html: responsive CNF application
- manifest.json: installable PWA metadata
- sw.js: basic offline app shell
- README.txt: this guide

RUN
1. Extract the ZIP.
2. Open index.html in a modern browser (Chrome, Edge or Safari).
3. For install/offline PWA support, serve the folder over HTTPS or localhost, then use
   the browser's Install App / Add to Home Screen option.
4. On iPhone, host on HTTPS, open in Safari, Share > Add to Home Screen.

FEATURES
- Five tabs: CND Dashboard, CNF Preparation, CNF Register, Review & Approval, Projects.
- CNF Type: Supply / Services.
- Detailed line-item calculation based on the supplied CNF.xlsx:
  original vs amended quantity/rate/amount, variation, GST, totals and budget balance.
- Conditional approval route:
  DGM Projects when applicable; Services route through Construction Manager and
  Construction Head; Engineering review when identified as engineering-related;
  Project Head; BU Head; CEO when variation including GST exceeds INR 25,00,000
  and CNF is marked out of budget; SCM final authority.
- Reject/return with mandatory remarks; returned/rejected CNFs can be resubmitted.
- SCM closure requires remarks.
- Dashboard stage ageing; 48-hour threshold is flagged.
- Project master protected by demo password HARTEK.
- JSON export; browser localStorage persistence.

IMPORTANT PROTOTYPE LIMITATIONS
This is a front-end prototype, not a production multi-user workflow server.
Data is stored in the current browser only. Different users/devices do not share records.
"Prepare Email" opens a pre-addressed email draft using the device's mail handler; it
does not automatically send email. 48-hour alerts are displayed in the dashboard but
cannot run as background email reminders while the app is closed.
The acting approver is entered by the user; this prototype does not authenticate roles.
The Project Head password is visible in client-side code and is not secure access control.

PRODUCTION DEPLOYMENT REQUIRED
To enable the requested automatic site-to-site forwarding, identity/role-based access,
server-side 48-hour scheduled reminders, audit-grade approvals and email delivery:
- Deploy a backend API and central database (e.g. PostgreSQL).
- Add SSO or secure authentication and role/permission management.
- Configure SMTP / Microsoft 365 Graph / approved mail relay and approver email directory.
- Run a server scheduler/queue for reminders at 48 hours, with escalation rules.
- Store uploaded supporting documents and maintain immutable approval/audit logs.
- Replace the demo Project Head password with authenticated Project Head permissions.
- Configure actual project master and company approval directory.

FINANCIAL NOTE
The CNF workbook provides the detailed calculation layout and sample fields. This app
calculates revised and original PO amounts from item rows. Budget balance is shown as
Budget less Revised PO value. CNF variation is Revised less Original PO value. GST is
applied to the variation for the displayed variation-including-GST figure.
Confirm your finance team's required GST/tax treatment and approval threshold basis
before production use.
