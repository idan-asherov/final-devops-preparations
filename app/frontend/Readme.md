# פרונט (frontend)

## מה נכנס כאן
דף האינטרנט (`index.html`) ושרת nginx שמגיש אותו.

## איך זה עובד
nginx מגיש את הדף. בקשות ל־`/health` ול־`/items` הוא מעביר לשרת, שנמצא ברשת בשם `app`. ההגדרה בקובץ `nginx.conf`.

## בנייה לבדיקה
    docker build -t final-frontend:test app/frontend

## למה
הפרדה בין התצוגה לבין השרת: כל חלק נבנה, נבדק ונפרס בנפרד.
