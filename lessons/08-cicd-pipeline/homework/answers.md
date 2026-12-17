# שיעור 8 — תשובות

## 1. CI, Continuous Delivery ו-Continuous Deployment

‏CI (Continuous Integration) הוא בדיקה ובנייה אוטומטיות של כל push, כדי לגלות תקלות תוך דקות. ‏Continuous Delivery מוסיף שלב: כל push שעבר את הבדיקות מסתיים ב-image מוכן ב-registry, עם תגית, ומוכן להתקנה, אבל בן אדם מחליט מתי להתקין. ‏Continuous Deployment הוא כשגם ההתקנה ב-cluster קורית אוטומטית. ה-pipeline שלי עושה CI ו-Continuous Delivery: הוא בודק, בונה ומעלה ל-`ghcr.io`, ואת `helm upgrade` אני עדיין מריצה ביד.

## 2. ה-runner ריק בכל ריצה

ה-runner הוא מחשב זמני של GitHub שנוצר לכל job ונמחק בסופו. זה מונע "אצלי זה עובד": אם הקוד תלוי בקובץ או בספרייה שקיימים רק במחשב שלי, הבנייה תיכשל ואגלה את זה מיד ולא ב-cluster. זה גם מונע שאריות מריצות קודמות, כמו קבצים או images ישנים, שהיו יכולים לגרום לריצה לעבור בלי שהקוד באמת תקין. בשלב הראשון ראיתי ש-`ls` לפני `actions/checkout` מחזיר תיקייה ריקה.

## 3. למה `build` צריך `needs: test`

כברירת מחדל כל ה-jobs ב-workflow רצים במקביל. בלי `needs: test`, אם יש שגיאת תחביר ב-backend, ה-job `test` היה נכשל, אבל ה-`build` היה רץ במקביל ומעלה ל-registry image עם קוד שבור ותגית תקינה למראה. עם `needs: test`, ה-`build` מתחיל רק אחרי ש-`test` הצליח, ואם הוא נכשל שלושת ה-builds מדולגים ושום image לא עולה.

## 4. למה תגית של commit ולא `latest`

הסיבה הראשונה: תגית של commit לא משתנה לעולם, ולכן תמיד יודעים בדיוק איזה קוד רץ ב-cluster. `latest` זזה בכל push, ולא ברור לאיזו גרסה היא מצביעה. הסיבה השנייה: rollback. אפשר לחזור לגרסה קודמת עם `--set backend.image.tag=<התגית הקודמת>` או `helm rollback`, כי ה-image הישן עדיין ב-registry תחת התגית שלו. בנוסף, אם התגית לא משתנה בין התקנות, Kubernetes לא רואה שינוי ב-Deployment ולא מחליף את ה-pods.

## 5. איך ה-workflow מעלה ל-`ghcr.io` בלי סיסמה

בכל ריצה GitHub יוצר token זמני, `secrets.GITHUB_TOKEN`, שתקף רק לריצה הזו ורק לריפו הזה. ב-workflow הגדרתי `permissions` עם `packages: write`, כך שה-token מורשה להעלות ל-`ghcr.io`, והצעד `docker login` משתמש בו. ה-token לא כתוב בקובץ: GitHub מכניס את הערך רק בזמן הריצה.

## 6. העלאה גם ל-Docker Hub

ה-`GITHUB_TOKEN` עובד רק מול GitHub, אז צריך access token של Docker Hub. שומרים אותו ב-Secrets של הריפו: Settings ← Secrets and variables ← Actions ← New repository secret, למשל בשם `DOCKERHUB_TOKEN`. ב-workflow פונים אליו לפי השם, `${{ secrets.DOCKERHUB_TOKEN }}`, ומעבירים אותו ל-`docker login` דרך `--password-stdin`, כדי שהערך לא יופיע בשורת הפקודה. את הערך אי אפשר לראות אחרי שנשמר, ו-GitHub מסתיר אותו בלוגים.

## 7. `Process completed with exit code 1`

כל פקודה מחזירה exit code כשהיא מסתיימת: ‎`0` הוא הצלחה, וכל מספר אחר הוא כישלון. כש-`py_compile` מצא שגיאת תחביר, הוא החזיר ‎`1`. ‏GitHub בודק רק את ה-exit code: אם הוא לא ‎`0`, הוא מסמן את ה-step באדום, מדלג על ה-steps שאחריו ומסמן את הריצה כנכשלת. הסיבה עצמה מופיעה בשורות שמעל, למשל `SyntaxError: expected ':'` או `error from registry: denied`.

## 8. למה התגית בהרצה מ-Run workflow זהה לקודמת

התגית היא 7 התווים הראשונים של `GITHUB_SHA`, כלומר ה-commit שעליו הריצה רצה. ‏`workflow_dispatch` לא יוצר commit חדש, אלא מריץ את ה-workflow על ה-commit האחרון ב-`main`, ולכן התגית יצאה זהה לריצה הקודמת (`73eb4dd`). זו לא בעיה: אותו קוד נבנה לאותו image, והתגית עדיין מצביעה בדיוק על הקוד שממנו נבנה. זה היה יכול להיות בעייתי רק אם ה-Dockerfile היה משתמש ב-base image בלי גרסה קבועה.

## 9. מה עוד נעשה ביד בד6

העתקתי ביד את התגית (`17cf584`) מה-Summary של הריצה, והרצתי ביד `helm upgrade` עם `--set` לכל אחד משלושת הסרוויסים. בכל push צריך לחזור על זה, ואפשר לטעות בתגית או לשכוח להתקין. הייתי רוצה שה-cluster יתעדכן לבד: ה-pipeline יעדכן את התגית בקובץ בריפו, וכלי בתוך ה-cluster, כמו Argo CD, יזהה את השינוי ויתקין אותו. זה Continuous Deployment, בגישת GitOps.
