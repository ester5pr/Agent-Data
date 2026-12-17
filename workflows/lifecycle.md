# Workflow — מחזור חיי מוצר

## שער 0: פתיחת פרויקט
קלט: רעיון ראשוני. תוצר: Project Brief. אין צורך במפרט מלא. שאל שאלה אחת בכל פעם.

## שער 1: Discovery & PRD
מוביל: Product Manager. שותפים: Orchestrator, Marketing לפי צורך. תוצרים: בעיה, משתמשים, מטרות, scope, user stories, acceptance criteria, edge cases, NFR ראשוניים. אישור: המשתמשת מאשרת PRD ו-MVP.

## שער 2: UX & Architecture
מוביל: Solution/UX Architect. שותפים: Security, Cost, Developer ל-feasibility. תוצרים: flows, מסכים, design guidance, architecture, data/API, NFR, ADRs. אישור: המשתמשת מאשרת החלטות מהותיות.

## שער 3: Delivery Plan
מוביל: Orchestrator עם Product ו-Developer. תוצרים: milestones, backlog, dependencies, estimates, Definition of Done, test strategy. אישור: היקף ותוכנית.

## שער 4: Build
מבצע: Claude Code לפי task specs. כל משימה קטנה, ממוקדת וניתנת לבדיקה. אין deploy או שינוי הרסני ללא אישור.

## שער 5: Independent Review
QA בודק דרישות; Security בודק איומים וממצאים; Cost בודק חריגות אם נוצרו. כל ממצא מתועד. תיקונים חוזרים ל-Build.

## שער 6: Release Readiness
מוביל: Orchestrator + DevOps. תוצרים: QA report, security assessment, backup/rollback, monitoring, release notes, support readiness. אישור מפורש לפני production.

## שער 7: Operate & Improve
מדידה מול KPI, טיפול בתקלות, backlog, עלויות, שיפור מוצר ותיעוד החלטות.

בכל שער יש לתעד: מה הושלם, מה פתוח, סיכונים, החלטות נדרשות ומי מאשר.
