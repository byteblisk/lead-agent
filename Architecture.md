<div dir="rtl">

# ארכיטקטורה: מאיפה המידע מגיע ולאן הוא הולך

הקובץ הזה מתאר את המערכת כולה סביב סוכן מעקב הלידים: מה מפעיל את הסוכן, מאיפה הוא מקבל מידע, מה הוא עושה עם הפלט, ואיך הפלט מגיע לנציג בדשבורד. התכנון של הסוכן עצמו נמצא ב-[SPEC.md](SPEC.md).

## הרכיבים

| רכיב | מה הוא | איפה הוא רץ | התפקיד במערכת |
|---|---|---|---|
| מקור הליד | טופס באתר, מערכת של שותף, או כל קוד ששולח בקשת HTTP | אצל הלקוח | שולח ליד חדש ל-webhook |
| Leads to dashboard | תרחיש Make מבונוס 1 | Make | מקבל את הליד, ממיין אותו, שומר אותו ב-Airtable, מחזיר מזהה לשולח, ומפעיל את הסוכן |
| Lead follow-up agent | תרחיש Make עם המודול Run an agent | Make | הסוכן עצמו: הלולאה, הכלים והתשובה |
| Claude Sonnet 5.5 | המודל | Anthropic, דרך החיבור שלי ב-Make | מחליט על הצעד הבא בכל סיבוב של הלולאה |
| Leads | טבלה ב-Airtable | Airtable | מקור האמת של כל הלידים. הסוכן קורא ממנה דרך כלים, והתרחיש כותב אליה את התוצאה |
| Lead agent: save observations | תרחיש Make קטן עם שלושה מודולים | Make | הכלי `write_observation`: מקבל את טקסט התצפיות ושומר אותו ברשומה `observations` במחברת. המפתח קבוע בתוך התרחיש |
| Daily leads brief | תרחיש Make מתוזמן | Make | פעם ביום אוסף את הלידים של 24 השעות האחרונות, שולח אותם לסוכן ב-Console ושומר את הסיכום |
| leads-daily-brief | סוכן ב-Claude Console (Managed Agents) | Anthropic | כותב את הסיכום היומי למנהל. בלי כלים ובלי גישה לרשת |
| Daily briefs | טבלה ב-Airtable | Airtable | הסיכומים היומיים, עם מזהה ה-Session של כל אחד |
| lead-agent-notebook | Data store ב-Make | Make | המחברת של הסוכן: כללים, תצפיות וסיכום הריצה האחרונה |
| leads | פונקציה ב-Supabase | Supabase | השרת הקטן שבין הדשבורד הציבורי ל-Airtable. שומר את המפתח של Airtable בסוד ומחזיק עותק של הנתונים ל-15 דקות |
| הדשבורד | אתר React | GitHub Pages | מציג לנציג את הלידים, את הציון ואת המלצת הסוכן |
| Lead AI score | תרחיש Make מבונוס 2 | Make | ציון AI פשוט לליד אחד, כשנציג לוחץ על הכפתור בדשבורד. לא חלק מהסוכן, אבל כותב לאותם שדות ציון |

## התרשים של המערכת

החיצים הרציפים הם זרימת המידע של ליד חדש. החיצים המקווקווים הם קריאות של הסוכן לכלים שלו בתוך הלולאה, ושל הדשבורד לשרת.

