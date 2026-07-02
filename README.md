# Aether ERP | Enterprise SME Suite

Aether ERP is a modern, responsive, enterprise-grade Enterprise Resource Planning (ERP) web application built for SMEs and growing businesses. Designed with a custom Vanilla CSS design system, it delivers high-performance transactional management across all business operations.

---

## 🚀 Quick Start & Installation

To run the application locally on macOS:

### 1. Clone & Install Dependencies
```bash
npm install
```

### 2. Configure Database & Seed
We use **Prisma 7** and **SQLite** for development out-of-the-box (zero background database services needed!).
1. Initialize the SQLite database and sync schema:
   ```bash
   npx prisma db push
   ```
2. Generate Prisma Client:
   ```bash
   npx prisma generate
   ```
3. Populate database with role-specific users, default company configurations, chart of accounts, and inventory stock:
   ```bash
   npx ts-node --compiler-options '{"module":"CommonJS"}' prisma/seed.ts
   ```

### 3. Run Development Server
```bash
npm run dev
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## 🔑 Demo Credentials (Password: `password123`)

For testing different Role-Based Access Control (RBAC) rules, use the following seeded accounts:

| Role | Username (Email) | Purpose |
| :--- | :--- | :--- |
| **Super Admin** | `admin@erp.com` | Full administrative bypass |
| **Company Admin** | `company@erp.com` | Modify company details, CIN, legal parameters |
| **HR Manager** | `hr@erp.com` | Onboard staff, approve leaves, run payroll salary slips |
| **Senior Accountant** | `accountant@erp.com` | Record journal entries, run balance sheets, capitalize assets |
| **Regular Employee** | `employee@erp.com` | Employee portal to submit leaves, view salary slips |

### 🛠️ Interactive Role Switcher
For ease of review, once you log in, you can use the **Role Simulator** dropdown in the top header menu to instantly hot-swap roles and observe permission changes across all sidebar modules and forms in real-time.

---

## 💎 Premium Design & Architecture Features

1. **Custom Vanilla CSS Design System**: Features a high-fidelity glassmorphism dashboard layout, dark/light theme switching variables, custom rounded scrollbars, and dynamic transitions.
2. **Indian GST Rules Processing**: Automatically checks customer billing addresses to identify intra-state vs inter-state sales. Splits tax into **CGST/SGST** (Maharashtra customer) or **IGST** (out-of-state customer) dynamically on sales invoice forms.
3. **Transaction-Level Integrations**:
   - Marking a **Purchase Order as RECEIVED** automatically increments product warehouse stocks and increases vendor payables ledger.
   - Marking a **Sales Invoice as PAID** automatically decrements product warehouse stocks, logs inventory movement logs, and clears customer receivables ledger.
   - Running a **Salary Slip as PAID** automatically records a general ledger 'Salary Expense' transaction and updates the cash account.
   - Capitalizing and **depreciating assets** automatically logs straight-line write-offs in the operating expense general ledger.
4. **Clean Vector Graphics**: Employs responsive, light SVG charting components (Line, Donut, Bar charts) rendering directly in React, preventing charting npm version errors.
5. **Print-to-PDF Templates**: Uses `@media print` CSS configurations to transform Invoices, Purchase Orders, and Salary Slips into print-ready PDF formats via the browser's native `Print` dialog.
