## Project Brief Summary

### What we're building

A **Pharmacy Management System (PMS)** for a fictional pharmacy, Crossroads Community Pharmacy. Two problems drive it: the pharmacy loses money because stock expires, and staff work from handwritten prescriptions that are hard to read.

- It must be a **desktop application** written in an object-oriented language (Python). **Websites are not allowed.**
- It needs a real database filled with mock data, and a GUI we design ourselves.
- We can add our own components if they add value.

### System components

**User management and role-based access.** There are five roles, and each sees and does different things:

| Role | What it does |
|---|---|
| Counter Assistant | Sells medicines, checks prescriptions, sends patients to a pharmacist |
| Stock Manager / Pharmacist's Assistant | Manages medicine records and orders new stock |
| Finance Manager | Handles payments for supplier orders and patient purchases |
| Lead Pharmacist | Sees patients, signs off restricted medicines, handles complaints |
| System Manager | Has full access to everything |

**Patient request handling.** A patient can collect a prescription in two ways: by showing it, or by giving their name, date of birth and postcode when a doctor has sent it ahead. Patients can also ask the pharmacy to order a medicine that doesn't need a prescription, or ask to see the Lead Pharmacist about symptoms.

**Stock and order management.** Add, update and remove medicines (name, dosage, purpose, expiry date). The system flags low stock and medicines close to expiry, records orders to suppliers, and tracks each order through *placed → processing → dispatched*.

**Prescription and patient verification.** Counter staff enter prescriptions digitally. Restricted medicines go to the Lead Pharmacist's dashboard and can't be handed over until the pharmacist signs them off. This part also covers identity checks, controlled substances, label printing, and automatic logging of every change.

**Payment and billing.** Creates invoices and receipts. Payments are simulated, so no real payment provider is needed. The system checks exemptions (under 16, over 60, certain conditions such as diabetes), handles authorised returns and exchanges, and logs every sale, payment and refund.

**Reports.** Required reports:
- by medicine and by request
- money spent vs money earned
- most-requested medicines each month, as a way to spot outbreaks
- complaints, as a way to spot side effects

Reports have filters you can change and export to **PDF or CSV**.

**Complaint management.** Tracks each complaint from intake to resolution, with a category, a severity level, an assigned staff member and a status. Complaints cover allergies, side effects and wrong prescriptions.

**Non-functional requirements.** Security, efficiency and scalability. Every critical action is recorded in an **audit log** showing who did it and when.

### Deliverables and marking

| Part | Marks | What's needed |
|---|---|---|
| Use case diagram | 10 | Must explain itself; no written use case descriptions needed |
| Class diagram | 10 | Must cover every use case. Must apply a design pattern and the SOLID principles, show them in the diagram, and include a short explanation of which pattern was used, why, and how SOLID shaped the design |
| Sequence diagrams | 15 | At least 3, each showing exactly one use case |
| Implementation + methodology | 30 | Working app, database with mock data, GUI, security. Plus a joint Agile report with evidence of who did what |
| Testing | 10 | Manual and automated tests, set out as a table (case #, description, input, expected, actual) with screenshots. Includes deliberately bad or out-of-range input |
| Demo | 15 | The whole group presents |
| Individual Q&A | 10 | Each member is questioned on their own |

- **Portfolio: 75%. Viva/demo: 25%.** Both must be passed, at 40% each.
- **Deadline:** 22 April 2027, 14:00. There is no 48-hour late window.
- **Submission:** each member uploads the full package themselves, as one zip named `GroupNo_StudentID.zip`. All diagrams go in **one PDF**.
