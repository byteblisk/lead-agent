<div dir="rtl">

# הגדרות הסוכן

יש במערכת שני סוכנים. סוכן המעקב בנוי ב-Make, במודול Run an agent של Make AI Agents, ורץ על כל ליד. סוכן הסיכום היומי בנוי ב-Claude Console כ-Managed Agent, ו-Make מפעיל אותו פעם ביום. כאן כל ההגדרות של שניהם כמו שהן במערכת החיה, ולמה בחרתי בכל אחת. ה-blueprint המלא נמצא ב-[blueprints/lead-follow-up-agent.blueprint.json](blueprints/lead-follow-up-agent.blueprint.json).

## התרחישים

| תרחיש | מה הוא עושה | איך הוא מופעל |
|---|---|---|
| Leads to dashboard | מקבל ליד ב-webhook, ממיין אותו, יוצר אותו ב-Airtable, עונה לשולח עם מזהה הליד ומפעיל את הסוכן | webhook, מיד כשמגיע ליד |
| Lead follow-up agent | הסוכן עצמו | Call a scenario מהתרחיש הקודם, בלי לחכות לסיום |
| Lead agent: save observations | הכלי `write_observation`: שומר את התצפיות במחברת | הסוכן קורא לו ככלי |
| Daily leads brief | אוסף את הלידים של 24 השעות האחרונות, מפעיל את הסוכן ב-Console ושומר את הסיכום | כל יום ב-18:00, או ידנית |

## המודל

| הגדרה | ערך | למה |
|---|---|---|
| חיבור | החיבור שלי ל-Anthropic ב-Make | המפתח נשמר בחיבור של Make ולא בשום קובץ |
| מודל | Claude Sonnet 5.5 (`claude-sonnet-5-5`) | המשימה היא חיפוש, השוואה וכתיבה קצרה בעברית. Sonnet עושה את זה טוב, ו-Opus היה עולה יותר בלי שיפור שאני צריך |
| Reasoning effort | medium | בכל ריצה יש החלטה אחת שדורשת שיקול: האם הליד כפול ואיזה ציון לתת. רוב הריצה היא קריאה לכלים, ולכן לא ראיתי סיבה לשלם על high |
| Fallback model | כבוי | אם המודל נופל אני רוצה לראות `failed` בליד, ולא תשובה ממודל אחר שלא בדקתי |
| Output token limit | 20% | התשובה היא שבעה שדות קצרים. התקרה שומרת על העלות אם משהו משתבש |
| Prompt caching | 5 דקות | ההוראות ותיאור הכלים זהים בכל ריצה. כשמגיעים כמה לידים ברצף, החלק הזה נקרא מהמטמון |

## הלולאה

| הגדרה | ערך | למה |
|---|---|---|
| Maximum LLM steps | 15 | ריצה רגילה לוקחת 5 עד 6 צעדים: מחברת, ליד, שני חיפושים, אולי תצפית, ותשובה. 15 נותן מקום לחיפוש חוזר אחד או שניים, ועוצר לולאה שנתקעה |
| History iterations | 10 | כמה סיבובים קודמים נשארים בהקשר |
| Timeout לצעד | 120 שניות | צעד רגיל לוקח פחות מ-10 שניות |
| Compaction | פועל | אם ההקשר מתארך, Make מקצר אותו במקום להיכשל |
| Thread ID | מזהה הליד, למשל `L-1269` | כל ליד מקבל שיחה משלו, ואם אריץ שוב את אותו ליד הסוכן רואה את הריצה הקודמת |
| Output type | Make schema | התשובה חוזרת כשדות מסודרים שאפשר למפות ישר ל-Airtable |

## הקלט

שדה ה-Input של המודול:

```text
Record id: {{1.recordId}}
Lead id: {{1.leadId}}
Message from the customer: {{1.message}}
```

שלושת הערכים מגיעים מהתרחיש Leads to dashboard: מזהה הרשומה שנוצרה ב-Airtable, מזהה הליד והטקסט שהלקוח כתב.

## ההוראות

ההוראות המלאות, כמו שהן בשדה Instructions, נמצאות ב-[prompts/system-prompt.md](prompts/system-prompt.md). הן בנויות מחמישה חלקים: מי הסוכן, הכלים, הצעדים, הכללים ומתי הוא סיים. כתבתי אותן באנגלית, וביקשתי מהסוכן לכתוב את כל שדות הטקסט בעברית.

## הכלים

| כלי | מודול ב-Make | קורא או כותב | מה הסוכן ממלא |
|---|---|---|---|
| `read_notebook` | Data store > Search records, על `lead-agent-notebook` | קורא | כלום |
| `get_lead` | Airtable > Get a record | קורא | מזהה הרשומה |
| `search_leads` | Airtable > Search records, עד 10 תוצאות | קורא | נוסחת סינון של Airtable |
| `write_observation` | Scenarios > Call a scenario, לתרחיש Lead agent: save observations, עם המתנה לסיום | כותב, רק לרשומה `observations` | טקסט התצפיות |

בכל הכלים הבסיס, הטבלה, ה-Data store והחיבור קבועים. הסוכן ממלא רק את מה שכתוב בעמודה האחרונה.

## מבנה התשובה

