# 📋 TODO List - Full Stack Application

## 🎯 תיאור הפרויקט
אפליקציית ניהול משימות (TODO List) שמורכבת מ-3 חלקים: **Backend (ASP.NET Core)**, **Frontend (React)**, ו-**Database (MySQL)**.

---

## 🏗️ ארכיטקטורה

### Backend - ASP.NET Core API
**קובץ:** Program.cs

- **שרת:** localhost:5280
- **Database:** MySQL (TodoListDB)
- **Endpoints:**
  - `GET /items` - שליפת כל המשימות
  - `POST /items` - הוספת משימה חדשה
  - `PUT /items/{id}` - עדכון משימה
  - `DELETE /items/{id}` - מחיקת משימה

**Models:**
- `Item.cs` - מבנה המשימה (Id, Name, IsComplete)
- `ToDoDbContext.cs` - Entity Framework context

### Frontend - React App
**קובץ:** App.js

- **פורט:** localhost:3000
- **תקשורת API:** service.js עם axios
- **פיצ'רים:**
  - הצגת משימות
  - הוספת משימה חדשה
  - סימון משימה כמושלמת
  - מחיקת משימה

---

## 🚀 התחלת עבודה

### 1️⃣ Backend
```sh
cd TodoApi
dotnet run
# Server יאזין ב-http://localhost:5280
```

### 2️⃣ Frontend
```sh
cd ToDoListReact-master
npm install
npm start
# React יפתח ב-http://localhost:3000
```

---

## ⚙️ הגדרות חשובות

- **Connection String:** `appsettings.json`
- **API URL:** `.env` - `REACT_APP_API_URL=http://localhost:5280`
- **CORS:** מאופשר לכל מקור (AllowAll policy)

---

## 📦 Dependencies

**Backend:**
- Entity Framework Core 9.0
- Pomelo.EntityFrameworkCore.MySql
- Swashbuckle (Swagger/OpenAPI)

**Frontend:**
- React 18.2
- Axios (HTTP client)

---

## 🐳 Docker
```sh
docker build -t practikod3:latest -f TodoApi/Dockerfile .
docker run -p 80:80 practikod3:latest
```

---

## 📂 מבנה הקבצים
```
practikod3/
├── TodoApi/              (Backend - ASP.NET Core)
│   ├── Program.cs        (main entry point)
│   ├── Item.cs           (model)
│   ├── ToDoDbContext.cs  (database context)
│   ├── appsettings.json  (configuration)
│   └── Dockerfile        (docker config)
│
├── ToDoListReact-master/ (Frontend - React)
│   ├── src/
│   │   ├── App.js        (main component)
│   │   └── service.js    (API calls)
│   └── package.json      (npm dependencies)
│
└── render-api-reader/    (Node.js service)
```

---

## 🔗 זרימת העבודה
1. **React Frontend** שולח בקשות HTTP לـ **ASP.NET Backend**
2. **Backend** מטפל בבסיס הנתונים (MySQL)
3. המשימות מוצגות בממשק האתר

---

## 👨‍💻 Developer
**Miri Cohen** - miri74804
