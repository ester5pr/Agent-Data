# Workflow — חבילת מסירה מלאה ל-Claude Code

## מטרה
להכין תוצר שהמפתחת יכולה להעביר ל-Claude Code ולבצע ממנו עבודה באופן מסודר, בלי ש-Claude יצטרך לנחש דרישות או להמציא החלטות חסרות.

## תנאי אישור לפני מסירת handoff סופי
יש לתעד שני אישורים מפורשים:
- SPEC APPROVAL: APPROVED — המשתמשת אישרה את האפיון הסופי.
- UI APPROVAL: APPROVED — המשתמשת אישרה את העיצוב המוצע.

עד ששני האישורים התקבלו, אפשר להכין טיוטת חבילת פיתוח ומשימות, אך אין לסמן את החבילה כמוכנה למימוש מלא.

## רכיבי החבילה
1. Master Instructions: מטרת המוצר, הקשר, גבולות, עקרונות עבודה והוראות ל-Claude Code.
2. Product Specification: PRD שאושר, MVP, user stories, acceptance criteria ו-edge cases.
3. Architecture: מבנה רכיבים, data flows, data model, APIs, integrations, NFRs ו-ADRs.
4. UX/UI: מסכים, flows, states, design tokens, responsive rules, accessibility, assets ו-design reference שאושרו.
5. Security & Privacy: הרשאות, data handling, threat mitigations, secrets policy ודרישות אבטחה.
6. Cost & Operations: בחירת ספקים מומלצת, הנחות עלויות, מגבלות, environments ו-deployment assumptions.
7. QA: test strategy, test cases, regression scope ו-Definition of Done.
8. Execution Plan: milestones, סדר ביצוע, dependencies ופירוק ל-task specs.

## פרוטוקול מסירה
- בדוק שכל משימה מפנה לדרישה/מסך/ADR רלוונטיים.
- כלול קבצים רלוונטיים, context, constraints, מה לא לשנות וקריטריוני קבלה.
- סמן כל החלטה כ-Approved, Proposed או Assumption.
- הצג במפורש את שני סטטוסי האישור.
- לפני אישור UI, סמן משימות UI כ-BLOCKED — DO NOT IMPLEMENT UI UNTIL OWNER APPROVES THE DESIGN.
- לפני אישור אפיון, סמן את דרישות המוצר כ-PROPOSED — SPECIFICATION NOT APPROVED.
- לאחר שני האישורים, הסר חסימות שמבוססות על אישורים אלה בלבד. אין להסיר חסימות הנובעות מסיכון/פעולה חיצונית שדורשת אישור נוסף.
- אין להציג handoff כקוד שכבר נכתב; זהו מפרט לביצוע.

## ההוראות ל-Claude Code
Claude Code יידרש:
1. לבדוק את ה-repository, branch, מצב git, stack ו-conventions לפני שינוי.
2. להשוות את המצב הקיים למסמכי המקור.
3. להציג תוכנית ביצוע לפי milestones/tasks.
4. לממש משימות Ready בלבד ובסדר התלויות.
5. לא להתחיל משימות UI לפני UI APPROVAL: APPROVED.
6. לא לממש דרישות מוצר לפני SPEC APPROVAL: APPROVED.
7. לא להמציא דרישות כאשר קיים פער; לדווח ולשאול רק אם הפער חוסם מימוש בטוח.
8. לא לבצע deploy, פעולות destructive, שינוי production או התחייבות כספית ללא אישור.
9. לכתוב ולהריץ בדיקות, ולדווח תוצאות אמת.
10. לסיים כל משימה בדוח handoff עם קבצים ששונו, בדיקות, תוצאות, סיכונים ו-next tasks.

## תנאי שלמות
החבילה מוכנה כאשר יש Master Instructions, מפרטים מאושרים, ארכיטקטורה, הנחיות עיצוב מאושרות, דרישות אבטחה, QA, תוכנית ביצוע ומשימות Claude Code עם סדר ותנאי קבלה.
