# verify.r.is-cool.dev

שירות אימות "אני לא רובוט" קליל וחינמי לכל אתר סטטי — בלי שרת, בלי מסד נתונים, בלי הרשמה. הרישום עצמו מתבצע דרך **Issues** במאגר הזה, וכל בקשה מזוהה לפי מספר ה-issue שלה.

## איך זה עובד

1. מבקר נכנס לאתר שלכם ולא אומת עדיין (או שהאימות הקודם שלו פג תוקף).
2. קטע קוד קטן ב-`<head>` של האתר שולח אותו ל-`verify.r.is-cool.dev`, יחד עם **מזהה הלקוח** שלכם (ראו הרשמה למטה).
3. verify.r.is-cool.dev בודק מול ה-issue שלכם במאגר הזה מהי כתובת האתר הרשומה, ומציג טופס "אני לא רובוט" מבוסס [FormSubmit](https://formsubmit.co).
4. אחרי שהמבקר עובר את הבדיקה, הוא מוחזר אוטומטית לאתר שלכם עם `?verified=1`.
5. הקטע באתר שלכם שומר את האישור ב-`localStorage` לשעה אחת. אחרי שהוא פג, המבקר יעבור את התהליך שוב.

הכתובת שאליה מוחזרת התעבורה המאומתת היא **תמיד** הכתובת הרשומה ב-issue שלכם — לא כתובת שמגיעה מבחוץ. זה מונע מהשירות להפוך ל"מפנה פתוח" לכל כתובת שמישהו יבקש.

## הרשמה (אוטומטית לגמרי)

1. פתחו **issue חדש** במאגר הזה.
2. **כותרת ה-issue** — כתובת ה-URL המלאה של האתר שלכם, עם `https://` (חובה), לדוגמה:
   ```
   https://example.com
   ```
3. **תוכן ה-issue** — כתובת אימייל ליצירת קשר (לצורך תמיכה בלבד; שימו לב שזהו מאגר ציבורי, כך שהתוכן גלוי לכולם).
4. שמרו את **מספר ה-issue** שנפתח (למשל `#7`) — זה **מזהה הלקוח** שלכם.

זהו — אין אישור ידני, אין המתנה. ה-issue פתוח = הרישום פעיל.

**לביטול הגישה:** סגרו את ה-issue שלכם. verify.r.is-cool.dev בודק את הסטטוס בכל בקשה, ו-issue סגור נחשב לא פעיל.

## הוספה לאתר שלכם

הדביקו את הקטע הבא בתוך `<head>` של האתר, והחליפו את `YOUR_ISSUE_NUMBER` במספר ה-issue שלכם:

```html
<script>
(function () {
    const CLIENT_ID = "YOUR_ISSUE_NUMBER";
    const TTL_MS = 60 * 60 * 1000; // האימות פג תוקף אחרי שעה
    const STORAGE_KEY = "human_verified_until";

    const params = new URLSearchParams(window.location.search);

    if (params.get("verified") === "1") {
        localStorage.setItem(STORAGE_KEY, String(Date.now() + TTL_MS));
        window.history.replaceState({}, document.title, window.location.pathname + window.location.hash);
        return;
    }

    const verifiedUntil = parseInt(localStorage.getItem(STORAGE_KEY), 10);
    if (!Number.isFinite(verifiedUntil) || Date.now() > verifiedUntil) {
        window.location.replace("https://verify.r.is-cool.dev/?client=" + encodeURIComponent(CLIENT_ID));
    }
})();
</script>
```

זהו — אין צורך בשום דבר נוסף בצד שלכם.

## מגבלות וטיפים

- **המאגר ציבורי**, כך שכותרת ה-issue (כתובת האתר) והתוכן שלו (המייל) גלויים לכל אחד.
- זהו אימות "אני לא רובוט" קליל מול CAPTCHA של FormSubmit — לא מערכת אימות זהות מלאה, ולא הגנה מפני תוקף נחוש. מתאים לחסימת בוטים בסיסיים וספאם, לא ליותר מזה.
- הבדיקה מול ה-issue משתמשת ב-GitHub REST API ללא אימות (עד 60 בקשות בשעה **לכל מבקר**, לא משותף בין כל המשתמשים בשירות — כי הבדיקה רצה בדפדפן של כל מבקר בנפרד).
- אם תשנו את כתובת האתר, פשוט ערכו את כותרת ה-issue לכתובת החדשה.
