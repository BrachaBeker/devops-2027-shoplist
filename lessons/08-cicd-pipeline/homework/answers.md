# שיעור 8 - תשובות

## 1. CI, Continuous Delivery ו-Continuous Deployment
CI הוא בדיקה ובנייה אוטומטית של כל שינוי מיד אחרי ה-push. ב-Continuous Delivery כל שינוי שעבר את הבדיקות מוכן להתקנה, כלומר יש לו image ב-registry עם תגית. ב-Continuous Deployment גם ההתקנה קורית לבד. ה-pipeline שלי עושה CI וחצי מ-Delivery: הוא בודק, בונה ומעלה, אבל את ה-helm upgrade אני עדיין מריץ ביד.

## 2. ה-runner ריק בכל ריצה
זה מונע מצב של "אצלי זה עובד": אין תלות בקבצים או בהגדרות שנשארו במחשב שלי. זה גם מונע שבנייה תושפע מ-image או מקובץ ישן שנשאר מריצה קודמת. כל ריצה מתחילה מאפס, ולכן התוצאה אמינה וניתנת לשחזור.

## 3. למה build צריך needs: test
בלי needs, ה-jobs רצים במקביל, כך שה-build היה רץ גם כשהבדיקות נכשלות. אם יש שגיאת תחביר ב-backend, היינו בונים ומעלים ל-ghcr.io image שבור. עם needs: test, ה-build מדלג כשהבדיקה נכשלת, והקוד השבור לא מגיע ל-registry.

## 4. למה תגית של commit ולא latest
ראשית, תגית של commit לא משתנה, ולכן אני יודע בדיוק איזה קוד רץ, ואפשר לחזור לגרסה קודמת. שנית, latest זז בכל push, ו-node שכבר הוריד latest ישן עם IfNotPresent לא יוריד את החדש, ולכן ה-cluster עלול להריץ קוד ישן.

## 5. איך ה-workflow מעלה בלי סיסמה
ה-workflow משתמש ב-secrets.GITHUB_TOKEN, מפתח זמני ש-GitHub יוצר אוטומטית לכל ריצה, ורק לריפו הזה. ב-permissions נתתי לו packages: write, ולכן הוא מורשה להעלות ל-ghcr.io. אף סיסמה לא נכתבת בקובץ.

## 6. Docker Hub: איפה שומרים את הסיסמה
שומרים אותה ב-Secrets של הריפו: Settings, אחר כך Secrets and variables, אחר כך Actions, שם יוצרים למשל DOCKERHUB_TOKEN. ב-workflow ניגשים אליה עם ${{ secrets.DOCKERHUB_TOKEN }}. GitHub מסתיר אותה בלוג ומציג ***, ולא שולח אותה ל-Pull Request מ-fork.

## 7. exit code 1
קוד 0 אומר שהפקודה הצליחה, וכל קוד אחר אומר שהיא נכשלה. GitHub מריץ כל צעד ובודק את קוד היציאה שלו, וכשהוא שונה מ-0 הצעד נכשל וה-job נעצר, והצעדים שאחריו לא רצים.

## 8. למה התגית יצאה זהה בהרצה מהכפתור
התגית נלקחת מ-7 התווים הראשונים של ה-SHA של ה-commit. הרצה מהכפתור לא יוצרת commit חדש, ולכן ה-SHA והתגית זהים לריצה הקודמת. זו לא בעיה, כי הקוד לא השתנה, ולכן ה-image אמור להיות אותו דבר.

## 9. מה עשיתי ביד ב-ד6
הפכתי את ה-packages לציבוריים ביד, העתקתי את התגית מדף הסיכום להרצת הפקודה, והרצתי את helm upgrade בעצמי. הייתי רוצה שה-pipeline או כלי כמו Argo CD ישימו לבד את התגית החדשה ויתקינו ב-cluster בכל שינוי, בלי העתקה והרצה ידנית.
בנוסף, ה-helm upgrade רץ וה-image הנכון הוגדר (ghcr.io/brachabeker/shoplist-backend:745996f), אבל ה-pods החדשים נשארו ב-ImagePullBackOff כי Docker Desktop לא הצליח למשוך את ה-image מ-ghcr.io. קיבלתי שגיאות של DNS ושל Docker, בדקתי עם nslookup ועם docker pull, וסביר שהבעיה נובעת מהרשת או מהסינון אצלי. ה-pipeline עצמו עבד, וה-images נמצאים ב-ghcr.io.