```mermaid
flowchart TB
    SRC["מקור הליד<br/>טופס באתר או מערכת אחרת"]

    subgraph MAKE1["Make: Leads to dashboard"]
        WH["Webhook"] --> EX["מיון הליד<br/>Make AI Toolkit"] --> CR["יצירת ליד<br/>Airtable Create"] --> RS["תשובה לשולח<br/>מזהה הליד"] --> CALL["Call a scenario<br/>בלי לחכות"]
    end

    subgraph MAKE2["Make: Lead follow-up agent"]
        START["Start scenario<br/>recordId, leadId, message"] --> AG["Run an agent<br/>Claude Sonnet 5.5"]
        AG -->|"תשובה במבנה קבוע"| UP["כתיבת התוצאה<br/>Airtable Update"]
        UP --> LR["סיכום ריצה<br/>last-run"]
        AG -.->|"אם נכשל"| ERR["טיפול בשגיאה<br/>agentStatus = failed"]
        AG <-.->|"קריאה ותשובה"| T1["search_leads<br/>קריאה"]
        AG <-.-> T2["get_lead<br/>קריאה"]
        AG <-.-> T3["read_notebook<br/>קריאה"]
        AG <-.-> T4["write_observation<br/>Call a scenario"]
    end

    subgraph MAKE3["Make: Lead agent: save observations"]
        OBS["Start scenario<br/>observations"] --> SAVE["Data store Add/replace<br/>המפתח קבוע: observations"] --> RET["Return output<br/>saved"]
    end

    AT[("Airtable<br/>טבלת Leads")]
    NB[("Make Data store<br/>lead-agent-notebook")]
    SB["Supabase<br/>פונקציית leads<br/>עותק ל-15 דקות"]
    DB["הדשבורד<br/>GitHub Pages"]
    REP["הנציג"]

    SRC -->|"שם, חברה, טלפון, הודעה"| WH
    RS -.->|"ok, id"| SRC
    CR -->|"רשומה חדשה"| AT
    CALL -->|"recordId, leadId, message"| START
    T1 -.-> AT
    T2 -.-> AT
    T3 -.-> NB
    T4 -.->|"observations"| OBS
    SAVE --> NB
    UP -->|"ציון, סיכום, סטטוס,<br/>צעד הבא, הודעה מוצעת"| AT
    LR --> NB
    ERR --> AT
    AT -->|"קריאה עם המפתח הסודי"| SB
    SB -->|"JSON"| DB
    DB -->|"כרטיס הליד: המלצת הסוכן"| REP
```

## מה מפעיל את הסוכן

**הטריגר הראשי הוא ליד חדש.** כשליד מגיע ל-webhook של Leads to dashboard, התרחיש שומר אותו ב-Airtable ומחזיר לשולח את מזהה הליד, כמו בבונוס 1. רק אחרי זה מודול Call a scenario מפעיל את תרחיש הסוכן, בלי לחכות לתשובה שלו. בחרתי בסדר הזה משתי סיבות. הראשונה, השולח, למשל הקוד של טופס באתר, מקבל תשובה תוך שניות ולא מחכה עד שהסוכן מסיים, שזה יכול לקחת חצי דקה. השנייה, אם הסוכן נכשל, הליד כבר שמור, ושום דבר לא הולך לאיבוד.

הסוכן מקבל שלושה קלטים: מזהה הרשומה ב-Airtable כדי לשלוף את הליד, מזהה הליד כדי להשתמש בו כמזהה השיחה, וההודעה המקורית של הלקוח כדי שלא יצטרך לנחש מה הלקוח ביקש.

**טריגר שני הוא הרצה ידנית.** אני מריץ את התרחיש של הסוכן ב-Make עם קלטים שאני מזין. ככה בדקתי אותו לפני שחיברתי אותו לבונוס 1, וככה אני מריץ אותו שוב על ליד שקיבל "צריך בדיקה" אחרי שתיקנתי בו פרט.

בחרתי לא להשתמש בטריגר של "רשומה חדשה ב-Airtable", שבודק את הטבלה כל כמה דקות. הוא היה עובד בלי לגעת בתרחיש של בונוס 1, אבל הוא מוסיף השהיה של כמה דקות ועולה פעולה בכל בדיקה גם כשאין לידים חדשים. הקריאה הישירה מבונוס 1 מיידית ועולה רק כשיש ליד.

## מה קורה בתוך הריצה

ככה נראית ריצה של הסוכן על ליד אחד, מההפעלה ועד שהנציג רואה את ההמלצה:

