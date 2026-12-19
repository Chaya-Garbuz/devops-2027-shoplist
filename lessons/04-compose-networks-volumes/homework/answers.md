# תשובות שיעור 4

### שאלה 1
כל הסרוויסים באותה רשת של Compose, אז stats מגיע ל-backend לפי השם: http://backend:5000.
הדפדפן לא מגיע ל-backend ישירות. הוא פונה ל-frontend בפורט 8080, ו-Nginx מעביר את הבקשות של /api/ ל-backend.

### שאלה 2
אחרי down ו-up המוצרים נשארים, כי הם שמורים ב-named volume (postgres-data), ו-down לא מוחק אותו.
אחרי down -v ה-volume נמחק, והמוצרים נמחקים איתו.

### שאלה 3
זה bind mount, כי הצד השמאלי הוא נתיב לקובץ במחשב (מתחיל ב-../) ולא שם של volume.
אם משנים את init.sql אחרי שהמסד כבר נוצר, לא קורה כלום. postgres מריץ את הקובץ רק כשתיקיית הנתונים ריקה, בפעם הראשונה.

### שאלה 4
הרשת: docker_default. ה-volume: docker_postgres-data.
השמות מתחילים ב-docker כי זה שם התיקייה של קובץ ה-Compose. לרשת נוסף default, ול-volume השם שכתבנו בקובץ.

### שאלה 5
ב-image הסופי יש רק Nginx, הקבצים מתיקיית dist ו-nginx.conf. אין בו Node ואין בו את build.js.
אין CMD כי ה-image של nginx כבר מגיע עם CMD שמריץ את Nginx.
ל-stats לא צריך multi-stage כי אין לו שלב בנייה. Node מריץ את הקוד כמו שהוא, אז צריך את Node גם בזמן ריצה.

### שאלה 6
single: ____   multi: ____   kitchen: ____
multi כמעט בגודל של single כי שניהם מבוססים על אותו nginx. המטבח עם Node לא נכנס ל-image הסופי, רק כמה קבצים קטנים.

### שאלה 7
Nginx בוחר את ה-location עם התחילה הארוכה ביותר. /api/stats ארוך יותר מ-/api/, אז הבקשה הולכת ל-stats.
בגלל הלוכסן בסוף, Nginx מוריד את החלק /api/, והבקשה /api/products מגיעה ל-backend כ-/products.
