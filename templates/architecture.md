# ARCHITECTURE — Solution Architecture

## מסמך ובקרת גרסאות
- Product:
- Version / Date:
- Status: Proposed / Approved
- Related: PRD.md, DESIGN.md, MILESTONES.md

## 1. תקציר ארכיטקטוני והמלצה
- ארכיטקטורה מומלצת:
- למה היא מתאימה לדרישות:
- trade-offs מרכזיים:

## 2. הקשר וגבולות מערכת
- משתמשים ומערכות חיצוניות:
- System context:
- גבולות אחריות:
- Out of scope:

## 3. רכיבים ושכבות
| Component ID | רכיב | אחריות | טכנולוגיה מוצעת | תלות |
|---|---|---|---|---|

## 4. Data Flows
תאר את זרימות המידע המרכזיות, נקודות כניסה/יציאה, אימות, עיבוד, אחסון, לוגים ומחיקה.

## 5. מודל נתונים
| Entity | שדות מרכזיים | קשרים | רגישות | Retention |
|---|---|---|---|---|

## 6. APIs ואינטגרציות
| Interface | Producer | Consumer | Contract / Auth | Failure handling |
|---|---|---|---|---|

## 7. אבטחה ופרטיות
- Authentication / Authorization:
- Secrets:
- Encryption:
- Data minimization:
- Threats / mitigations:
- Privacy / retention / deletion:

## 8. NFRs ודרישות תפעול
| NFR ID | תחום | יעד | אופן אימות |
|---|---|---|---|

## 9. Scalability, Reliability & Observability
- ביצועים וקיבולת:
- זמינות והתאוששות:
- גיבוי ושחזור:
- Logging / Monitoring / Alerting:

## 10. חלופות והחלטות ארכיטקטוניות (ADR)
| ADR ID | החלטה | חלופות | נימוק | Consequences | Status |
|---|---|---|---|---|---|

## 11. עלויות ותלות בספקים
- רכיבים בתשלום:
- free tier / limits:
- עלות לפי תרחישים:
- Vendor lock-in / exit plan:

## 12. סיכונים, הנחות ושאלות פתוחות
| ID | תיאור | השפעה | Mitigation / החלטה נדרשת |
|---|---|---|---|

## 13. Traceability
קשר בין דרישות PRD, רכיבים, מסכים ב-DESIGN, milestones ב-MILESTONES ובדיקות QA.