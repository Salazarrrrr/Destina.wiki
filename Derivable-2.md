# Deliverable 2: Solution Design + Functionality Preview

## 1. Architecture & Data
---

### 1.1 Deployment Diagram
This diagram represents the system’s infrastructure, showing the **physical and logical nodes** (frontend, backend, database, and network).  
It specifies the **technologies used in each component**, such as programming languages, frameworks, or versions.

![Deployment Diagram](https://github.com/user-attachments/assets/89d21c68-3ca1-4e41-b3a1-4f0097c652f9)

The server environment runs on **Linux** and includes modules such as **User Management**, **Recommendations**, **Destinations**, and **Plans**, all built with **Django REST Framework**.  
Communication between components occurs through secure **HTTPS** connections between the client, server, and external APIs (AI, Maps, Booking).

---

### 1.2 Component Diagram
![Component Diagram](https://github.com/user-attachments/assets/40ffb839-9d73-4037-951e-b7f005ea8d82)

| Component | Description |
|------------|--------------|
| **Frontend (Next.js)** | Provides the user interface where travelers interact with the system and input their travel preferences. |
| **Backend API (Django REST Framework)** | Processes client requests, manages business logic, and communicates with the database. |
| **Database (PostgreSQL)** | Stores all user information, preferences, travel histories, and generated recommendations. |

---

### 1.3 Data Model
![Data Model](https://github.com/user-attachments/assets/a99af052-ac8b-425c-a1e5-0a253a316d9e)

**Main Entities**
- **User:** Stores user credentials and registration details.  
- **Destination:** Information about destinations recommended by the system.  
- **Recommendation:** Links users to AI-generated travel suggestions.  
- **Review:** Allows users to rate and comment on destinations.  
- **Favorite:** Stores user-marked favorite destinations.  
- **Utility:** Supports extra features (historical or analytical data).

---

## 2. Mockups & Views

The following mockups visually represent each screen of the **Destina** web application.  
Each view answers: **What?** (what is displayed), **Where?** (layout position), and **How?** (user interaction).

---

### 1. Login View
![Login View](https://github.com/user-attachments/assets/7f20ef8d-3824-43d9-b9bf-6924760c6fc8)

**What:** Email input, password input, login button, signup link.  
**Where:** Centered card; email field at top, password below, button below that, signup link at bottom.  
**How:** User enters credentials, clicks “Enter,” and is redirected to Home on success or shown an error toast on failure.

---

### 2. Signup View
![Signup View](https://github.com/user-attachments/assets/054093a2-2837-4a8e-affb-8021114ded40)

**What:** Full name, email, password fields, register button, login link.  
**Where:** Centered card; name → email → password → register button → login link.  
**How:** User fills form, clicks “Register,” creates a new profile in the database, redirects to Home, and auto-confirms email.

---

### 3. List Destinations View
![List Destinations View](https://github.com/user-attachments/assets/f995b56f-b20a-4e0b-bf61-f6822b1450ef)

**What:** Search bar, filter controls, grid of destination cards (image, title, location, price, rating).  
**Where:** Header with search bar and filters; grid layout (3–4 columns desktop, 1–2 mobile).  
**How:** User searches/filters destinations, clicks a card to view details → navigates to `/destinations/:id`.

---

### 4. Destination Details View
![Destination Details](https://github.com/user-attachments/assets/194c9609-49cc-46a1-a358-27b9fa1c2d58)

**What:** Large destination image, title, description, location, rating, and list of available properties.  
**Where:** Hero section at top (image + title + info), properties grid below.  
**How:** User views details, scrolls to see properties, clicks property card → navigates to `/properties/:id`.

---

### 5. List Properties View
![List Properties View](https://github.com/user-attachments/assets/c21e6dd7-48af-461e-a1cf-039ac8175fd6)

**What:** Filter bar (price range, amenities), grid of property cards.  
**Where:** Filters at top, property cards grid below.  
**How:** User applies filters, views matching results, clicks a property for details.

#5.1 . Property Details View

**What:** Image carousel, title, description, price/night, amenities, and “Book Now” button.  
**Where:** Carousel at top, info section left, booking card right.  
**How:** User clicks “Book Now” → navigates to `/reservations/create/:propertyId`.

---

### 6. Create Reservation View
![Create Reservation View](https://github.com/user-attachments/assets/810f721a-c6cc-4382-a820-87bde30aef31)

**What:**  
- **Left:** Property summary (title, description, price/night).  
- **Right:** Reservation form (check-in/out calendars, guests input, price summary, confirm button).  

**Where:** Two-column layout (desktop) / stacked (mobile).  
**How:**  
1. User selects dates and guest count.  
2. System auto-calculates total (nights × rate).  
3. User clicks “Confirm Reservation” → record inserted in database → redirects to profile.  
4. Shows loading state while submitting and error toast if validation fails.

---

### 7. User Profile View
![User Profile View](https://github.com/user-attachments/assets/a452fd96-22b8-4bd5-a335-bfc1a7bb3be0)

**What:** User info (name, email), “My Reservations” list.  
**Where:** Top section (user info), below that — list of reservations.  
**How:** User views their reservations, edits profile, or clicks a booking to see more details.

---

### 8. Chat View
![Chat View](https://github.com/user-attachments/assets/8dc1a9e0-80bd-466f-bfea-97949cfad1cf)

**What:**  
Header with “Messages” title, message thread (sender/receiver), timestamps, input field, send button.  
**Where:** Full-height layout: header → messages area → fixed input bar at bottom.  
**How:**  
- User scrolls through chat history (auto-scrolls to newest).  
- Types message, presses Enter or clicks send.  
- Message saves to database and appears in real time.  
- Messages align left/right by sender.  
- Timestamps display in local time (HH:mm).

---

### 9. Search/Filters Component
![Filters Component](https://github.com/user-attachments/assets/bc9e2e50-3b96-4e72-96ae-862870b23e33)

**What:** Search input, price range slider, category checkboxes, location filter, and “Apply Filters” button.  
**Where:** Sidebar (desktop) or collapsible sheet (mobile), stacked vertically.  
**How:** User adjusts filters and clicks “Apply” → results update dynamically.

---

### 🔗 Functional Requirements Association (What / Where / How)

Below is how each designed view connects to the **functional (FR)** and **non-functional (UR)** requirements.

---

#### **Login View**
🟢 **Related to:** UR01 – Carga rápida del contenido  

**What:** Login fields to access the system.  
**Where:** Centered card optimized for fast loading.  
**How:** Validates credentials via API and redirects to Home; uses optimized rendering per UR01.

---

#### **Signup View**
🟢 **Related to:** FR07 – Sugerencia de destinos según presupuesto  

**What:** Registration form for new users.  
**Where:** Center card for user onboarding.  
**How:** Creates user record and initializes profile preferences used later for destination suggestions (FR07).

---

#### **List Destinations View**
🟢 **Related to:** FR03 – Recomendaciones rápidas y confiables, FR07 – Búsqueda básica por destino y presupuesto  

**What:** Destination grid with filters and search.  
**Where:** Search bar at top, responsive grid below.  
**How:** Dynamically filters results and fetches recommendations based on user input.

---

#### **Destination Details View**
🟢 **Related to:** FR07 – Sugerencia de destinos según presupuesto, FR11 – Historial de búsquedas anteriores  

**What:** Destination details and properties.  
**Where:** Hero image top, details and properties below.  
**How:** Saves viewed destinations in user history (FR11) and suggests related ones (FR07).

---

#### **List Properties View**
🟢 **Related to:** FR08 – Filtrado por intereses personales, FR07 – Búsqueda básica por destino y presupuesto  

**What:** Property cards and filters.  
**Where:** Filters bar on top, grid layout below.  
**How:** Displays filtered results by interests (FR08) and price range (FR07).

---

#### **Property Details View**
🟢 **Related to:** FR06 – Guardar lugares favoritos, FR07 – Sugerencia de destinos según presupuesto  

**What:** Property info and booking button.  
**Where:** Carousel at top, info and booking on sides.  
**How:** Allows favoriting a property (FR06) and shows similar suggestions (FR07).

---

#### **Create Reservation View**
🟢 **Related to:** FR07 – Detailed Expense Breakdown, FR15 – Share Travel Plans  

**What:** Reservation form and price summary.  
**Where:** Two-column layout (desktop) or stacked (mobile).  
**How:** Calculates total price automatically and lets users share plans after confirming.

---

#### **User Profile View**
🟢 **Related to:** FR11 – Historial de búsquedas anteriores, FR15 – Planificación para viajes en grupo  

**What:** User info and reservation list.  
**Where:** Profile info top, reservations below.  
**How:** Displays previous searches and allows accessing shared/group plans.

---

#### **Chat View**
🟢 **Related to:** FR15 – Share Travel Plans, FR13 – Lead Capture Form  

**What:** Messaging interface with input and send options.  
**Where:** Full-page layout with header, chat area, and bottom input.  
**How:** Enables travel coordination between users and message persistence per FR15.

---

#### **Search/Filters Component**
🟢 **Related to:** FR07 – Búsqueda básica por destino y presupuesto, FR08 – Filtrado por intereses personales  

**What:** Search controls and filters.  
**Where:** Sidebar or mobile modal.  
**How:** Filters results live according to selected options.

---

#### **Performance & Responsiveness**
🟢 **Related to:** UR01 – Carga rápida del contenido, FR10 – Diseño responsive  

**What:** Optimized app performance and adaptability.  
**Where

———

### **Video reporte**

**Video reuniones semanales**
https://youtu.be/upmZsSDPZks

**Video retrospectiva**
https://youtu.be/da_UIfi3-eU

**Video pitch**
https://www.youtube.com/watch?v=2TWzdN4WVNw