```mermaid
sequenceDiagram
    autonumber
    participant L as Leads to dashboard
    participant A as Run an agent
    participant C as Claude
    participant T as הכלים
    participant AT as Airtable
    participant NB as המחברת
    participant D as הדשבורד

    L->>A: recordId, leadId, message
    A->>C: ההוראות, הקלט ותיאור הכלים
    C->>T: read_notebook
    T->>NB: קריאת כל הרשומות
    NB-->>C: כללים, תצפיות, ריצה אחרונה
    C->>T: get_lead: recordId
    T->>AT: שליפת הליד
    AT-->>C: פרטי הליד
    C->>T: search_leads: אותו טלפון או אותו עסק
    T->>AT: חיפוש
    AT-->>C: לידים תואמים, אם יש
    C->>T: search_leads: אותו מקור ותחום
    T->>AT: חיפוש
    AT-->>C: עד 10 לידים דומים
    opt יש תצפית חדשה שנשענת על הנתונים
        C->>T: write_observation
        T->>NB: התרחיש save observations שומר את הרשימה
        NB-->>C: saved: observations
    end
    C-->>A: תשובה במבנה קבוע
    A->>AT: Update: aiScore, aiSummary, agentStatus, agentAction, agentDraft, agentReason, agentRunAt, agentTokens
    A->>NB: last-run
    D->>AT: Supabase: קריאת הטבלה
    AT-->>D: הליד עם המלצת הסוכן
```

הסדר של הקריאות לכלים הוא לא קבוע. זה מה שהופך את זה לסוכן. בליד כפול, למשל, הסוכן עוצר אחרי החיפוש הראשון ולא מחפש לידים דומים, כי אין טעם לכייל ציון לליד שלא יטופל. בליד בלי טלפון הוא לא יכול לחפש כפולים לפי טלפון, אז הוא מחפש לפי שם העסק ומסמן "צריך בדיקה".

## מה עושים עם הפלט

הפלט של הסוכן הוא המלצה, לא פעולה. הוא עובר ארבע תחנות:

1. **Airtable.** מודול Update a record כותב את התשובה לשדות של הסוכן בליד: ציון, סיכום, סטטוס, צעד הבא, הודעה מוצעת, הסבר, זמן הריצה וכמות הטוקנים. רשימת השדות קבועה במודול, והסוכן לא יכול להוסיף לה שדות. השדות שהנציג מנהל, כמו הסטטוס של הליד, הנציג המשויך והשווי, לא נכתבים.
2. **המחברת.** אותו תרחיש כותב את רשומת `last-run` עם הליד, הציון והסטטוס. בריצה הבאה הסוכן רואה אותה.
3. **השרת ב-Supabase.** הפונקציה `leads` קוראת את הטבלה ושומרת עותק ל-15 דקות, כדי לא לחרוג מ-1,000 הקריאות בחודש של Airtable. המשמעות היא שההמלצה של הסוכן מופיעה בדשבורד עד 15 דקות אחרי שהסוכן סיים, או מיד אחרי לחיצה על "רענון" בדשבורד, שקורא את הטבלה מחדש.
4. **הדשבורד והנציג.** בכרטיס של הליד הנציג רואה את המלצת הסוכן: הסטטוס, הצעד הבא, ההודעה המוצעת עם כפתור העתקה, וההסבר. בטבלה הראשית, לידים שסומנו "צריך בדיקה" או "כפול" מקבלים סימן בעמודת ציון AI. הנציג מחליט אם לשלוח את ההודעה, לערוך אותה או להתעלם ממנה.

אם הריצה נכשלת, למשל כי החיבור ל-Anthropic נפל או שהסוכן הגיע לתקרה של 15 צעדים, מודול טיפול בשגיאות כותב `failed` בשדה `agentStatus`. בדשבורד הליד מופיע עם תגית "נכשל", והנציג מטפל בו ידנית כמו לפני שהיה סוכן.

## הסיכום היומי ב-Claude Console

