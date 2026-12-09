# 👥 Team Contributions

The development of **HydraBuddy** was divided into four core functional modules. Each team member took end-to-end ownership of their assigned module—implementing both the backend logic/SQLite DAO integration and the corresponding Java Swing GUI panels.

---

## 📋 Overview

| Team Member | Assigned Module | Backend & Model Classes | GUI Components |
| :--- | :--- | :--- | :--- |
| **Nehir Hamaz** | Authentication & Onboarding Test | `UserDAO`, `EmailService`, `Test` | `LoginPanel`, `CreateAccountPanel`, `TestPanel` |
| **Pelin Çınar** | Home Dashboard & Hydration Tracking | `DatabaseManagerHome`, `Beverage`, `DrinkRecord`, `DrinkGoal` | `HomePanel` & Tracking Dialogs |
| **Aslı Budak** | Shop & Character Customization | `ShopDAO`, `Item`, `Avatar`, `Accessory`, `Coin` | `ShopPanel` |
| **Elif Kavgacı** | Profile, Social & Navigation | `SocialDAO`, `Profile`, `Friend`, `Comment`, `Badge` | `ProfilePanel`, `MainFrame` (Sidebar) & Social Dialogs |

---

## 🛠️ Detailed Module Breakdown

### 1. Nehir Hamaz — Authentication & Onboarding Assessment
* **Backend & Logic:** Implemented user registration, login authentication, and the personalized daily water recommendation test logic, along with 6-digit Gmail SMTP email verification.
* **User Interface:** Built the **Welcome / Sign In**, **Create Account**, and multi-step **Hydration Test** GUI screens.

### 2. Pelin Çınar — Home Dashboard & Daily Tracking
* **Backend & Logic:** Implemented daily beverage logging (`Water`, `Coffee`, `Tea`, `Other`), monthly goal completion tracking for the calendar, and custom beverage goal/limit persistence.
* **User Interface:** Designed and built the main **Home Dashboard** GUI along with the intake entry, calendar, and drink limit dialogs.

### 3. Aslı Budak — Character Customization & Gamification
* **Backend & Logic:** Modeled and implemented gamification entities including virtual companions (`Avatar`), wearable items (`Accessory`), coin balances (`Coin`), and transactional item purchases/equipping.
* **User Interface:** Built the **Shop & Customization** GUI screen allowing users to browse, unlock, and equip items on their buddy.

### 4. Elif Kavgacı — Profile, Social Features & Navigation
* **Backend & Logic:** Implemented the user profile system including friend search and management, profile comments, badge unlocking, and the streak-based leaderboard.
* **User Interface:** Built the **Profile** GUI screen, friend-finding and commenting dialogs, and the persistent **Navigation Sidebar** (`MainFrame`) connecting all views.

---

## 🤝 Shared Responsibilities
Alongside individual module ownership, all four team members collaborated on `DatabaseManager` integration, cross-panel UI consistency, end-to-end testing, and project documentation.