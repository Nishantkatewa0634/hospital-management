# hospital-management
# 🏥 Hospital Management System (HMS)

A sleek, lightweight, and responsive web-based **Hospital Management System** designed with a modern **Glassmorphism** UI. The system provides a centralized platform for managing patient entries, checking specialty doctor availabilities, real-time smart appointment scheduling with multi-layer conflict checks, and today's dynamic revenue monitoring.

---

## ✨ Features

### 📊 1. Comprehensive Dashboard
* **Real-time Metrics:** Displays instantaneous counters for Total Patients, Total Doctors, Upcoming Appointments for Today, and Today’s Revenue.
* **Interactive Navigation:** Jump directly to specific administrative pages by clicking on the quick-access overview cards.

### ➕ 2. Patient Registration
* **Dynamic Form Input:** Easily add patient names and age parameters.
* **Smart Disease Dropdown:** Includes presets for specific medical fields (Heart Disease, Skin Allergy, Bone Fracture, Migraine, Fever) along with a dynamic "Other" toggle field to manually define a custom illness.
* **Data Validation:** Implements strict data validation mechanisms to block empty submissions and reject duplicate patient profiles.

### 📅 3. Smart Appointment Booking
* **Automated Doctor Assignment:** Magically pairs the patient with a specialized doctor based on their recorded illness.
* **Advanced Availability Engine:** Past dates are completely restricted. Time slots adapt automatically to filter out historical times for the current day.
* **Double-Booking Protection:** 
  * Prevents a patient from securing multiple appointments on the same date.
  * Restricts a single doctor from handling overlapping 30-minute block assignments.

### 👨‍⚕️ 4. Doctor Directories
* Includes pre-configured specialist records (Cardiology, Dermatology, Orthopedics, Neurology, and General Medicine).
* Features interactive dynamic slide-down animations providing comprehensive access to email address info, telephone extensions, education status, and short career bios on hover.

### 💳 5. Dynamic Billing Tracking
* Keeps visual track of scheduled clinical tasks for the active calendar date.
* Dynamically evaluates financial intake margins utilizing a standard consult flat rate of **₹500 per appointment**.

---

## 🎨 Design & UI Architecture

* **Glassmorphic Styling:** High-quality background layouts incorporating transparent blurred backdrops (`backdrop-filter: blur()`), distinct box shadows, and thin borders.
* **Elegant Animations:** Smooth linear transitions on functional tracking cards, sidebars, interactive text-forms, and action buttons.
* **Responsive Framework:** Rendered with CSS Flexbox, Grid-mapping configurations, and custom webkit scrollbar overrides to ensure consistent cross-platform presentation.

---

## 🛠️ Built With

* **Frontend:** HTML5, CSS3 (Modern Poppins Typography integration), JavaScript (ES6+ Layout processing Engine)
* **Storage Engine:** Standard Web Browser `localStorage` API (allows full data persistence between page reloads without a server backend)

---

## 📂 File Architecture

```text
├── dashboard.html      # Central administration center with metrics
├── add.html            # Patient creation form & database records view
├── doctor.html         # Specialized medical team directory list
├── appointment.html    # Context-aware scheduling engine
├── billing.html        # Daily balance sheets and revenue tracker
└── style.css           # Global custom UI glassmorphic styles
