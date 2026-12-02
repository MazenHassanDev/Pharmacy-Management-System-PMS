# Pharmacy-Management-System--PMS-

# Team Roles

Each member owns one area of the system from start to finish: its part of the design, its code, its GUI screens and its tests. Each member also has one shared role that supports the whole team.

| Member | Area | Shared role |
|---|---|---|
| [Member 1 name] | Accounts and Security | Repo and Database Lead |
| [Member 2 name] | Stock, Orders and Complaints | Scrum Master |
| [Member 3 name] | Prescriptions and Patients | Testing Lead |
| [Member 4 name] | Payments and Reports | Documentation Lead |

---

## Member 1: [Name] – Accounts and Security

**What it does:**
Controls who can get into the system and what they're allowed to do. Builds the login screen, creates the 5 staff roles (Counter Assistant, Stock Manager, Finance Manager, Lead Pharmacist, System Manager), and makes sure each role only sees its own screens. Keeps the audit log, a record of who did what and when. Sets up the database that everyone else uses.

**Example:**
A Counter Assistant logs in. They see the counter screen, but the finance and stock screens are hidden from them. When they process a sale, the audit log records: *"Counter Assistant Sara – processed sale #102 – 03/12/2026 10:15"*.

**Shared role – Repo and Database Lead:**
Sets up the GitHub repo, checks other members' code before it's merged, and keeps the database structure consistent.

---

## Member 2: [Name] – Stock, Orders and Complaints

**What it does:**
Controls the medicines. Adds, edits and removes medicines (name, dosage, purpose, expiry date), warns when stock is low or close to expiry, and orders more from suppliers, following each order from placed to processing to dispatched. Also handles complaints: a patient reports a problem, it's given a category and severity level, assigned to a staff member, and its status is tracked until it's resolved.

**Example:**
Paracetamol drops to 5 boxes and the system flags it as low stock. The Stock Manager places an order with the supplier, and its status moves from *Placed → Processing → Dispatched*. Separately, a patient reports a rash after taking a medicine. A complaint is logged as "Side effect – High severity" and assigned to the Lead Pharmacist.

**Shared role – Scrum Master:**
Runs the team meetings, keeps the task board up to date, and tracks progress in each sprint.

---

## Member 3: [Name] – Prescriptions and Patients

**What it does:**
Controls what happens at the counter. Records patients and their prescriptions, checks they are who they say they are (name, date of birth, postcode), and sends restricted medicines to the Lead Pharmacist to approve before they're handed over. Also handles patients asking for a non-prescription medicine to be ordered, or asking to speak to the pharmacist about symptoms.

**Example:**
A patient comes to collect a prescription their doctor sent ahead. The Counter Assistant enters their name, date of birth and postcode, and the system finds the prescription. The medicine is restricted, so it goes to the Lead Pharmacist's dashboard. Once the pharmacist approves it, the Counter Assistant can hand it over and print the label.

**Shared role – Testing Lead:**
Sets up automated testing (pytest) and collects everyone's test cases into one final test table.

---

## Member 4: [Name] – Payments and Reports

**What it does:**
Controls the money and the reports. Produces bills and receipts, checks whether a patient doesn't have to pay (under 16, over 60, certain medical conditions), and handles authorised returns and refunds. Payments are simulated, so there's no real payment system. Builds reports, such as sales, spending vs earnings, most-requested medicines and complaints, with filters, and exports them to PDF or CSV.

**Example:**
A 65-year-old patient buys a prescribed medicine. The system sees they're over 60, marks them as exempt, and generates a receipt showing £0.00. At the end of the month, the Finance Manager generates a report showing flu medicine was the most requested, and exports it as a PDF.

**Shared role – Documentation Lead:**
Writes the Agile methodology report and combines all the diagrams (use case, class, sequence) into one PDF for submission.

---

## Done together

- Agreeing the shared classes (e.g. User, Medicine, Patient) and the design pattern / SOLID approach
- Combining everyone's parts into one use case diagram and one class diagram
- Connecting all parts into the main role-based dashboards
- Preparing and rehearsing the demo
