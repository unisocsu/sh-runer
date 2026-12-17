# Shell Runner – גרסה מוקדמת

גרסה ראשונה ומוקדמת של אפליקציית **Shell Runner** (`com.example.shellrunner`) להרצת סקריפטים של `sh` באנדרואיד.

## מה יש בריפו

| קובץ | מצב |
|---|---|
| `app/src/main/AndroidManifest.xml` | קיים ומלא – מגדיר את האפליקציה, ההרשאות וה-Activity הראשי |
| `build.gradle`, `settings.gradle`, `app/build.gradle` | ריקים (0 בתים) |
| שאר קובצי המקור (`MainActivity` ועוד) | טרם הועלו / ריקים |

## מה ה-Manifest מגדיר

- שם האפליקציה: **Shell Runner**
- הרשאות: `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE` (עד API 28), `MANAGE_EXTERNAL_STORAGE`, `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE`
- `requestLegacyExternalStorage="true"` לגישה לאחסון ב-Android 10
- Activity ראשי (`com.example.shellrunner.MainActivity`) עם תמיכה בשינויי מקלדת/אוריינטציה

למימוש המלא והעדכני ראו את הריפו `sh-runer1`.
