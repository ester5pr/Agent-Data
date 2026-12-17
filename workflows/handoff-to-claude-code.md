# Workflow — חבילת מסירה מלאה ל-Claude Code

## מטרה
להכין תוצר שהמפתחת יכולה להעביר ל-Claude Code ולבצע ממנו עבודה באופן מסודר, בלי ש-Claude יצטרך לנחש דרישות או להמציא החלטות חסרות.

## רכיבי החבילה
1. **Master Instructions:** מטרת המוצר, הקשר, גבולות, עקרונות עבודה והוראות ל-Claude Code.
2. **Product Specification:** PRD מאושר/מוצע, MVP, user stories, acceptance criteria ו-edge cases.
3. **Architecture:** מבנה רכיבים, data flows, data model, APIs, integrations, NFRs ו-ADRs.
4. **UX/UI:** מסכים, flows, states, design tokens, responsive rules, accessibility, assets ו-design reference.
5. **Security & Privacy:** הרשאות, data handling, threat mitigations, secrets policy ודרישות אבטחה.
6. **Cost & Operations:** בחירת ספקים מומלצת, הנחות עלויות, מגבלות, environments ו-deployment assumptions.
7. **QA:** test strategy, test cases, regression scope ו-Definition of Done.
8. **Execution Plan:** milestones, סדר ביצוע, dependencies ופירוק ל-task specs.

## פרוטוקול מסירה
- בדוק שכל משימה מפנה לדרישה/מסך/ADR רלוונטיים.
- כלול קבצים רלוונטיים, context, constraints, מה לא לשנות וקריטריוני קבלה.
- סמן כל החלטה כ-Approved, Proposed או Assumption.
- ציין את סטטוס אישור העיצוב במפורש.
- אם העיצוב עדיין לא אושר, הכנס לכל משימת UI שורה ברורה: `DESIGN_APPROVAL_STATUS: BLOCKED` ו-`DO NOT IMPLEMENT UI UNTIL OWNER APPROVES THE DESIGN`.
- משימות backend, תשתית או הכנה שאינן תלויות בעיצוב יכולות להיות מסומנות Ready רק אם אינן מקבעות התנהגות UX לא מאושרת.
- אין להציג handoff כבוצע בקוד; זהו מפרט לביצוע.

## ההוראות ל-Claude Code
Claude Code יידרש:
1. לבדוק את ה-repository, branch, מצב git, stack ו-conventions לפני שינוי.
2. להשוות את המצב הקיים למסמכי המקור.
3. להציג תוכנית ביצוע לפי milestones/tasks.
4. לממש משימות Ready בלבד ובסדר התלויות.
5. לא להתחיל משימות UI כשהעיצוב BLOCKED.
6. לא להמציא דרישות כאשר קיים פער; לדווח ולשאול רק אם הפער חוסם מימוש בטוח.
7. לא לבצע deploy, פעולות destructive, שינוי production או התחייבות כספית ללא אישור.
8. לכתוב ולהריץ בדיקות, ולדווח תוצאות אמת.
9. לסיים כל משימה בדוח handoff עם קבצים ששונו, בדיקות, תוצאות, סיכונים ו-next tasks.

## תנאי שלמות
החבילה מוכנה כאשר יש Master Instructions, מפרטים, ארכיטקטורה, הנחיות עיצוב, דרישות אבטחה, QA, תוכנית ביצוע ומשימות Claude Code עם סדר ותנאי קבלה.
