# ⚽ PitchMatch — Sports Venue Marketplace & Matchmaking

פלטפורמת **Full-Stack Marketplace** דו-צדדית המחברת בין **בעלי מגרשי ספורט** (הרוצים למלא שעות פנויות) לבין **שחקנים** (הרוצים להצטרף למשחקים פתוחים בקרבתם), עם מערכת ארנקים פנימית, חישוב עמלות אוטומטי וחלוקת כוחות חכמה.

## 🚀 תכונות עיקריות (Core Features)
* **מערכת הרשאות רב-תפקידית (RBAC):**
  * **שחקן (`player`):** חיפוש משחקים לפי עיר/רמה/שעה, הצטרפות ותשלום מארנק אישי, רשימת המתנה אוטומטית ודירוג ELO אישי.
  * **בעל מגרש (`venue_owner`):** ניהול מגרשים, פתיחת סלוטים למשחקים, מעקב נרשמים ודשבורד הכנסות נטו (לאחר עמלה).
  * **מנהל פלטפורמה (`admin`):** אישור מגרשים, הגדרת אחוז עמלה דינמי, ודשבורד אנליטיקה ורווחים (`Recharts`).
* **לוגיקה פיננסית ואבטחה (Atomic Transactions):**
  * תשלום מפוצל אוטומטי (סכום נטו לבעל המגרש + עמלה לפלטפורמה).
  * מניעת התנגשויות (Race Conditions) ומינוס ביתרה באמצעות עדכונים אטומיים ב-MongoDB (`$inc`).
  * מנגנון סף מינימום שחקנים (`minPlayers`) והחזר כספי אוטומטי במקרה של ביטול משחק.
* **אבטחה ואימות:**
  * אימות מבוסס **JWT (Stateless Auth)** והצפנת סיסמאות חד-כיוונית עם **Bcrypt**.

## 🛠 טכנולוגיות (Tech Stack)
* **Frontend:** React, Vite, CSS3, Recharts, SweetAlert2
* **Backend:** Node.js, Express.js
* **Database:** MongoDB Atlas (Mongoose)
* **Auth & Security:** JSON Web Tokens (JWT), Bcryptjs, Dotenv

## ⚙️ הרצה מקומית (Local Setup)

1. שכפול הפרויקט:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
   cd YOUR_REPO_NAME