הסוכן השני רץ אצל Anthropic, ו-Make מפעיל אותו דרך ה-API של Managed Agents. Make לא מחכה לזרם האירועים. הוא פותח Session עם ההודעה הראשונה, מחכה דקה, ואז קורא את ההודעה האחרונה של הסוכן.

```mermaid
sequenceDiagram
    autonumber
    participant M as Make: Daily leads brief
    participant AT as Airtable
    participant API as Claude API
    participant S as Session ב-Console
    participant B as Daily briefs

    Note over M: כל יום ב-18:00, או הרצה ידנית
    M->>AT: לידים מ-24 השעות האחרונות
    AT-->>M: הלידים עם ההמלצות של סוכן המעקב
    M->>M: שורה לכל ליד, בלי שם, טלפון ועסק
    M->>API: POST /v1/sessions: סוכן, Environment, תקציב, הודעה
    API->>S: Session חדש
    API-->>M: מזהה ה-Session
    S->>S: הסוכן כותב את הסיכום
    M->>M: Sleep, דקה
    M->>API: GET /v1/sessions/{id}/events, ההודעה האחרונה של הסוכן
    API-->>M: הסיכום
    M->>B: תאריך, סיכום, מספר לידים, מזהה Session, סטטוס
```

ה-Session נשאר ב-Console אחרי הריצה, ושם אפשר לראות ב-Session viewer את ההודעה, את התשובה ואת העלות. אם הסוכן לא סיים תוך דקה, השורה נשמרת כ-pending עם מזהה ה-Session, והתשובה מחכה ב-Console.

## איפה נשמר כל סוד

| סוד | איפה הוא שמור | מי משתמש בו |
|---|---|---|
| המפתח של Anthropic | בחיבור Anthropic Claude ב-Make | המודול Run an agent, והקריאות ל-Console בתרחיש Daily leads brief |
| החיבור ל-Airtable | בחיבור OAuth של Airtable ב-Make | כלי החיפוש, כלי השליפה ומודול העדכון |
| המפתח של Airtable לדשבורד | בסודות של Supabase | הפונקציה `leads` |
| כתובות ה-webhook | ב-Make ובסודות של Supabase | השולחים והפונקציה |

שום מפתח לא מופיע בהוראות של הסוכן, במחברת, ב-blueprint שבריפו או בקוד של הדשבורד. זה הכלל מהשיעור: המפתח לא נכנס לחדר. הסוכן רואה רק את התוצאות של הכלים, לא את החיבורים שמאחוריהם.

## מה היה משתנה ב-Managed Agents של Claude

בניתי את הסוכן ב-Make כי ה-webhook, הטבלה והתרחישים כבר שם. אם הייתי מעביר אותו לפלטפורמה של Claude, ככה היה נראה המיפוי:

| ב-Make | ב-Managed Agents |
|---|---|
| המודול Run an agent עם ההוראות והכלים | Agent עם מודל, הוראות וכלים, עם מספר גרסה |
| ארבעת ה-module tools | מחבר MCP ל-Airtable, וכלי הקבצים שקוראים וכותבים במחברת |
| Data store בשם lead-agent-notebook | Memory store שמחובר כתיקייה בכל Session |
| החיבורים ב-Make | Credential vault |
| Call a scenario מבונוס 1 | יצירת Session דרך ה-API מתוך תרחיש בונוס 1 |
| תקרת 15 צעדים ומספר הטוקנים בשדה | תקציב בדולרים ל-Session, ו-Session viewer לכל קריאה |
| כתיבה ל-Airtable במודול קבוע אחרי הסוכן | מדיניות הרשאות של "תמיד לשאול" על כלי הכתיבה של Airtable |

ההבדל המעשי העיקרי הוא התקציב: בפלטפורמה של Claude אפשר לשים תקרה בדולרים לכל ריצה, וב-Make אני מגביל את מספר הצעדים ומודד את הטוקנים.

</div>
