# תשובות שיעור 6

### שאלה 1
השמות של Compose תלויים בשם התיקייה והם לא ברורים. עם shoplist-backend:local בחרנו שם קבוע ותגית שכתובים בדיוק ככה בקבצי ה-YAML.
בלי imagePullPolicy: Never, Kubernetes היה מנסה להוריד את ה-image מ-Docker Hub, לא היה מוצא אותו, וה-pod היה נתקע ב-ErrImagePull.

### שאלה 2
הרצתי: kubectl get secret postgres-secret -n shoplist -o jsonpath="{.data.POSTGRES_PASSWORD}" ופענחתי מ-base64, ויצא shoppass.
זה אומר ש-base64 הוא רק קידוד ולא הצפנה. מי שיש לו גישה ל-cluster יכול לקרוא את הסיסמה.

### שאלה 3
הקובץ postgres-pvc.yml. ה-PVC שומר את הנתונים מחוץ ל-pod, אז pod חדש מקבל את אותם נתונים.
מה שכן היה מוחק אותם: kubectl delete pvc postgres-pvc -n shoplist, או מחיקת כל ה-namespace.

### שאלה 4
אם ה-backend עולה לפני postgres, הוא לא מצליח להתחבר למסד, ו-Kubernetes מפעיל אותו מחדש עד שזה עובד.
ה-readinessProbe דואג שהוא לא יקבל בקשות לפני ש-/health מחזיר תשובה תקינה.

### שאלה 5
בדפדפן המוצרים לא נטענו והנורית של backend הייתה אדומה. ה-pods של backend לא נפלו, הם נשארו Running.
get endpoints הראה שאין כתובות (none), כי ה-selector חיפש את המדבקה backnd, ואין אף pod עם מדבקה כזאת.

### שאלה 6
משתני הסביבה מה-ConfigMap נקראים רק כשה-pod עולה, וה-pod הקיים לא מרגיש בשינוי.
הפתרון: kubectl rollout restart deployment backend -n shoplist

### שאלה 7
כתבנו shoplist בערך 19 פעמים. כדי להריץ עותק ב-shoplist-test צריך לשנות את כל הקבצים, כי בכל אחד כתוב namespace: shoplist.
