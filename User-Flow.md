# 📱 Financial Tracker App Documentation

---

## 🧭 USER FLOW

### 1. Authentication (Entry Point)
**Purpose:** Enable secure access to the app.

- **Start App**
  - Welcome Screen
  - [Sign Up] or [Log In]

**Sign Up Flow:**
- Enter email, password, name → Submit  
- Email verification (optional)  
- Redirect to Dashboard  

**Log In Flow:**
- Enter email & password → Submit  
- Successful login → Redirect to Dashboard  

---

### 2. Dashboard Overview
**Purpose:** Central hub to access all financial tools.

- **View:**
  - Total net worth (multi-currency)
  - Quick asset summary (stocks, loans, etc.)
  - Navigation to:
    - Stock Tracking  
    - Loan Management  
    - Asset Input  
    - Graphs  

---

### 3. Stock Tracking (Real-Time via API)
**Purpose:** Track real-time stock values.

- **[Add Stock]**
  - Enter stock ticker, quantity  
  - Choose data source (API pulls current value)  
  - Save  

- **View Stock List**
  - See current value, gain/loss  
  - [Edit] or [Remove]  

---

### 4. Loan Management
**Purpose:** Track loan balance and monthly progress.

- **[Add Loan]**
  - Enter: Loan Amount, Interest Rate, Term, Monthly Payment  
  - Save  

- **View Loan Overview**
  - See remaining balance  
  - Interest paid  
  - Payoff progress bar  
  - [Edit] or [Remove]  

---

### 5. Multi-Currency Asset Input
**Purpose:** Allow users to enter assets in various currencies.

- **[Add Asset]**
  - Enter: Asset Type, Value, Currency  
  - Save  

- Convert to default currency using real-time FX API  
- View all assets converted to user's selected primary currency  

---

### 6. Multi-Currency Total Value Display
**Purpose:** Show total net worth in different currencies.

- From Dashboard  
  - Select dropdown (e.g., USD, EUR, CAD)  
  - Display total converted using FX API  

---

### 7. Asset Fluctuation Graphs
**Purpose:** Visualize changes in asset values.

- Navigate to [Graphs]  
  - Select asset type (Stocks, Real Estate, etc.)  
  - View line/bar graph (by week/month/year)  
  - Filter by currency, category, or value trend  

---

### 8. Personal Details Management
- From [Dashboard] or [Profile Icon]  
  - Navigate to [Account / Profile Settings]  

**On the Profile Settings Page:**

- **View Personal Info:**
  - Name  
  - Email  
  - Phone Number (optional)  
  - Preferred Currency  
  - Time Zone  

- **Edit Info:**
  - Click [Edit]  
  - Update fields  
  - [Save Changes]  
  - Confirmation message: “Your profile has been updated.”  

- **Security Settings (Optional for future):**
  - Change Password  
  - Enable 2FA (Two-Factor Authentication)  
  - Delete Account  

---

## 🛠️ TECH STACK OVERVIEW

### 💻 Frontend

| Feature               | Technology                         |
|----------------------|-------------------------------------|
| Framework            | **Next.js 15** (App Router)         |
| Language             | **TypeScript**                      |
| Styling              | **Tailwind CSS**                    |
| UI Components        | **Tailwind UI** (Free version)      |
| Design Tool          | **Figma**                           |
| Authentication (UI)  | **Google Sign-In** via `next-auth` |

---

### 🧠 Backend

| Feature               | Technology                              |
|----------------------|------------------------------------------|
| Runtime              | **Node.js**                              |
| Authentication       | **NextAuth.js** (Google Provider)        |
| ORM                  | **Prisma**                               |
| Database             | **PostgreSQL** (local or hosted)         |

---

## 🔒 Security & Account Management

- **Authentication:** Google Sign-In via `next-auth`
- **Password-less Login:** Optional via OAuth
- **2FA (Planned Feature):** To be integrated using `next-auth` or external providers
- **Data Privacy:** Enforced through secure API access and role-based permissions (future scope)

---

## 🧪 Development Notes

- Use `.env.local` for environment variables like DB connection strings, Google OAuth credentials, etc.
- Development mode can use SQLite for local testing if PostgreSQL is unavailable.
- For production, PostgreSQL should be hosted on a secure cloud provider like Supabase, Railway, or Neon.

---

## 🗂️ Repository Structure (Recommended)