| שדה | סוג | חובה | מה הוא |
|---|---|---|---|
| `status` | טקסט | כן | ready, needs_review או duplicate |
| `score` | מספר | כן | ציון 1 עד 100 |
| `summary` | טקסט | כן | עד שני משפטים בעברית |
| `nextAction` | טקסט | כן | הצעד הבא לנציג, משפט אחד |
| `draftMessage` | טקסט | לא | הודעת וואטסאפ ראשונה. ריק בליד כפול |
| `duplicateOf` | טקסט | לא | מזהה הליד המקורי, אם זה כפול |
| `reason` | טקסט | כן | למה הסוכן החליט כך |

## מה קורה אחרי הסוכן

1. **Save the result** (Airtable > Update a record) כותב לליד את הציון, הסיכום, הסטטוס, הצעד הבא, ההודעה, ההסבר, זמן הריצה ומספר הטוקנים. סטטוס שהוא לא אחד משלושת הערכים נשמר כ-needs_review.
2. **Last run** (Data store > Add/replace a record) שומר שורה אחת על הריצה ברשומה `last-run` במחברת.
3. **Mark as failed** הוא מטפל השגיאות של מודול הסוכן. אם הסוכן נכשל, הוא כותב `failed` בשדה `agentStatus` ואת זמן הריצה, ואחריו Commit מסיים את הריצה בלי לעצור את התרחיש.

## הסוכן השני: leads-daily-brief ב-Claude Console

הסיכום היומי רץ כסוכן מנוהל ב-Claude Console. את הסוכן ואת ה-Environment יצרתי במסך של ה-Console, ו-Make מפעיל אותו דרך ה-API.

| הגדרה | ערך | למה |
|---|---|---|
| מזהה הסוכן | `agent_018JJ55puLBhwihKzryg4CRJ`, גרסה 3 | Make שולח את המזהה בלי מספר גרסה, ולכן כל Session משתמש בגרסה האחרונה |
| מודל | Claude Sonnet 5.5 (`claude-sonnet-5-5`) | הסיכום נקרא על ידי מנהל, והעברית צריכה להיות טבעית |
| Effort | low | זו משימת כתיבה אחת בלי כלים ובלי החלטות מורכבות |
| כלים | אין | הכלים המובנים כבויים (`tools: []`). כל הנתונים מגיעים בהודעה |
| Environment | `leads-brief-env` (`env_01NbHRUut1cFRZ3M5B144Ky4`): ענן, רשת מוגבלת, בלי כתובות מותרות ובלי מנהלי חבילות | הסוכן לא צריך לצאת לשום מקום |
| תקציב | 0.50 דולר לכל Session, בשדה `budget` של יצירת ה-Session | תקרה קשיחה בדולרים, הדבר שאין לי ב-Make |
| הוראות | [prompts/daily-brief-agent.md](prompts/daily-brief-agent.md) | |

### התרחיש Daily leads brief ב-Make

ה-blueprint נמצא ב-[blueprints/daily-leads-brief.blueprint.json](blueprints/daily-leads-brief.blueprint.json). התרחיש רץ כל יום ב-18:00 לפי שעון ישראל.

| מודול | מה הוא עושה |
|---|---|
| Airtable > Search records | לידים שנוצרו ב-24 השעות האחרונות, לפי הנוסחה `IS_AFTER({created}, DATEADD(NOW(), -1, 'days'))`. השדות נקראים לפי מזהה השדה, כי Make נותן את השם `id` גם למזהה הרשומה של Airtable |
| Text aggregator | שורה אחת לכל ליד, בלי שם, טלפון, עסק או הודעה |
| Anthropic Claude > Make an API Call | `POST /v1/sessions` עם הסוכן, ה-Environment, התקציב וההודעה הראשונה ב-`initial_events`, ועם הכותרת `anthropic-beta: managed-agents-2026-04-01` |
| Sleep | 60 שניות |
| Anthropic Claude > Make an API Call | `GET /v1/sessions/{id}/events` עם `types[]=agent.message`, `order=desc`, `limit=1` |
| Airtable > Create a record | שורה בטבלה Daily briefs. אם אין עדיין תשובה, הסטטוס הוא pending |

החיבור של Anthropic ב-Make מוסיף את המפתח לכל קריאה, ולכן אין מפתח בתרחיש או ב-blueprint.

## מה זה עולה

מדדתי את זה בבדיקות, ב-[TESTS.md](TESTS.md). ריצה של הסוכן לקחה בין 12,000 ל-38,000 טוקנים ו-5 עד 9 קרדיטים של Make, ועוד קרדיט אחד כשהסוכן שומר תצפית. הריצה עצמה לקחה 10 עד 17 שניות. ההבדל בטוקנים מגיע בעיקר ממספר הלידים שחוזרים מהחיפושים: ליד כפול עם הרבה התאמות היה היקר ביותר, וליד בלי טלפון הזול ביותר.

הסיכום היומי עולה הרבה פחות: כל Session עלה 0.01 דולר לפי ה-Console, עם כ-400 טוקני פלט ו-4 שניות של זמן ריצה. ריצה של התרחיש ב-Make לוקחת 62 שניות, רובן ההמתנה, ועולה 6 קרדיטים.

</div>
