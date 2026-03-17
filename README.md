# EduCoin CRM — Frontend

React + Tailwind CSS frontend for the EduCoin CRM system.

---

## 📁 Project Structure

```
src/
├── services/
│   └── api.js              ← All API calls (change BASE_URL here!)
├── context/
│   └── AuthContext.js      ← JWT login/logout state
├── components/
│   ├── Layout.jsx          ← Sidebar + topbar
│   ├── Drawer.jsx          ← Slide-in right panel (for forms)
│   ├── Toggle.jsx          ← On/off switch
│   └── ConfirmModal.jsx    ← Delete confirmation popup
├── pages/
│   ├── LoginPage.jsx       ← /login
│   ├── Dashboard.jsx       ← / (Kurslar + Xonalar tabs)
│   ├── GroupsPage.jsx      ← /groups
│   ├── GroupDetail.jsx     ← /groups/:id
│   ├── TeachersPage.jsx    ← /teachers
│   ├── StudentsPage.jsx    ← /students
│   └── StaffPage.jsx       ← /staff
├── App.js                  ← Routes
└── index.css               ← Tailwind + custom classes
```

---

## 🚀 Setup

### 1. Install dependencies
```bash
npm install
```

### 2. Set your backend URL
Open `src/services/api.js` and change line 10:
```js
const BASE_URL = 'http://localhost:3000'; // ← change this
```

### 3. Start the app
```bash
npm start
```

App opens at http://localhost:3001 (or 3000 if backend is on different port)

---

## 🔐 Auth (JWT)

- Login sends `POST /auth/login` with `{ username, password }`
- Backend must return `{ token, user }`
- Token is saved to `localStorage` and sent as `Authorization: Bearer <token>` on every request
- If backend returns `401`, user is automatically redirected to `/login`

---

## 🌐 API Endpoints Expected

| Method | URL | Description |
|--------|-----|-------------|
| POST | /auth/login | Login |
| GET | /groups | All groups |
| POST | /groups | Create group |
| PUT | /groups/:id | Update group |
| DELETE | /groups/:id | Delete group |
| PATCH | /groups/:id/toggle | Toggle active |
| GET | /groups/:id | Group detail |
| GET | /groups/:id/homeworks | Homeworks in group |
| POST | /groups/:id/homeworks | Add homework |
| GET | /groups/:id/videos | Videos in group |
| POST | /groups/:id/videos | Upload video |
| GET | /groups/:id/lessons | Lessons in group |
| POST | /groups/:id/lessons | Add lesson |
| GET | /teachers | All teachers |
| POST | /teachers | Create teacher |
| PUT | /teachers/:id | Update teacher |
| DELETE | /teachers/:id | Delete teacher |
| GET | /students | All students |
| POST | /students | Create student |
| PUT | /students/:id | Update student |
| DELETE | /students/:id | Delete student |
| GET | /staff | All staff |
| POST | /staff | Create staff |
| PUT | /staff/:id | Update staff |
| DELETE | /staff/:id | Delete staff |
| GET | /courses | All courses |
| POST | /courses | Create course |
| GET | /rooms | All rooms |
| POST | /rooms | Create room |

> If your backend uses `/api/` prefix, change `BASE_URL` to `http://localhost:3000/api`

---

## 🎨 Key Design Patterns

- **Purple** (#7C3AED) is the primary color — active sidebar items, buttons, badges
- All forms open in a **right-side Drawer** component
- **Tables** use the `.crm-table` CSS class
- **Active/Inactive** badges: green = active, red = inactive
- All input fields use `.crm-input` class
- Delete always shows a **ConfirmModal** first

---

## 💡 Tips for Beginners

1. **To change the backend URL**: edit only `src/services/api.js` line 10
2. **To add a new page**: create in `src/pages/`, add a `<Route>` in `App.js`, add a nav item in `Layout.jsx`
3. **All API functions** are in `src/services/api.js` — each section is clearly labeled
4. **Auth is automatic** — just call `login()` from `useAuth()` hook
