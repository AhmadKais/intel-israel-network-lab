# אמיר שאהין – פרויקט הרשת של SpaceX Israel: בונים מאפס, מכשיר אחרי מכשיר

> 🇬🇧 **English version:** [README.md](README.md)

> **בשביל אמיר שאהין** (פרויקט גמר, שאלון 735918). זה **מדריך מלא, לחיצה אחרי לחיצה**: הוא אומר **על מה ללחוץ, מה לגרור, מה להקליד, איפה להקליד ולמה**, מכשיר אחרי מכשיר, עד שכל הרשת של SpaceX Israel עובדת.
> לא צריך לדעת כלום לפני שמתחילים. פשוט עוברים עליו **לפי הסדר**.
>
> * **המבנה** לקוח מאחד הפרויקטים הטובים של השנה שעברה (3 סניפים; בכל סניף נתב MAIN + נתב BACKUP עם HSRP, שני מתגי הפצה, ארבעה מתגי מחלקה, שרת, ונתב EDGE שמדבר BGP עם ספק האינטרנט – ISP), והטעויות של אותו פרויקט תוקנו.
> * **השמות** לקוחים **מההצעה שלך**: SpaceX; תל אביב (מטה), יקנעם ומצפה רמון; המחלקות שלך.
> * **כל מה שכתוב כאן נבנה ונבדק** ב-Cisco Packet Tracer 9 לפני שנכתב. אם מקלידים בדיוק מה שכתוב, זה יעבוד.
> * **צילומי מסך לכל שלב:** מתחת לשלבים יש תיבות כמו **📷 Screenshots…**: לוחצים עליהן כדי לפתוח את התמונה של מה שבדיוק צריך להופיע על המסך (צולם ב-Packet Tracer 9.0.1). הן סגורות כברירת מחדל כדי שהטקסט יישאר קל לקריאה.
> * **תרגול למבחן (פרק 10):** 30 שאלות עם תשובות, 8 הדגמות חיות של "מה קורה אם…" ו-6 משימות בנייה. כל הדגמה וכל משימה בוצעו על הרשת שנבדקה ויש להן צילומי מסך.
> * **תצורות מוכנות:** בתיקייה [`configs/`](configs/) יש את התצורה המלאה של כל נתב, כל מתג וה-ASA, קובץ טקסט אחד לכל מכשיר, כדי שאפשר יהיה להשוות את העבודה שלך.

![הרשת המוגמרת](images/20-full-topology.png)

---

## תוכן העניינים

* [0. לפני שמתחילים](#0-לפני-שמתחילים)
* [1. התמונה הגדולה](#1-התמונה-הגדולה)
* [2. התכנון (שמות, VLANs, כתובות, סיסמאות)](#2-התכנון-שמות-vlans-כתובות-סיסמאות)
* [3. שלב A: מציבים את 60 המכשירים, אחד אחד](#3-שלב-a-מציבים-את-60-המכשירים-אחד-אחד)
* [4. שלב B: מחברים את 75 הכבלים, אחד אחד](#4-שלב-b-מחברים-את-75-הכבלים-אחד-אחד)
* [5. שלב C: איך מקלידים פקודות (יסודות ה-CLI)](#5-שלב-c-איך-מקלידים-פקודות-יסודות-ה-cli)
* [6. שלב D: מגדירים את מכשירי הרשת, אחד אחד](#6-שלב-d-מגדירים-את-מכשירי-הרשת-אחד-אחד)
* [7. שלב E: מגדירים את 4 השרתים](#7-שלב-e-מגדירים-את-4-השרתים)
* [8. שלב F: מגדירים את 27 המחשבים](#8-שלב-f-מגדירים-את-27-המחשבים)
* [9. שלב G: בודקים הכול](#9-שלב-g-בודקים-הכול)
* [10. משימות מבחן: מתרגלים את מה שהבוחן ישאל](#10-משימות-מבחן-מתרגלים-את-מה-שהבוחן-ישאל)
* [11. פתרון תקלות](#11-פתרון-תקלות)
* [12. מה מכוסה מתוך ההצעה שלך](#12-מה-מכוסה-מתוך-ההצעה-שלך)
* [13. נספח: קובצי תצורה](#13-נספח-קובצי-תצורה)

---

## 0. לפני שמתחילים

**מה צריך:** Cisco Packet Tracer **9.x** (גם 8.2 עובד), עכבר, ובערך 10–15 שעות. כדאי לפרוס את העבודה על כמה ימים; מותר לעצור אחרי כל שלב.

**כללי זהב**

1. **עושים את השלבים לפי הסדר.** כל שלב צריך את השלבים שלפניו.
2. **שומרים לעיתים קרובות מאוד** עם `Ctrl + S`. Packet Tracer יכול לקרוס.
3. **השמות חייבים להיות בדיוק כמו שכתוב** (אותיות גדולות, `-`). פקודות בהמשך משתמשות בשמות האלה.
4. כשתיבה אומרת **✅ Check** (בדיקה), עושים את הבדיקה. **לא ממשיכים עד שהיא עוברת.**
5. `Text in this font` = משהו ש**לוחצים** עליו או ש**מקלידים בדיוק**.
6. בחלון הפקודות אפשר **להעתיק ולהדביק**: מסמנים את השורות בעמוד הזה → `Ctrl + C` → לוחצים בתוך חלון ה-CLI השחור → `Ctrl + V`. **קוראים את ה"למה" לפני שמדביקים**, כי הבוחן יבקש להסביר כל שורה. אם ההדבקה לא עובדת, מקלידים את השורות אחת אחת ולוחצים `Enter` אחרי כל שורה.

**תנועות עכבר בסיסיות ב-Packet Tracer**

| כדי… | עושים כך |
|---|---|
| לשים מכשיר על המסך | לוחצים על האייקון שלו בלוח הכלים שבפינה השמאלית התחתונה, ואז לוחצים פעם אחת על מקום ריק באזור הלבן |
| לפתוח מכשיר | לוחצים עליו פעם אחת (נפתח חלון עם לשוניות: Physical / Config / CLI / Desktop / Services) |
| להזיז מכשיר | גוררים אותו עם הכפתור השמאלי של העכבר |
| לגרור ("גרור ושחרר") | לוחצים עם הכפתור השמאלי על הפריט, **ממשיכים להחזיק**, מזיזים את העכבר אל היעד, ומשחררים |
| לסגור חלון של מכשיר | ה-`X` בפינה הימנית העליונה של החלון |
| להגדיל / להקטין | אייקוני הזכוכית המגדלת בסרגל הכלים העליון, או `Ctrl` + גלגלת העכבר |
| למחוק טעות | מסמנים אותה ולוחצים `Delete`, או כלי ה-`X` (Delete) בשורה השנייה של סרגל הכלים |
| לבטל פעולה | `Ctrl + Z` |

---

## 1. התמונה הגדולה

ל-SpaceX Israel יש **3 סניפים**. בכל סניף יש מחלקות (הנהלה, מכירות, הנדסה…) וכל מחלקה
מקבלת **VLAN** משלה, "רשת וירטואלית" נפרדת, כך שמחלקות לא רואות את התעבורה אחת של השנייה אלא אם נתב מאפשר להן.

| סניף | תפקיד (מתוך ההצעה שלך) | פרוטוקול ניתוב בתוך הסניף | דברים מיוחדים בסניף הזה |
|---|---|---|---|
| **תל אביב (TLV)** | מטה: הנהלה, מכירות Starlink | **OSPF area 0** | שרת DNS/אתר/דואר ראשי `www.spacex.com` |
| **יקנעם (YOK)** | מרכז הנדסה (צפון) | **EIGRP 20** | **חומת אש ASA** לאינטרנט, **מתג שכבה 3 (3560)**, **static NAT** לשרת האתר, **PAT** על ה-ASA |
| **מצפה רמון (MR)** | תחנת קרקע (דרום) | **OSPF area 1** | **PAT (NAT overload)** על הנתבים |

בין הסניפים יש **ISP** (ספק אינטרנט). לכל סניף יש **נתב EDGE** שמדבר
**BGP** עם ה-ISP. BGP הוא הפרוטוקול שמחבר בין חברות/רשתות שונות באינטרנט.
ל-ISP יש גם **INTERNET-SRV** (כתובת `8.8.8.8`, שם `www.starlink.com`) שמשחק את תפקיד "האינטרנט".

### מה יש בתוך סניף אחד (שלושתם בנויים באותה צורה)

```
                       ISP (BGP)
                          |
                      [R-EDGE]            <- talks BGP to the ISP, OSPF/EIGRP to the branch
                     /        \   (serial cables)
               [R-MAIN]      [R-BKP]      <- two routers = redundancy (HSRP). PCs use a "virtual" gateway .254
                   |             |
             [SW-DIST1]=====[SW-DIST2]    <- distribution switches (trunks, VTP server, STP root)
               |  |  |  \   / |  |  |
           [SW-MGMT][SW-dept2][SW-dept3][SW-SRV]   <- one access switch per department/VLAN
             PCs      PCs       PCs      SERVER
```

* **למה שני נתבים (MAIN + BKP)?** אם MAIN מתקלקל, BKP לוקח את מקומו אוטומטית. זה **HSRP**:
  שני הנתבים חולקים כתובת IP "וירטואלית" (`.254`) שהמחשבים משתמשים בה כ-gateway (שער ברירת מחדל).
* **למה שני מתגי הפצה?** מאותה סיבה: לכל מתג מחלקה יש כבל ל**שניהם**.
  **STP** (Spanning Tree) חוסם מסלול אחד כדי שלא תהיה לולאה, ופותח אותו אם המסלול השני נשבר.
* **למה פורט נתב אחד ל-4 VLANs?** זה נקרא **router-on-a-stick**: פורט פיזי אחד (`G0/0`)
  מחולק ל-4 תת-ממשקים (sub-interfaces: `G0/0.100`, `G0/0.120`…), אחד לכל VLAN.
* **למה שרת בכל סניף?** הוא נותן למחשבים כתובות IP (**DHCP**), מתרגם שמות (**DNS**),
  בודק סיסמאות של מנהלי הרשת (**AAA/RADIUS**), נותן את השעה (**NTP**), ושומר יומנים (**Syslog**).

### תקריב של סניף תל אביב (מה שבונים ראשון)

![סניף תל אביב](images/21-branch-closeup-tlv.png)

---

## 2. התכנון (שמות, VLANs, כתובות, סיסמאות)

> מהנדסים תמיד **מתכננים קודם, בונים אחר כך**. כדאי להדפיס את הפרק הזה או להשאיר אותו פתוח ליד Packet Tracer.

### 2.1 רשימת המכשירים (60 מכשירים)

| איפה | שם המכשיר | הדגם ב-Packet Tracer | מה הוא עושה |
|---|---|---|---|
| אינטרנט | `ISP` | Router **1941** + 2 × **HWIC-2T** | ספק האינטרנט, BGP AS 400 |
| אינטרנט | `INTERNET-SRV` | **Server-PT** | "האינטרנט": 8.8.8.8, www.starlink.com |
| כל סניף | `XXX-R-EDGE` | Router **1941** + 2 × **HWIC-2T** | סניף ↔ ISP (BGP) |
| כל סניף | `XXX-R-MAIN` | Router **1941** + 1 × **HWIC-2T** | שער ראשי (HSRP active) |
| כל סניף | `XXX-R-BKP` | Router **1941** + 1 × **HWIC-2T** | שער גיבוי (HSRP standby) |
| כל סניף | `XXX-SW-DIST1` | Switch **2960** (2960-24TT) | מתג הפצה 1, שרת VTP |
| TLV, MR | `XXX-SW-DIST2` | Switch **2960** | מתג הפצה 2 |
| יקנעם | `YOK-MLS-CORE` | Multilayer switch **3560-24PS** | מתג הפצה 2 (וגם ה-root של STP) |
| כל סניף | 4 מתגי גישה (ראו בטבלה למטה) | Switch **2960** | אחד לכל מחלקה |
| כל סניף | `XXX-PC1` … `XXX-PC9` | **PC-PT** | 3 מחשבים בכל מחלקה |
| כל סניף | `XXX-SRV` | **Server-PT** | שרת הסניף |
| יקנעם | `YOK-ASA` | Security → **5506-X** | חומת אש בין יקנעם לאינטרנט |

`XXX` = `TLV`, `YOK` או `MR`.

### 2.2 VLANs וכתובות IP לכל סניף

כל VLAN הוא רשת `/24` (`255.255.255.0`). ב**כל** VLAN הכתובות מחולקות כך:

| כתובת | למי |
|---|---|
| `.1` | שרת הסניף (רק ב-VLAN של SERVERS) |
| `.11` – `.110` | מחשבים (מקבלים אוטומטית מ-DHCP) |
| `.241` – `.246` | כתובות הניהול של המתגים (רק ב-VLAN של MANAGEMENT) |
| `.252` | הכתובת האמיתית של R-MAIN |
| `.253` | הכתובת האמיתית של R-BKP |
| `.254` | **השער הווירטואלי של HSRP**: ה-"Default Gateway" של המחשבים |


**תל אביב (TLV)**: מתגי גישה `TLV-SW-MGMT`, `TLV-SW-SALES`, `TLV-SW-CS`, `TLV-SW-SRV`

| VLAN | שם | רשת | Gateway (HSRP) | MAIN | BKP | מתג גישה |
|---|---|---|---|---|---|---|
| 100 | MANAGEMENT | 192.168.100.0/24 | 192.168.100.254 | .252 | .253 | `TLV-SW-MGMT` |
| 120 | STARLINK-SALES | 192.168.120.0/24 | 192.168.120.254 | .252 | .253 | `TLV-SW-SALES` |
| 140 | CUSTOMER-SERVICE | 192.168.140.0/24 | 192.168.140.254 | .252 | .253 | `TLV-SW-CS` |
| 160 | SERVERS | 192.168.160.0/24 | 192.168.160.254 | .252 | .253 | `TLV-SW-SRV` |

השרת `TLV-SRV` = **192.168.160.1**. כתובות הניהול של המתגים (VLAN 100): DIST1 .241, TLV-SW-DIST2 .242, מתגי הגישה .243–.246 (לפי הסדר שלמעלה).


**יקנעם (YOK)**: מתגי גישה `YOK-SW-MGMT`, `YOK-SW-SOFT`, `YOK-SW-AVIO`, `YOK-SW-SRV`

| VLAN | שם | רשת | Gateway (HSRP) | MAIN | BKP | מתג גישה |
|---|---|---|---|---|---|---|
| 10 | MANAGEMENT | 192.168.10.0/24 | 192.168.10.254 | .252 | .253 | `YOK-SW-MGMT` |
| 11 | SOFTWARE-ENG | 192.168.11.0/24 | 192.168.11.254 | .252 | .253 | `YOK-SW-SOFT` |
| 12 | AVIONICS | 192.168.12.0/24 | 192.168.12.254 | .252 | .253 | `YOK-SW-AVIO` |
| 13 | SERVERS | 192.168.13.0/24 | 192.168.13.254 | .252 | .253 | `YOK-SW-SRV` |

השרת `YOK-SRV` = **192.168.13.1**. כתובות הניהול של המתגים (VLAN 10): DIST1 .241, YOK-MLS-CORE .242, מתגי הגישה .243–.246 (לפי הסדר שלמעלה).


**מצפה רמון (MR)**: מתגי גישה `MR-SW-MGMT`, `MR-SW-GROUND`, `MR-SW-SAT`, `MR-SW-SRV`

| VLAN | שם | רשת | Gateway (HSRP) | MAIN | BKP | מתג גישה |
|---|---|---|---|---|---|---|
| 180 | MANAGEMENT | 192.168.180.0/24 | 192.168.180.254 | .252 | .253 | `MR-SW-MGMT` |
| 190 | GROUND-STATION | 192.168.190.0/24 | 192.168.190.254 | .252 | .253 | `MR-SW-GROUND` |
| 200 | SATELLITE-CTRL | 192.168.200.0/24 | 192.168.200.254 | .252 | .253 | `MR-SW-SAT` |
| 210 | SERVERS | 192.168.210.0/24 | 192.168.210.254 | .252 | .253 | `MR-SW-SRV` |

השרת `MR-SRV` = **192.168.210.1**. כתובות הניהול של המתגים (VLAN 180): DIST1 .241, MR-SW-DIST2 .242, מתגי הגישה .243–.246 (לפי הסדר שלמעלה).


### 2.3 קווי WAN (בין הנתבים)

| קו | רשת | כתובות |
|---|---|---|
| `TLV-R-MAIN s0/0/0` ↔ `TLV-R-EDGE s0/0/0` | 200.1.0.0/24 | MAIN 200.1.0.1, EDGE 200.1.0.2 |
| `TLV-R-BKP s0/0/0` ↔ `TLV-R-EDGE s0/0/1` | 200.2.0.0/24 | BKP 200.2.0.1, EDGE 200.2.0.2 |
| `YOK-R-MAIN s0/0/0` ↔ `YOK-R-EDGE s0/0/0` | 200.5.0.0/24 | MAIN 200.5.0.1, EDGE 200.5.0.2 |
| `YOK-R-BKP s0/0/0` ↔ `YOK-R-EDGE s0/0/1` | 200.6.0.0/24 | BKP 200.6.0.1, EDGE 200.6.0.2 |
| `MR-R-MAIN s0/0/0` ↔ `MR-R-EDGE s0/0/0` | 200.8.0.0/24 | MAIN 200.8.0.1, EDGE 200.8.0.2 |
| `MR-R-BKP s0/0/0` ↔ `MR-R-EDGE s0/0/1` | 200.9.0.0/24 | BKP 200.9.0.1, EDGE 200.9.0.2 |
| `TLV-R-EDGE s0/1/0` ↔ `ISP s0/0/0` | 200.3.0.0/24 | EDGE 200.3.0.1, ISP 200.3.0.2 |
| `YOK-R-EDGE s0/1/0` ↔ `ISP s0/0/1` | 200.4.0.0/24 | EDGE 200.4.0.1, ISP 200.4.0.2 |
| `MR-R-EDGE s0/1/0` ↔ `ISP s0/1/0` | 200.7.0.0/24 | EDGE 200.7.0.1, ISP 200.7.0.2 |
| `ISP g0/0` ↔ `INTERNET-SRV` | 8.8.8.0/24 | ISP 8.8.8.1, שרת 8.8.8.8 |
| `ISP g0/1` ↔ `YOK-ASA g1/1` (outside) | 200.0.0.0/24 | ISP 200.0.0.1, ASA 200.0.0.2 (static NAT web = 200.0.0.10) |
| `YOK-ASA g1/2` (inside) ↔ `YOK-R-MAIN g0/1` | 10.10.10.0/24 | ASA 10.10.10.1, MAIN 10.10.10.2 |

### 2.4 מספרי ניתוב / BGP

| סניף | בתוך הסניף | ה-BGP AS של נתב ה-EDGE |
|---|---|---|
| תל אביב | OSPF process 1, **area 0** | **100** |
| יקנעם | EIGRP **20** | **200** |
| מצפה רמון | OSPF process 1, **area 1** | **300** |
| ISP | – | **400** |

### 2.5 סיסמאות (משתמשים בדיוק באלה)

| מה | ערך |
|---|---|
| enable secret (כל המכשירים) | `spacexEN1` |
| סיסמת console (מתגים, EDGE, ISP) | `spacexCON1` |
| משתמש מקומי (כל הנתבים/המתגים) | `admin` / `spacexADM1` |
| סיסמת VTP | `spacexVTP` |
| מפתח RADIUS (נתבים ↔ שרת) | `spacexRAD` |
| משתמש RADIUS על השרתים (בשביל SSH) | `netadmin` / `spacexAAA1` |
| מפתח NTP (מספר 1) | `spacexNTP` |
| סיסמת משתמשי הדואר | `spacexMAIL1` |

> בחברה אמיתית אף פעם לא כותבים סיסמאות בקובץ README. כאן זו מעבדה, והבוחן צריך אותן.

---

## 3. שלב A: מציבים את 60 המכשירים, אחד אחד

### A0. יוצרים את הקובץ

1. פותחים את **Cisco Packet Tracer**. אם הוא מבקש להתחבר, משתמשים בחשבון ה-Netacad (או *Guest*).
2. רואים את **אזור העבודה** (workspace) הלבן והריק:

   ![אזור עבודה ריק](images/01-empty-workspace.png)

3. לוחצים `Ctrl + S`. בחלון **Save File** בוחרים את תיקיית המסמכים, מקלידים `SpaceX-Amir` כשם הקובץ, ולוחצים `Save`.

   ![שמירה](images/30-save-dialog.png)

### A1. לומדים את התנועות פעם אחת (עם תמונות)

**איך שמים נתב 1941 על המסך:** לוח הכלים בפינה השמאלית התחתונה → **[1] Network Devices** (שורה עליונה, אייקון ראשון) → **[2] Routers** (שורה תחתונה, אייקון ראשון) → **[3] 1941** → לוחצים פעם אחת באזור הלבן.

![לוח הנתבים](images/02-routers-palette-1941.png)

![נתב שהוצב](images/03-router-placed.png)

**איך מוסיפים את הכרטיס הטורי HWIC-2T** (לנתבים אין פורטים טוריים עד שמוסיפים את הכרטיס הזה):

1. לוחצים על הנתב → נפתחת הלשונית **Physical**.
2. **[1]** לוחצים על **מתג ההפעלה** הקטן → הנתב **נכבה** (הנורה הירוקה נכבית). *למה? אי אפשר להכניס כרטיס לנתב פועל, בדיוק כמו בנתב אמיתי.*
3. **[2]** ברשימה **MODULES** מוצאים את `HWIC-2T`.
4. **גוררים** את `HWIC-2T` אל **החריץ הריק הימני [3]** (זה שליד פורטי הרשת). זה **slot 0** → פורטים `Serial0/0/0` ו-`Serial0/0/1`.
5. אם המדריך אומר **2 כרטיסים**: גוררים `HWIC-2T` שני אל **החריץ הריק השמאלי [4]** (slot 1 → פורטים `Serial0/1/0` ו-`Serial0/1/1`).
6. לוחצים שוב על מתג ההפעלה → **ON**. מחכים כ-30 שניות עד שהוא עולה.

![הלשונית Physical](images/04-physical-tab-hwic2t.png)

כך נראה כרטיס בחריץ **השמאלי** (slot 1):

![כרטיס ב-slot 1](images/05-hwic2t-installed.png)

נתב עם הכרטיס בחריץ **הימני** (slot 0), וזה מה ש-MAIN ו-BKP צריכים:

![כרטיס ב-slot 0](images/16-router-slots-built.png)

> ⚠️ **בודקים את החריץ!** לוחצים על הלשונית **Config**: תחת INTERFACE חייבים לראות `Serial0/0/0`. אם רואים רק `Serial0/1/0`, הכרטיס בחריץ הלא נכון: מכבים, גוררים את הכרטיס חזרה לרשימת MODULES, ומכניסים אותו לחריץ הנכון.

**איך משנים שם של מכשיר:** לוחצים עליו → הלשונית **Config** → **Display Name** → מוחקים את השם הישן → מקלידים את השם החדש → `Enter` → סוגרים את החלון.

![הלשונית Config](images/07-config-tab.png)

**איפה שאר המכשירים?**

| מכשיר | הדרך בלוח הכלים |
|---|---|
| מתג 2960 | Network Devices → **Switches** (אייקון 2, שורה תחתונה) → `2960` |
| מתג שכבה 3 3560 | Network Devices → Switches → `3560 24PS` |
| ASA 5506-X | Network Devices → **Security** (אייקון אדום, שורה תחתונה) → `5506` |
| מחשב (PC) | **End Devices** (אייקון 2, שורה עליונה) → `PC` |
| שרת | End Devices → `Server` |

![מתגים](images/11-switches-palette.png)

![Security](images/12-security-palette.png)

![End Devices](images/13-end-devices-palette.png)

### A2. עכשיו מציבים כל מכשיר

מסדרים אותם כמו בתמונה למעלה: **ה-ISP למעלה באמצע, תל אביב משמאל, יקנעם באמצע, מצפה רמון מימין**; בתוך כל סניף מלמעלה למטה: EDGE → MAIN, BKP → DIST1, DIST2 → 4 מתגי המחלקות → מחשבים/שרת.

כך סניף אחד צריך להיראות כשמסיימים אותו (תל אביב):

![סניף תל אביב](images/21-branch-closeup-tlv.png)

> 💡 **מחשבים מהר יותר:** אחרי המחשב הראשון, לוחצים עליו, `Ctrl + C`, ואז `Ctrl + V` → מופיע עותק. משנים לו את השם.


#### ISP ואינטרנט

1. **`ISP`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (למעלה באמצע) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** **וגם** `HWIC-2T` נוסף לחריץ **השמאלי** → מדליקים → **Config** → Display Name `ISP`.
2. **`INTERNET-SRV`**: End Devices → `Server` → לוחצים על אזור העבודה (למעלה, מימין ל-ISP) → **Config** → Display Name `INTERNET-SRV`.

#### תל אביב

3. **`TLV-R-EDGE`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (תל אביב, בראש הסניף) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** **וגם** `HWIC-2T` נוסף לחריץ **השמאלי** → מדליקים → **Config** → Display Name `TLV-R-EDGE`.
4. **`TLV-R-MAIN`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (תל אביב, מתחת ל-EDGE משמאל) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** → מדליקים → **Config** → Display Name `TLV-R-MAIN`.
5. **`TLV-R-BKP`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (תל אביב, מתחת ל-EDGE מימין) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** → מדליקים → **Config** → Display Name `TLV-R-BKP`.
6. **`TLV-SW-DIST1`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (תל אביב, מתחת ל-MAIN) → **Config** → Display Name `TLV-SW-DIST1`.
7. **`TLV-SW-DIST2`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (תל אביב, מתחת ל-BKP) → **Config** → Display Name `TLV-SW-DIST2`.
8. **`TLV-SW-MGMT`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (תל אביב, שורת מתגי המחלקות (1 מתוך 4 משמאל)) → **Config** → Display Name `TLV-SW-MGMT`.
9. **`TLV-SW-SALES`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (תל אביב, שורת מתגי המחלקות (2 מתוך 4 משמאל)) → **Config** → Display Name `TLV-SW-SALES`.
10. **`TLV-SW-CS`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (תל אביב, שורת מתגי המחלקות (3 מתוך 4 משמאל)) → **Config** → Display Name `TLV-SW-CS`.
11. **`TLV-SW-SRV`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (תל אביב, שורת מתגי המחלקות (4 מתוך 4 משמאל)) → **Config** → Display Name `TLV-SW-SRV`.
12. **`TLV-PC1`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-MGMT) → **Config** → Display Name `TLV-PC1`.
13. **`TLV-PC2`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-MGMT) → **Config** → Display Name `TLV-PC2`.
14. **`TLV-PC3`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-MGMT) → **Config** → Display Name `TLV-PC3`.
15. **`TLV-PC4`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-SALES) → **Config** → Display Name `TLV-PC4`.
16. **`TLV-PC5`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-SALES) → **Config** → Display Name `TLV-PC5`.
17. **`TLV-PC6`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-SALES) → **Config** → Display Name `TLV-PC6`.
18. **`TLV-PC7`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-CS) → **Config** → Display Name `TLV-PC7`.
19. **`TLV-PC8`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-CS) → **Config** → Display Name `TLV-PC8`.
20. **`TLV-PC9`**: End Devices → `PC` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-CS) → **Config** → Display Name `TLV-PC9`.
21. **`TLV-SRV`**: End Devices → `Server` → לוחצים על אזור העבודה (תל אביב, מתחת ל-TLV-SW-SRV) → **Config** → Display Name `TLV-SRV`.

#### יקנעם

22. **`YOK-R-EDGE`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (יקנעם, בראש הסניף) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** **וגם** `HWIC-2T` נוסף לחריץ **השמאלי** → מדליקים → **Config** → Display Name `YOK-R-EDGE`.
23. **`YOK-R-MAIN`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (יקנעם, מתחת ל-EDGE משמאל) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** → מדליקים → **Config** → Display Name `YOK-R-MAIN`.
24. **`YOK-R-BKP`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (יקנעם, מתחת ל-EDGE מימין) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** → מדליקים → **Config** → Display Name `YOK-R-BKP`.
25. **`YOK-SW-DIST1`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (יקנעם, מתחת ל-MAIN) → **Config** → Display Name `YOK-SW-DIST1`.
26. **`YOK-MLS-CORE`**: Network Devices → Switches → `3560 24PS` → לוחצים על אזור העבודה (יקנעם, מתחת ל-BKP) → **Config** → Display Name `YOK-MLS-CORE`.
27. **`YOK-SW-MGMT`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (יקנעם, שורת מתגי המחלקות (1 מתוך 4 משמאל)) → **Config** → Display Name `YOK-SW-MGMT`.
28. **`YOK-SW-SOFT`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (יקנעם, שורת מתגי המחלקות (2 מתוך 4 משמאל)) → **Config** → Display Name `YOK-SW-SOFT`.
29. **`YOK-SW-AVIO`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (יקנעם, שורת מתגי המחלקות (3 מתוך 4 משמאל)) → **Config** → Display Name `YOK-SW-AVIO`.
30. **`YOK-SW-SRV`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (יקנעם, שורת מתגי המחלקות (4 מתוך 4 משמאל)) → **Config** → Display Name `YOK-SW-SRV`.
31. **`YOK-PC1`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-MGMT) → **Config** → Display Name `YOK-PC1`.
32. **`YOK-PC2`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-MGMT) → **Config** → Display Name `YOK-PC2`.
33. **`YOK-PC3`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-MGMT) → **Config** → Display Name `YOK-PC3`.
34. **`YOK-PC4`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-SOFT) → **Config** → Display Name `YOK-PC4`.
35. **`YOK-PC5`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-SOFT) → **Config** → Display Name `YOK-PC5`.
36. **`YOK-PC6`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-SOFT) → **Config** → Display Name `YOK-PC6`.
37. **`YOK-PC7`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-AVIO) → **Config** → Display Name `YOK-PC7`.
38. **`YOK-PC8`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-AVIO) → **Config** → Display Name `YOK-PC8`.
39. **`YOK-PC9`**: End Devices → `PC` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-AVIO) → **Config** → Display Name `YOK-PC9`.
40. **`YOK-SRV`**: End Devices → `Server` → לוחצים על אזור העבודה (יקנעם, מתחת ל-YOK-SW-SRV) → **Config** → Display Name `YOK-SRV`.
41. **`YOK-ASA`**: Network Devices → Security → `5506` → לוחצים על אזור העבודה (יקנעם, משמאל ל-YOK-R-EDGE, בין ה-ISP ל-YOK-R-MAIN) → **Config** → Display Name `YOK-ASA`.

#### מצפה רמון

42. **`MR-R-EDGE`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (מצפה רמון, בראש הסניף) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** **וגם** `HWIC-2T` נוסף לחריץ **השמאלי** → מדליקים → **Config** → Display Name `MR-R-EDGE`.
43. **`MR-R-MAIN`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-EDGE משמאל) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** → מדליקים → **Config** → Display Name `MR-R-MAIN`.
44. **`MR-R-BKP`**: Network Devices → Routers → `1941` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-EDGE מימין) → פותחים אותו → **Physical**: מכבים → גוררים `HWIC-2T` לחריץ **הימני** → מדליקים → **Config** → Display Name `MR-R-BKP`.
45. **`MR-SW-DIST1`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MAIN) → **Config** → Display Name `MR-SW-DIST1`.
46. **`MR-SW-DIST2`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-BKP) → **Config** → Display Name `MR-SW-DIST2`.
47. **`MR-SW-MGMT`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (מצפה רמון, שורת מתגי המחלקות (1 מתוך 4 משמאל)) → **Config** → Display Name `MR-SW-MGMT`.
48. **`MR-SW-GROUND`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (מצפה רמון, שורת מתגי המחלקות (2 מתוך 4 משמאל)) → **Config** → Display Name `MR-SW-GROUND`.
49. **`MR-SW-SAT`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (מצפה רמון, שורת מתגי המחלקות (3 מתוך 4 משמאל)) → **Config** → Display Name `MR-SW-SAT`.
50. **`MR-SW-SRV`**: Network Devices → Switches → `2960` → לוחצים על אזור העבודה (מצפה רמון, שורת מתגי המחלקות (4 מתוך 4 משמאל)) → **Config** → Display Name `MR-SW-SRV`.
51. **`MR-PC1`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-MGMT) → **Config** → Display Name `MR-PC1`.
52. **`MR-PC2`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-MGMT) → **Config** → Display Name `MR-PC2`.
53. **`MR-PC3`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-MGMT) → **Config** → Display Name `MR-PC3`.
54. **`MR-PC4`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-GROUND) → **Config** → Display Name `MR-PC4`.
55. **`MR-PC5`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-GROUND) → **Config** → Display Name `MR-PC5`.
56. **`MR-PC6`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-GROUND) → **Config** → Display Name `MR-PC6`.
57. **`MR-PC7`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-SAT) → **Config** → Display Name `MR-PC7`.
58. **`MR-PC8`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-SAT) → **Config** → Display Name `MR-PC8`.
59. **`MR-PC9`**: End Devices → `PC` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-SAT) → **Config** → Display Name `MR-PC9`.
60. **`MR-SRV`**: End Devices → `Server` → לוחצים על אזור העבודה (מצפה רמון, מתחת ל-MR-SW-SRV) → **Config** → Display Name `MR-SRV`.

✅ **בדיקה A:** סופרים את המכשירים: 10 נתבים, 1 ASA, 17 מתגי 2960, 1 מתג 3560, 4 שרתים, 27 מחשבים = **60**. כל שם נכון. `Ctrl + S`.

---

## 4. שלב B: מחברים את 75 הכבלים, אחד אחד

### B0. איזה כבל ולמה

| חיבור | כבל | למה |
|---|---|---|
| מחשב/שרת ↔ מתג, נתב ↔ מתג | **Copper Straight-Through** (שחור, קו רציף) | סוגים שונים של מכשירים: החוטים עוברים ישר |
| מתג ↔ מתג, נתב ↔ ASA, נתב ↔ שרת | **Copper Cross-Over** (שחור, מקווקו) | אותו סוג של מכשירים: חוטי השליחה/הקבלה חייבים להצטלב |
| נתב ↔ נתב דרך ה-WAN | **Serial DCE** (אדום, עם שעון) | קווי WAN טוריים; צד ה-DCE נותן את השעון |

### B1. איך מחברים כבל אחד

1. לוחצים על **[1] Connections** (ברק כתום, בפינה השמאלית התחתונה).
2. לוחצים על סוג הכבל: **[2]** Copper Straight-Through, **[3]** Copper Cross-Over, **[4]** Serial DCE.

   ![Connections](images/14-connections-palette.png)

3. לוחצים על **המכשיר הראשון** → נפתחת רשימת הפורטים שלו → לוחצים על הפורט שכתוב בשלב.

   ![פורטים](images/15-cable-port-menu.png)

4. לוחצים על **המכשיר השני** → לוחצים על הפורט שלו. סיימנו. (לכבל הבא בוחרים שוב את סוג הכבל.)

**למה הנקודות כתומות / אדומות / ירוקות?**

* **כתום** = הפורט עולה (Spanning Tree בודק אם יש לולאות). אחרי כ-30 שניות רובן הופכות ל**ירוקות**.
* נקודה כתומה ש**נשארת כתומה** על חיבור uplink של מתג מחלקה = STP **חסם** אותה כדי למנוע לולאה. זה נכון!
* **אדום** על כבל טורי = הפורט של הנתב עדיין כבוי. הוא יהפוך לירוק אחרי שמגדירים `no shutdown` בשלב D.
* **אדום** על פורט Ethernet של נתב = אותה סיבה (פורטי נתב כבויים עד `no shutdown`).

> 💡 מפעילים את שמות הפורטים: `Options` → `Preferences` → מסמנים **Always Show Port Labels in Logical Workspace**.

### כבלים: תל אביב

1. **Copper Cross-Over**: לוחצים על `TLV-SW-MGMT` → פורט `GigabitEthernet0/1` → לוחצים על `TLV-SW-DIST1` → פורט `FastEthernet0/1`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל TLV-SW-DIST1).*
2. **Copper Cross-Over**: לוחצים על `TLV-SW-MGMT` → פורט `GigabitEthernet0/2` → לוחצים על `TLV-SW-DIST2` → פורט `FastEthernet0/1`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל TLV-SW-DIST2).*
3. **Copper Straight-Through**: לוחצים על `TLV-SW-MGMT` → פורט `FastEthernet0/1` → לוחצים על `TLV-PC1` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
4. **Copper Straight-Through**: לוחצים על `TLV-SW-MGMT` → פורט `FastEthernet0/2` → לוחצים על `TLV-PC2` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
5. **Copper Straight-Through**: לוחצים על `TLV-SW-MGMT` → פורט `FastEthernet0/3` → לוחצים על `TLV-PC3` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
6. **Copper Cross-Over**: לוחצים על `TLV-SW-SALES` → פורט `GigabitEthernet0/1` → לוחצים על `TLV-SW-DIST1` → פורט `FastEthernet0/2`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל TLV-SW-DIST1).*
7. **Copper Cross-Over**: לוחצים על `TLV-SW-SALES` → פורט `GigabitEthernet0/2` → לוחצים על `TLV-SW-DIST2` → פורט `FastEthernet0/2`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל TLV-SW-DIST2).*
8. **Copper Straight-Through**: לוחצים על `TLV-SW-SALES` → פורט `FastEthernet0/1` → לוחצים על `TLV-PC4` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
9. **Copper Straight-Through**: לוחצים על `TLV-SW-SALES` → פורט `FastEthernet0/2` → לוחצים על `TLV-PC5` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
10. **Copper Straight-Through**: לוחצים על `TLV-SW-SALES` → פורט `FastEthernet0/3` → לוחצים על `TLV-PC6` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
11. **Copper Cross-Over**: לוחצים על `TLV-SW-CS` → פורט `GigabitEthernet0/1` → לוחצים על `TLV-SW-DIST1` → פורט `FastEthernet0/3`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל TLV-SW-DIST1).*
12. **Copper Cross-Over**: לוחצים על `TLV-SW-CS` → פורט `GigabitEthernet0/2` → לוחצים על `TLV-SW-DIST2` → פורט `FastEthernet0/3`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל TLV-SW-DIST2).*
13. **Copper Straight-Through**: לוחצים על `TLV-SW-CS` → פורט `FastEthernet0/1` → לוחצים על `TLV-PC7` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
14. **Copper Straight-Through**: לוחצים על `TLV-SW-CS` → פורט `FastEthernet0/2` → לוחצים על `TLV-PC8` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
15. **Copper Straight-Through**: לוחצים על `TLV-SW-CS` → פורט `FastEthernet0/3` → לוחצים על `TLV-PC9` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
16. **Copper Cross-Over**: לוחצים על `TLV-SW-SRV` → פורט `GigabitEthernet0/1` → לוחצים על `TLV-SW-DIST1` → פורט `FastEthernet0/4`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל TLV-SW-DIST1).*
17. **Copper Cross-Over**: לוחצים על `TLV-SW-SRV` → פורט `GigabitEthernet0/2` → לוחצים על `TLV-SW-DIST2` → פורט `FastEthernet0/4`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל TLV-SW-DIST2).*
18. **Copper Straight-Through**: לוחצים על `TLV-SW-SRV` → פורט `FastEthernet0/1` → לוחצים על `TLV-SRV` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
19. **Copper Cross-Over**: לוחצים על `TLV-SW-DIST1` → פורט `FastEthernet0/24` → לוחצים על `TLV-SW-DIST2` → פורט `FastEthernet0/24`.  
   *למה: מתג ↔ מתג = cross-over (הקישור בין שני מתגי ההפצה).*
20. **Copper Straight-Through**: לוחצים על `TLV-SW-DIST1` → פורט `GigabitEthernet0/1` → לוחצים על `TLV-R-MAIN` → פורט `GigabitEthernet0/0`.  
   *למה: נתב ↔ מתג = straight-through (הפורט של הנתב שנושא את כל ה-VLANs).*
21. **Copper Straight-Through**: לוחצים על `TLV-SW-DIST2` → פורט `GigabitEthernet0/1` → לוחצים על `TLV-R-BKP` → פורט `GigabitEthernet0/0`.  
   *למה: נתב ↔ מתג = straight-through (הפורט של הנתב שנושא את כל ה-VLANs).*
22. **Serial DCE**: לוחצים על `TLV-R-EDGE` → פורט `Serial0/0/0` → לוחצים על `TLV-R-MAIN` → פורט `Serial0/0/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*
23. **Serial DCE**: לוחצים על `TLV-R-EDGE` → פורט `Serial0/0/1` → לוחצים על `TLV-R-BKP` → פורט `Serial0/0/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*

### כבלים: יקנעם

24. **Copper Cross-Over**: לוחצים על `YOK-SW-MGMT` → פורט `GigabitEthernet0/1` → לוחצים על `YOK-SW-DIST1` → פורט `FastEthernet0/1`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל YOK-SW-DIST1).*
25. **Copper Cross-Over**: לוחצים על `YOK-SW-MGMT` → פורט `GigabitEthernet0/2` → לוחצים על `YOK-MLS-CORE` → פורט `FastEthernet0/1`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל YOK-MLS-CORE).*
26. **Copper Straight-Through**: לוחצים על `YOK-SW-MGMT` → פורט `FastEthernet0/1` → לוחצים על `YOK-PC1` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
27. **Copper Straight-Through**: לוחצים על `YOK-SW-MGMT` → פורט `FastEthernet0/2` → לוחצים על `YOK-PC2` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
28. **Copper Straight-Through**: לוחצים על `YOK-SW-MGMT` → פורט `FastEthernet0/3` → לוחצים על `YOK-PC3` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
29. **Copper Cross-Over**: לוחצים על `YOK-SW-SOFT` → פורט `GigabitEthernet0/1` → לוחצים על `YOK-SW-DIST1` → פורט `FastEthernet0/2`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל YOK-SW-DIST1).*
30. **Copper Cross-Over**: לוחצים על `YOK-SW-SOFT` → פורט `GigabitEthernet0/2` → לוחצים על `YOK-MLS-CORE` → פורט `FastEthernet0/2`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל YOK-MLS-CORE).*
31. **Copper Straight-Through**: לוחצים על `YOK-SW-SOFT` → פורט `FastEthernet0/1` → לוחצים על `YOK-PC4` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
32. **Copper Straight-Through**: לוחצים על `YOK-SW-SOFT` → פורט `FastEthernet0/2` → לוחצים על `YOK-PC5` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
33. **Copper Straight-Through**: לוחצים על `YOK-SW-SOFT` → פורט `FastEthernet0/3` → לוחצים על `YOK-PC6` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
34. **Copper Cross-Over**: לוחצים על `YOK-SW-AVIO` → פורט `GigabitEthernet0/1` → לוחצים על `YOK-SW-DIST1` → פורט `FastEthernet0/3`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל YOK-SW-DIST1).*
35. **Copper Cross-Over**: לוחצים על `YOK-SW-AVIO` → פורט `GigabitEthernet0/2` → לוחצים על `YOK-MLS-CORE` → פורט `FastEthernet0/3`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל YOK-MLS-CORE).*
36. **Copper Straight-Through**: לוחצים על `YOK-SW-AVIO` → פורט `FastEthernet0/1` → לוחצים על `YOK-PC7` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
37. **Copper Straight-Through**: לוחצים על `YOK-SW-AVIO` → פורט `FastEthernet0/2` → לוחצים על `YOK-PC8` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
38. **Copper Straight-Through**: לוחצים על `YOK-SW-AVIO` → פורט `FastEthernet0/3` → לוחצים על `YOK-PC9` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
39. **Copper Cross-Over**: לוחצים על `YOK-SW-SRV` → פורט `GigabitEthernet0/1` → לוחצים על `YOK-SW-DIST1` → פורט `FastEthernet0/4`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל YOK-SW-DIST1).*
40. **Copper Cross-Over**: לוחצים על `YOK-SW-SRV` → פורט `GigabitEthernet0/2` → לוחצים על `YOK-MLS-CORE` → פורט `FastEthernet0/4`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל YOK-MLS-CORE).*
41. **Copper Straight-Through**: לוחצים על `YOK-SW-SRV` → פורט `FastEthernet0/1` → לוחצים על `YOK-SRV` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
42. **Copper Cross-Over**: לוחצים על `YOK-SW-DIST1` → פורט `FastEthernet0/24` → לוחצים על `YOK-MLS-CORE` → פורט `FastEthernet0/24`.  
   *למה: מתג ↔ מתג = cross-over (הקישור בין שני מתגי ההפצה).*
43. **Copper Straight-Through**: לוחצים על `YOK-SW-DIST1` → פורט `GigabitEthernet0/1` → לוחצים על `YOK-R-MAIN` → פורט `GigabitEthernet0/0`.  
   *למה: נתב ↔ מתג = straight-through (הפורט של הנתב שנושא את כל ה-VLANs).*
44. **Copper Straight-Through**: לוחצים על `YOK-MLS-CORE` → פורט `GigabitEthernet0/1` → לוחצים על `YOK-R-BKP` → פורט `GigabitEthernet0/0`.  
   *למה: נתב ↔ מתג = straight-through (הפורט של הנתב שנושא את כל ה-VLANs).*
45. **Serial DCE**: לוחצים על `YOK-R-EDGE` → פורט `Serial0/0/0` → לוחצים על `YOK-R-MAIN` → פורט `Serial0/0/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*
46. **Serial DCE**: לוחצים על `YOK-R-EDGE` → פורט `Serial0/0/1` → לוחצים על `YOK-R-BKP` → פורט `Serial0/0/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*

### כבלים: מצפה רמון

47. **Copper Cross-Over**: לוחצים על `MR-SW-MGMT` → פורט `GigabitEthernet0/1` → לוחצים על `MR-SW-DIST1` → פורט `FastEthernet0/1`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל MR-SW-DIST1).*
48. **Copper Cross-Over**: לוחצים על `MR-SW-MGMT` → פורט `GigabitEthernet0/2` → לוחצים על `MR-SW-DIST2` → פורט `FastEthernet0/1`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל MR-SW-DIST2).*
49. **Copper Straight-Through**: לוחצים על `MR-SW-MGMT` → פורט `FastEthernet0/1` → לוחצים על `MR-PC1` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
50. **Copper Straight-Through**: לוחצים על `MR-SW-MGMT` → פורט `FastEthernet0/2` → לוחצים על `MR-PC2` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
51. **Copper Straight-Through**: לוחצים על `MR-SW-MGMT` → פורט `FastEthernet0/3` → לוחצים על `MR-PC3` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
52. **Copper Cross-Over**: לוחצים על `MR-SW-GROUND` → פורט `GigabitEthernet0/1` → לוחצים על `MR-SW-DIST1` → פורט `FastEthernet0/2`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל MR-SW-DIST1).*
53. **Copper Cross-Over**: לוחצים על `MR-SW-GROUND` → פורט `GigabitEthernet0/2` → לוחצים על `MR-SW-DIST2` → פורט `FastEthernet0/2`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל MR-SW-DIST2).*
54. **Copper Straight-Through**: לוחצים על `MR-SW-GROUND` → פורט `FastEthernet0/1` → לוחצים על `MR-PC4` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
55. **Copper Straight-Through**: לוחצים על `MR-SW-GROUND` → פורט `FastEthernet0/2` → לוחצים על `MR-PC5` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
56. **Copper Straight-Through**: לוחצים על `MR-SW-GROUND` → פורט `FastEthernet0/3` → לוחצים על `MR-PC6` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
57. **Copper Cross-Over**: לוחצים על `MR-SW-SAT` → פורט `GigabitEthernet0/1` → לוחצים על `MR-SW-DIST1` → פורט `FastEthernet0/3`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל MR-SW-DIST1).*
58. **Copper Cross-Over**: לוחצים על `MR-SW-SAT` → פורט `GigabitEthernet0/2` → לוחצים על `MR-SW-DIST2` → פורט `FastEthernet0/3`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל MR-SW-DIST2).*
59. **Copper Straight-Through**: לוחצים על `MR-SW-SAT` → פורט `FastEthernet0/1` → לוחצים על `MR-PC7` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
60. **Copper Straight-Through**: לוחצים על `MR-SW-SAT` → פורט `FastEthernet0/2` → לוחצים על `MR-PC8` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
61. **Copper Straight-Through**: לוחצים על `MR-SW-SAT` → פורט `FastEthernet0/3` → לוחצים על `MR-PC9` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
62. **Copper Cross-Over**: לוחצים על `MR-SW-SRV` → פורט `GigabitEthernet0/1` → לוחצים על `MR-SW-DIST1` → פורט `FastEthernet0/4`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל MR-SW-DIST1).*
63. **Copper Cross-Over**: לוחצים על `MR-SW-SRV` → פורט `GigabitEthernet0/2` → לוחצים על `MR-SW-DIST2` → פורט `FastEthernet0/4`.  
   *למה: מתג ↔ מתג = cross-over (חיבור ה-uplink של מתג המחלקה אל MR-SW-DIST2).*
64. **Copper Straight-Through**: לוחצים על `MR-SW-SRV` → פורט `FastEthernet0/1` → לוחצים על `MR-SRV` → פורט `FastEthernet0`.  
   *למה: מכשיר קצה ↔ מתג = straight-through.*
65. **Copper Cross-Over**: לוחצים על `MR-SW-DIST1` → פורט `FastEthernet0/24` → לוחצים על `MR-SW-DIST2` → פורט `FastEthernet0/24`.  
   *למה: מתג ↔ מתג = cross-over (הקישור בין שני מתגי ההפצה).*
66. **Copper Straight-Through**: לוחצים על `MR-SW-DIST1` → פורט `GigabitEthernet0/1` → לוחצים על `MR-R-MAIN` → פורט `GigabitEthernet0/0`.  
   *למה: נתב ↔ מתג = straight-through (הפורט של הנתב שנושא את כל ה-VLANs).*
67. **Copper Straight-Through**: לוחצים על `MR-SW-DIST2` → פורט `GigabitEthernet0/1` → לוחצים על `MR-R-BKP` → פורט `GigabitEthernet0/0`.  
   *למה: נתב ↔ מתג = straight-through (הפורט של הנתב שנושא את כל ה-VLANs).*
68. **Serial DCE**: לוחצים על `MR-R-EDGE` → פורט `Serial0/0/0` → לוחצים על `MR-R-MAIN` → פורט `Serial0/0/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*
69. **Serial DCE**: לוחצים על `MR-R-EDGE` → פורט `Serial0/0/1` → לוחצים על `MR-R-BKP` → פורט `Serial0/0/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*

### כבלים: ISP, אינטרנט ו-ASA

70. **Serial DCE**: לוחצים על `ISP` → פורט `Serial0/0/0` → לוחצים על `TLV-R-EDGE` → פורט `Serial0/1/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*
71. **Serial DCE**: לוחצים על `ISP` → פורט `Serial0/0/1` → לוחצים על `YOK-R-EDGE` → פורט `Serial0/1/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*
72. **Serial DCE**: לוחצים על `ISP` → פורט `Serial0/1/0` → לוחצים על `MR-R-EDGE` → פורט `Serial0/1/0`.  
   *למה: קו WAN טורי; המכשיר הראשון מקבל את צד ה-DCE (השעון).*
73. **Copper Cross-Over**: לוחצים על `ISP` → פורט `GigabitEthernet0/0` → לוחצים על `INTERNET-SRV` → פורט `FastEthernet0`.  
   *למה: נתב ↔ שרת = cross-over.*
74. **Copper Cross-Over**: לוחצים על `ISP` → פורט `GigabitEthernet0/1` → לוחצים על `YOK-ASA` → פורט `GigabitEthernet1/1`.  
   *למה: נתב ↔ ASA = cross-over.*
75. **Copper Cross-Over**: לוחצים על `YOK-ASA` → פורט `GigabitEthernet1/2` → לוחצים על `YOK-R-MAIN` → פורט `GigabitEthernet0/1`.  
   *למה: נתב ↔ ASA = cross-over.*

✅ **בדיקה B:** 75 כבלים. מעבירים את העכבר מעל מתג: כל פורט ברשימה מתאים לשלבים. `Ctrl + S`.

---

## 5. שלב C: איך מקלידים פקודות (יסודות ה-CLI)

לוחצים על נתב או מתג → הלשונית **CLI**. בפעם הראשונה רואים:

![הדיאלוג הראשוני](images/08-cli-initial-dialog.png)

מקלידים `no` ולוחצים `Enter`, ואז לוחצים שוב `Enter`. מקבלים את ה-prompt `Router>`.

### המצבים (חשוב מאוד!)

| Prompt | מצב | איך מגיעים אליו | מה אפשר לעשות |
|---|---|---|---|
| `Router>` | מצב משתמש (user mode) | בהתחלה | כמעט כלום |
| `Router#` | מצב מורשה ("enable") | מקלידים `enable` | פקודות `show`, שמירה |
| `Router(config)#` | הגדרות כלליות (global configuration) | מקלידים `configure terminal` | שינוי הגדרות |
| `Router(config-if)#` | הגדרות ממשק (interface configuration) | מקלידים `interface g0/0` | הגדרות של פורט אחד |
| כל `(config…)` | רמה אחת אחורה | `exit` | |
| כל מצב | חזרה ל-`#` | `end` | |

![מקלידים ב-CLI](images/09-cli-typing.png)

**כללים:**
* `Tab` משלים פקודה (`conf` + `Tab` → `configure`).
* `?` מראה מה אפשר להקליד אחר כך.
* פקודה שגויה מציגה `% Invalid input detected`. פשוט מקלידים אותה שוב נכון.
* כדי **למחוק** פקודה, מקלידים את אותה פקודה עם `no` לפניה (לדוגמה: `no ip address`).
* `write memory` **שומר** את התצורה בתוך המכשיר. **תמיד עושים את זה בסוף!**
  (`Ctrl + S` שומר את קובץ ה-pkt; `write memory` שומר את התצורה של המכשיר. צריך את שניהם.)
* שמות קצרים: `g0/0` = `GigabitEthernet0/0`, `fa0/1` = `FastEthernet0/1`, `s0/0/0` = `Serial0/0/0`.

כל בלוק תצורה במדריך הזה מתחיל ב-`enable` + `configure terminal` ומסתיים ב-`end` + `write memory`.
אפשר להדביק את כל הבלוק בבת אחת.

**הודעות רגילות שהן לא שגיאות:**

| מה רואים | המשמעות |
|---|---|
| `%LINK-5-CHANGED: Interface …, changed state to up` | פורט עלה. מצוין! |
| `% Generating 1024 bit RSA keys …` | נוצרים מפתחות ה-SSH. מצוין |
| `%HSRP-6-STATECHANGE: … Standby -> Active` | HSRP בחר את הנתב הפעיל שלו. מצוין |
| `%OSPF-5-ADJCHG … from LOADING to FULL` / `%DUAL-5-NBRCHANGE … is up` / `%BGP-5-ADJCHANGE … Up` | נתבים הפכו לשכנים. מצוין |
| `% Access VLAN does not exist. Creating vlan …` (על לקוחות VTP) | ה-VLAN עוד לא נלמד. זה בסדר, VTP מביא אותו רגע אחר כך |
| `Building configuration... [OK]` | `write memory` נשמר. מצוין |

**שגיאות אמיתיות:** `% Invalid input detected at '^' marker` (שגיאת הקלדה: מקלידים את השורה מחדש), `% Incomplete command` (משהו חסר). בודקים איזו שורה גרמה לזה, מתקנים וממשיכים. כדי להסיר שורה שגויה, מקלידים אותה שוב עם `no ` לפניה.

---

## 6. שלב D: מגדירים את מכשירי הרשת, אחד אחד

**הסדר חשוב** (כל מכשיר צריך את אלה שלפניו):

1. בכל סניף: **קודם DIST1** (הוא יוצר את ה-VLANs), אחר כך DIST2/MLS, ואז 4 מתגי המחלקות.
2. MAIN ו-BKP של כל סניף.
3. 3 נתבי ה-EDGE וה-ISP.
4. ה-ASA.

**בכל מכשיר עושים את אותן 5 פעולות:**

1. לוחצים על המכשיר → לוחצים על הלשונית **CLI** (בראש החלון) → לוחצים בתוך האזור השחור.
2. מגיעים ל-prompt `>` (המדריך מסביר איך).
3. מקלידים `enable` → `Enter`, ואז `configure terminal` → `Enter`. ה-prompt מסתיים ב-`(config)#`.
4. מקלידים/מדביקים כל קבוצת פקודות שלמטה, **לפי הסדר**. קודם קוראים את ה*למה*. פותחים את **"Explain every line"** (הסבר לכל שורה) כדי לראות מה כל שורה עושה.
5. בסוף מקלידים `end` → `Enter`, ואז `write memory` → `Enter` (חייבים לראות `[OK]`). עושים את בדיקת ה-✅. `Ctrl + S`.

### מתגי תל אביב

#### מכשיר 1 מתוך 29: `TLV-SW-DIST1` (מתג 2960)

**מה זה:** מתג ההפצה של תל אביב: trunks לכל מתגי המחלקות ול-R-MAIN.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `FastEthernet0/1` → `TLV-SW-MGMT` `GigabitEthernet0/1`
* `FastEthernet0/2` → `TLV-SW-SALES` `GigabitEthernet0/1`
* `FastEthernet0/3` → `TLV-SW-CS` `GigabitEthernet0/1`
* `FastEthernet0/4` → `TLV-SW-SRV` `GigabitEthernet0/1`
* `FastEthernet0/24` → `TLV-SW-DIST2` `FastEthernet0/24`
* `GigabitEthernet0/1` → `TLV-R-MAIN` `GigabitEthernet0/0`

**1. פותחים אותו:** לוחצים על `TLV-SW-DIST1` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של TLV-SW-DIST1 חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-SW-DIST1 עלייה ראשונה](images/devices/TLV-SW-DIST1/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-SW-DIST1](images/devices/TLV-SW-DIST1/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-SW-DIST1 במצב הגדרות](images/devices/TLV-SW-DIST1/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-SW-DIST1
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-SW-DIST1` | נותנים למכשיר את השם `TLV-SW-DIST1`. ה-prompt משתנה ל-`TLV-SW-DIST1(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST1 שלב 3.1](images/devices/TLV-SW-DIST1/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode server
vtp domain TLV
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode server` | המתג הזה הוא **שרת** ה-VTP: כאן יוצרים את ה-VLANs והם נשלחים לכל שאר המתגים. |
| `vtp domain TLV` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST1 שלב 3.2](images/devices/TLV-SW-DIST1/g02-vtp.png)

**3.3 יוצרים את ה-VLANs**

*למה:* כל מחלקה מקבלת VLAN משלה (100 MANAGEMENT, 120 STARLINK-SALES, 140 CUSTOMER-SERVICE, 160 SERVERS). מכשירים ב-VLANs שונים יכולים לדבר רק דרך נתב, וזה נותן אבטחה ופחות תעבורת broadcast.

```
vlan 100
 name MANAGEMENT
 exit
vlan 120
 name STARLINK-SALES
 exit
vlan 140
 name CUSTOMER-SERVICE
 exit
vlan 160
 name SERVERS
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vlan 100` | יוצרים את VLAN 100 (MANAGEMENT). |
| ` name MANAGEMENT` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 120` | יוצרים את VLAN 120 (STARLINK-SALES). |
| ` name STARLINK-SALES` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 140` | יוצרים את VLAN 140 (CUSTOMER-SERVICE). |
| ` name CUSTOMER-SERVICE` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 160` | יוצרים את VLAN 160 (SERVERS). |
| ` name SERVERS` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST1 שלב 3.3](images/devices/TLV-SW-DIST1/g03-vlans.png)

**3.4 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST1 שלב 3.4](images/devices/TLV-SW-DIST1/g04-trunk.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | בוחרים כמה פורטים בבת אחת (fa0/5 - 23 , gi0/2). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST1 שלב 3.5](images/devices/TLV-SW-DIST1/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 100,120,140,160 root primary
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |
| `spanning-tree vlan 100,120,140,160 root primary` | הופכים את המתג הזה ל-**root** של STP (מרכז העץ) עבור ה-VLANs האלה: הוא מקבל את ה-priority הנמוך ביותר (24576). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST1 שלב 3.6](images/devices/TLV-SW-DIST1/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 100,120,140` | עושים את הבדיקה ב-VLANs של המחלקות (100,120,140). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST1 שלב 3.7](images/devices/TLV-SW-DIST1/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 100
 ip address 192.168.100.241 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 100` | הממשק הווירטואלי של המתג ב-VLAN 100 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.100.241 255.255.255.0` | כתובת IP `192.168.100.241`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.100.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.100.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST1 שלב 3.8](images/devices/TLV-SW-DIST1/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-DIST1 שלב 3.9](images/devices/TLV-SW-DIST1/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![TLV-SW-DIST1 נשמר](images/devices/TLV-SW-DIST1/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vtp status` | `VTP Operating Mode : Server`, `VTP Domain Name : TLV` |
| `show vlan brief` | 4 ה-VLANs שלך: 100 MANAGEMENT, 120 STARLINK-SALES, 140 CUSTOMER-SERVICE, 160 SERVERS |
| `show interfaces trunk` | Fa0/1-4, Fa0/24 ו-Gig0/1 במצב trunking (רק אחרי שגם הצד השני מוגדר) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-SW-DIST1 בדיקה](images/devices/TLV-SW-DIST1/c01-show_vtp_status.png)

![TLV-SW-DIST1 בדיקה](images/devices/TLV-SW-DIST1/c02-show_vlan_brief.png)

![TLV-SW-DIST1 בדיקה](images/devices/TLV-SW-DIST1/c03-show_interfaces_trunk.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 2 מתוך 29: `TLV-SW-DIST2` (מתג 2960)

**מה זה:** מתג ההפצה של תל אביב: trunks לכל מתגי המחלקות ול-R-BKP.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `FastEthernet0/1` → `TLV-SW-MGMT` `GigabitEthernet0/2`
* `FastEthernet0/2` → `TLV-SW-SALES` `GigabitEthernet0/2`
* `FastEthernet0/3` → `TLV-SW-CS` `GigabitEthernet0/2`
* `FastEthernet0/4` → `TLV-SW-SRV` `GigabitEthernet0/2`
* `FastEthernet0/24` → `TLV-SW-DIST1` `FastEthernet0/24`
* `GigabitEthernet0/1` → `TLV-R-BKP` `GigabitEthernet0/0`

**1. פותחים אותו:** לוחצים על `TLV-SW-DIST2` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של TLV-SW-DIST2 חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-SW-DIST2 עלייה ראשונה](images/devices/TLV-SW-DIST2/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-SW-DIST2](images/devices/TLV-SW-DIST2/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-SW-DIST2 במצב הגדרות](images/devices/TLV-SW-DIST2/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-SW-DIST2
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-SW-DIST2` | נותנים למכשיר את השם `TLV-SW-DIST2`. ה-prompt משתנה ל-`TLV-SW-DIST2(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST2 שלב 3.1](images/devices/TLV-SW-DIST2/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain TLV` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST2 שלב 3.2](images/devices/TLV-SW-DIST2/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST2 שלב 3.3](images/devices/TLV-SW-DIST2/g03-trunk.png)

**3.4 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | בוחרים כמה פורטים בבת אחת (fa0/5 - 23 , gi0/2). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST2 שלב 3.4](images/devices/TLV-SW-DIST2/g04-unused.png)

**3.5 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 100,120,140,160 root secondary
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |
| `spanning-tree vlan 100,120,140,160 root secondary` | הופכים את המתג הזה ל-**root הגיבוי**: אם ה-root נופל, המתג הזה הופך ל-root (priority 28672). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST2 שלב 3.5](images/devices/TLV-SW-DIST2/g05-stp.png)

**3.6 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 100,120,140` | עושים את הבדיקה ב-VLANs של המחלקות (100,120,140). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST2 שלב 3.6](images/devices/TLV-SW-DIST2/g06-snoop.png)

**3.7 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 100
 ip address 192.168.100.242 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 100` | הממשק הווירטואלי של המתג ב-VLAN 100 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.100.242 255.255.255.0` | כתובת IP `192.168.100.242`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.100.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.100.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-DIST2 שלב 3.7](images/devices/TLV-SW-DIST2/g07-mgmt.png)

**3.8 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-DIST2 שלב 3.8](images/devices/TLV-SW-DIST2/g08-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![TLV-SW-DIST2 נשמר](images/devices/TLV-SW-DIST2/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vtp status` | `Client`, domain `TLV`, `Number of existing VLANs : 9` (5 ברירת המחדל + 4 שלך: נלמדו מ-DIST1!) |
| `show spanning-tree vlan 120` | ה-Root ID הוא של DIST1 (המתג הזה לא root; הוא יהפוך ל-root אם DIST1 נופל) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-SW-DIST2 בדיקה](images/devices/TLV-SW-DIST2/c01-show_vtp_status.png)

![TLV-SW-DIST2 בדיקה](images/devices/TLV-SW-DIST2/c02-show_spanning-tree_vlan_120.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 3 מתוך 29: `TLV-SW-MGMT` (מתג 2960)

**מה זה:** מתג המחלקה של תל אביב עבור VLAN 100 MANAGEMENT.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `TLV-SW-DIST1` `FastEthernet0/1`
* `GigabitEthernet0/2` → `TLV-SW-DIST2` `FastEthernet0/1`
* `FastEthernet0/1` → `TLV-PC1` `FastEthernet0`
* `FastEthernet0/2` → `TLV-PC2` `FastEthernet0`
* `FastEthernet0/3` → `TLV-PC3` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `TLV-SW-MGMT` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של TLV-SW-MGMT חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-SW-MGMT עלייה ראשונה](images/devices/TLV-SW-MGMT/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-SW-MGMT](images/devices/TLV-SW-MGMT/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-SW-MGMT במצב הגדרות](images/devices/TLV-SW-MGMT/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-SW-MGMT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-SW-MGMT` | נותנים למכשיר את השם `TLV-SW-MGMT`. ה-prompt משתנה ל-`TLV-SW-MGMT(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-MGMT שלב 3.1](images/devices/TLV-SW-MGMT/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain TLV` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-MGMT שלב 3.2](images/devices/TLV-SW-MGMT/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-MGMT שלב 3.3](images/devices/TLV-SW-MGMT/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 100
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 100` | מכניסים את הפורט(ים) ל-VLAN 100 (MANAGEMENT). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-MGMT שלב 3.4](images/devices/TLV-SW-MGMT/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-MGMT שלב 3.5](images/devices/TLV-SW-MGMT/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-MGMT שלב 3.6](images/devices/TLV-SW-MGMT/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 100,120,140` | עושים את הבדיקה ב-VLANs של המחלקות (100,120,140). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-MGMT שלב 3.7](images/devices/TLV-SW-MGMT/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 100
 ip address 192.168.100.243 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 100` | הממשק הווירטואלי של המתג ב-VLAN 100 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.100.243 255.255.255.0` | כתובת IP `192.168.100.243`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.100.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.100.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-MGMT שלב 3.8](images/devices/TLV-SW-MGMT/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-MGMT שלב 3.9](images/devices/TLV-SW-MGMT/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![TLV-SW-MGMT נשמר](images/devices/TLV-SW-MGMT/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 100 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-SW-MGMT בדיקה](images/devices/TLV-SW-MGMT/c01-show_vlan_brief.png)

![TLV-SW-MGMT בדיקה](images/devices/TLV-SW-MGMT/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 4 מתוך 29: `TLV-SW-SALES` (מתג 2960)

**מה זה:** מתג המחלקה של תל אביב עבור VLAN 120 STARLINK-SALES.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `TLV-SW-DIST1` `FastEthernet0/2`
* `GigabitEthernet0/2` → `TLV-SW-DIST2` `FastEthernet0/2`
* `FastEthernet0/1` → `TLV-PC4` `FastEthernet0`
* `FastEthernet0/2` → `TLV-PC5` `FastEthernet0`
* `FastEthernet0/3` → `TLV-PC6` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `TLV-SW-SALES` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של TLV-SW-SALES חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-SW-SALES עלייה ראשונה](images/devices/TLV-SW-SALES/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-SW-SALES](images/devices/TLV-SW-SALES/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-SW-SALES במצב הגדרות](images/devices/TLV-SW-SALES/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-SW-SALES
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-SW-SALES` | נותנים למכשיר את השם `TLV-SW-SALES`. ה-prompt משתנה ל-`TLV-SW-SALES(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SALES שלב 3.1](images/devices/TLV-SW-SALES/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain TLV` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SALES שלב 3.2](images/devices/TLV-SW-SALES/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SALES שלב 3.3](images/devices/TLV-SW-SALES/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 120
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 120` | מכניסים את הפורט(ים) ל-VLAN 120 (STARLINK-SALES). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SALES שלב 3.4](images/devices/TLV-SW-SALES/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SALES שלב 3.5](images/devices/TLV-SW-SALES/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SALES שלב 3.6](images/devices/TLV-SW-SALES/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 100,120,140` | עושים את הבדיקה ב-VLANs של המחלקות (100,120,140). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SALES שלב 3.7](images/devices/TLV-SW-SALES/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 100
 ip address 192.168.100.244 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 100` | הממשק הווירטואלי של המתג ב-VLAN 100 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.100.244 255.255.255.0` | כתובת IP `192.168.100.244`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.100.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.100.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SALES שלב 3.8](images/devices/TLV-SW-SALES/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-SALES שלב 3.9](images/devices/TLV-SW-SALES/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![TLV-SW-SALES נשמר](images/devices/TLV-SW-SALES/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 120 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-SW-SALES בדיקה](images/devices/TLV-SW-SALES/c01-show_vlan_brief.png)

![TLV-SW-SALES בדיקה](images/devices/TLV-SW-SALES/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 5 מתוך 29: `TLV-SW-CS` (מתג 2960)

**מה זה:** מתג המחלקה של תל אביב עבור VLAN 140 CUSTOMER-SERVICE.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `TLV-SW-DIST1` `FastEthernet0/3`
* `GigabitEthernet0/2` → `TLV-SW-DIST2` `FastEthernet0/3`
* `FastEthernet0/1` → `TLV-PC7` `FastEthernet0`
* `FastEthernet0/2` → `TLV-PC8` `FastEthernet0`
* `FastEthernet0/3` → `TLV-PC9` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `TLV-SW-CS` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של TLV-SW-CS חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-SW-CS עלייה ראשונה](images/devices/TLV-SW-CS/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-SW-CS](images/devices/TLV-SW-CS/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-SW-CS במצב הגדרות](images/devices/TLV-SW-CS/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-SW-CS
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-SW-CS` | נותנים למכשיר את השם `TLV-SW-CS`. ה-prompt משתנה ל-`TLV-SW-CS(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-CS שלב 3.1](images/devices/TLV-SW-CS/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain TLV` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-CS שלב 3.2](images/devices/TLV-SW-CS/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-CS שלב 3.3](images/devices/TLV-SW-CS/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 140
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 140` | מכניסים את הפורט(ים) ל-VLAN 140 (CUSTOMER-SERVICE). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-CS שלב 3.4](images/devices/TLV-SW-CS/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-CS שלב 3.5](images/devices/TLV-SW-CS/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-CS שלב 3.6](images/devices/TLV-SW-CS/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 100,120,140` | עושים את הבדיקה ב-VLANs של המחלקות (100,120,140). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-CS שלב 3.7](images/devices/TLV-SW-CS/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 100
 ip address 192.168.100.245 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 100` | הממשק הווירטואלי של המתג ב-VLAN 100 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.100.245 255.255.255.0` | כתובת IP `192.168.100.245`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.100.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.100.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-CS שלב 3.8](images/devices/TLV-SW-CS/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-CS שלב 3.9](images/devices/TLV-SW-CS/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![TLV-SW-CS נשמר](images/devices/TLV-SW-CS/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 140 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-SW-CS בדיקה](images/devices/TLV-SW-CS/c01-show_vlan_brief.png)

![TLV-SW-CS בדיקה](images/devices/TLV-SW-CS/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 6 מתוך 29: `TLV-SW-SRV` (מתג 2960)

**מה זה:** מתג המחלקה של תל אביב עבור VLAN 160 SERVERS.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `TLV-SW-DIST1` `FastEthernet0/4`
* `GigabitEthernet0/2` → `TLV-SW-DIST2` `FastEthernet0/4`
* `FastEthernet0/1` → `TLV-SRV` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `TLV-SW-SRV` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של TLV-SW-SRV חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-SW-SRV עלייה ראשונה](images/devices/TLV-SW-SRV/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-SW-SRV](images/devices/TLV-SW-SRV/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-SW-SRV במצב הגדרות](images/devices/TLV-SW-SRV/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-SW-SRV
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-SW-SRV` | נותנים למכשיר את השם `TLV-SW-SRV`. ה-prompt משתנה ל-`TLV-SW-SRV(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SRV שלב 3.1](images/devices/TLV-SW-SRV/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain TLV` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SRV שלב 3.2](images/devices/TLV-SW-SRV/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SRV שלב 3.3](images/devices/TLV-SW-SRV/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1
 switchport mode access
 switchport access vlan 160
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1` | בוחרים כמה פורטים בבת אחת (fa0/1). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 160` | מכניסים את הפורט(ים) ל-VLAN 160 (SERVERS). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SRV שלב 3.4](images/devices/TLV-SW-SRV/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/2 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/2 - 24` | בוחרים כמה פורטים בבת אחת (fa0/2 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SRV שלב 3.5](images/devices/TLV-SW-SRV/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SRV שלב 3.6](images/devices/TLV-SW-SRV/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range gi0/1 - 2 , fa0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 100,120,140` | עושים את הבדיקה ב-VLANs של המחלקות (100,120,140). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2 , fa0/1` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2 , fa0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SRV שלב 3.7](images/devices/TLV-SW-SRV/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 100
 ip address 192.168.100.246 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 100` | הממשק הווירטואלי של המתג ב-VLAN 100 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.100.246 255.255.255.0` | כתובת IP `192.168.100.246`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.100.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.100.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-SW-SRV שלב 3.8](images/devices/TLV-SW-SRV/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-SRV שלב 3.9](images/devices/TLV-SW-SRV/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![TLV-SW-SRV נשמר](images/devices/TLV-SW-SRV/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 160 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-SW-SRV בדיקה](images/devices/TLV-SW-SRV/c01-show_vlan_brief.png)

![TLV-SW-SRV בדיקה](images/devices/TLV-SW-SRV/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

### מתגי יקנעם

#### מכשיר 7 מתוך 29: `YOK-SW-DIST1` (מתג 2960)

**מה זה:** מתג ההפצה של יקנעם: trunks לכל מתגי המחלקות ול-R-MAIN.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `FastEthernet0/1` → `YOK-SW-MGMT` `GigabitEthernet0/1`
* `FastEthernet0/2` → `YOK-SW-SOFT` `GigabitEthernet0/1`
* `FastEthernet0/3` → `YOK-SW-AVIO` `GigabitEthernet0/1`
* `FastEthernet0/4` → `YOK-SW-SRV` `GigabitEthernet0/1`
* `FastEthernet0/24` → `YOK-MLS-CORE` `FastEthernet0/24`
* `GigabitEthernet0/1` → `YOK-R-MAIN` `GigabitEthernet0/0`

**1. פותחים אותו:** לוחצים על `YOK-SW-DIST1` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של YOK-SW-DIST1 חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-SW-DIST1 עלייה ראשונה](images/devices/YOK-SW-DIST1/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-SW-DIST1](images/devices/YOK-SW-DIST1/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-SW-DIST1 במצב הגדרות](images/devices/YOK-SW-DIST1/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-SW-DIST1
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-SW-DIST1` | נותנים למכשיר את השם `YOK-SW-DIST1`. ה-prompt משתנה ל-`YOK-SW-DIST1(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-DIST1 שלב 3.1](images/devices/YOK-SW-DIST1/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode server
vtp domain YOK
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode server` | המתג הזה הוא **שרת** ה-VTP: כאן יוצרים את ה-VLANs והם נשלחים לכל שאר המתגים. |
| `vtp domain YOK` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-DIST1 שלב 3.2](images/devices/YOK-SW-DIST1/g02-vtp.png)

**3.3 יוצרים את ה-VLANs**

*למה:* כל מחלקה מקבלת VLAN משלה (10 MANAGEMENT, 11 SOFTWARE-ENG, 12 AVIONICS, 13 SERVERS). מכשירים ב-VLANs שונים יכולים לדבר רק דרך נתב, וזה נותן אבטחה ופחות תעבורת broadcast.

```
vlan 10
 name MANAGEMENT
 exit
vlan 11
 name SOFTWARE-ENG
 exit
vlan 12
 name AVIONICS
 exit
vlan 13
 name SERVERS
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vlan 10` | יוצרים את VLAN 10 (MANAGEMENT). |
| ` name MANAGEMENT` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 11` | יוצרים את VLAN 11 (SOFTWARE-ENG). |
| ` name SOFTWARE-ENG` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 12` | יוצרים את VLAN 12 (AVIONICS). |
| ` name AVIONICS` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 13` | יוצרים את VLAN 13 (SERVERS). |
| ` name SERVERS` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-DIST1 שלב 3.3](images/devices/YOK-SW-DIST1/g03-vlans.png)

**3.4 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-DIST1 שלב 3.4](images/devices/YOK-SW-DIST1/g04-trunk.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | בוחרים כמה פורטים בבת אחת (fa0/5 - 23 , gi0/2). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-DIST1 שלב 3.5](images/devices/YOK-SW-DIST1/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 10,11,12,13 root secondary
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |
| `spanning-tree vlan 10,11,12,13 root secondary` | הופכים את המתג הזה ל-**root הגיבוי**: אם ה-root נופל, המתג הזה הופך ל-root (priority 28672). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-DIST1 שלב 3.6](images/devices/YOK-SW-DIST1/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 10,11,12` | עושים את הבדיקה ב-VLANs של המחלקות (10,11,12). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-DIST1 שלב 3.7](images/devices/YOK-SW-DIST1/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 10
 ip address 192.168.10.241 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 10` | הממשק הווירטואלי של המתג ב-VLAN 10 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.10.241 255.255.255.0` | כתובת IP `192.168.10.241`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.10.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.10.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-DIST1 שלב 3.8](images/devices/YOK-SW-DIST1/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-DIST1 שלב 3.9](images/devices/YOK-SW-DIST1/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![YOK-SW-DIST1 נשמר](images/devices/YOK-SW-DIST1/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vtp status` | `VTP Operating Mode : Server`, `VTP Domain Name : YOK` |
| `show vlan brief` | 4 ה-VLANs שלך: 10 MANAGEMENT, 11 SOFTWARE-ENG, 12 AVIONICS, 13 SERVERS |
| `show interfaces trunk` | Fa0/1-4, Fa0/24 ו-Gig0/1 במצב trunking (רק אחרי שגם הצד השני מוגדר) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-SW-DIST1 בדיקה](images/devices/YOK-SW-DIST1/c01-show_vtp_status.png)

![YOK-SW-DIST1 בדיקה](images/devices/YOK-SW-DIST1/c02-show_vlan_brief.png)

![YOK-SW-DIST1 בדיקה](images/devices/YOK-SW-DIST1/c03-show_interfaces_trunk.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 8 מתוך 29: `YOK-MLS-CORE` (מתג שכבה 3 3560)

**מה זה:** מתג ההפצה של יקנעם: trunks לכל מתגי המחלקות ול-R-BKP.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `FastEthernet0/1` → `YOK-SW-MGMT` `GigabitEthernet0/2`
* `FastEthernet0/2` → `YOK-SW-SOFT` `GigabitEthernet0/2`
* `FastEthernet0/3` → `YOK-SW-AVIO` `GigabitEthernet0/2`
* `FastEthernet0/4` → `YOK-SW-SRV` `GigabitEthernet0/2`
* `FastEthernet0/24` → `YOK-SW-DIST1` `FastEthernet0/24`
* `GigabitEthernet0/1` → `YOK-R-BKP` `GigabitEthernet0/0`

**1. פותחים אותו:** לוחצים על `YOK-MLS-CORE` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של YOK-MLS-CORE חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-MLS-CORE עלייה ראשונה](images/devices/YOK-MLS-CORE/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-MLS-CORE](images/devices/YOK-MLS-CORE/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-MLS-CORE במצב הגדרות](images/devices/YOK-MLS-CORE/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-MLS-CORE
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-MLS-CORE` | נותנים למכשיר את השם `YOK-MLS-CORE`. ה-prompt משתנה ל-`YOK-MLS-CORE(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-MLS-CORE שלב 3.1](images/devices/YOK-MLS-CORE/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain YOK` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-MLS-CORE שלב 3.2](images/devices/YOK-MLS-CORE/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` switchport trunk encapsulation dot1q` | למתג שכבה 3 מדגם 3560 צריך להגיד את "שפת" ה-trunk: 802.1Q. (מתגי 2960 מכירים רק 802.1Q, ולכן הם לא צריכים את השורה הזו.) |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-MLS-CORE שלב 3.3](images/devices/YOK-MLS-CORE/g03-trunk.png)

**3.4 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | בוחרים כמה פורטים בבת אחת (fa0/5 - 23 , gi0/2). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-MLS-CORE שלב 3.4](images/devices/YOK-MLS-CORE/g04-unused.png)

**3.5 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 10,11,12,13 root primary
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |
| `spanning-tree vlan 10,11,12,13 root primary` | הופכים את המתג הזה ל-**root** של STP (מרכז העץ) עבור ה-VLANs האלה: הוא מקבל את ה-priority הנמוך ביותר (24576). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-MLS-CORE שלב 3.5](images/devices/YOK-MLS-CORE/g05-stp.png)

**3.6 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 10,11,12` | עושים את הבדיקה ב-VLANs של המחלקות (10,11,12). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-MLS-CORE שלב 3.6](images/devices/YOK-MLS-CORE/g06-snoop.png)

**3.7 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 10
 ip address 192.168.10.242 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 10` | הממשק הווירטואלי של המתג ב-VLAN 10 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.10.242 255.255.255.0` | כתובת IP `192.168.10.242`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.10.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.10.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-MLS-CORE שלב 3.7](images/devices/YOK-MLS-CORE/g07-mgmt.png)

**3.8 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-MLS-CORE שלב 3.8](images/devices/YOK-MLS-CORE/g08-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![YOK-MLS-CORE נשמר](images/devices/YOK-MLS-CORE/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vtp status` | `Client`, domain `YOK`, `Number of existing VLANs : 9` (5 ברירת המחדל + 4 שלך: נלמדו מ-DIST1!) |
| `show spanning-tree vlan 11` | `This bridge is the root` |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-MLS-CORE בדיקה](images/devices/YOK-MLS-CORE/c01-show_vtp_status.png)

![YOK-MLS-CORE בדיקה](images/devices/YOK-MLS-CORE/c02-show_spanning-tree_vlan_11.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 9 מתוך 29: `YOK-SW-MGMT` (מתג 2960)

**מה זה:** מתג המחלקה של יקנעם עבור VLAN 10 MANAGEMENT.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `YOK-SW-DIST1` `FastEthernet0/1`
* `GigabitEthernet0/2` → `YOK-MLS-CORE` `FastEthernet0/1`
* `FastEthernet0/1` → `YOK-PC1` `FastEthernet0`
* `FastEthernet0/2` → `YOK-PC2` `FastEthernet0`
* `FastEthernet0/3` → `YOK-PC3` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `YOK-SW-MGMT` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של YOK-SW-MGMT חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-SW-MGMT עלייה ראשונה](images/devices/YOK-SW-MGMT/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-SW-MGMT](images/devices/YOK-SW-MGMT/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-SW-MGMT במצב הגדרות](images/devices/YOK-SW-MGMT/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-SW-MGMT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-SW-MGMT` | נותנים למכשיר את השם `YOK-SW-MGMT`. ה-prompt משתנה ל-`YOK-SW-MGMT(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-MGMT שלב 3.1](images/devices/YOK-SW-MGMT/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain YOK` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-MGMT שלב 3.2](images/devices/YOK-SW-MGMT/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-MGMT שלב 3.3](images/devices/YOK-SW-MGMT/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 10` | מכניסים את הפורט(ים) ל-VLAN 10 (MANAGEMENT). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-MGMT שלב 3.4](images/devices/YOK-SW-MGMT/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-MGMT שלב 3.5](images/devices/YOK-SW-MGMT/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-MGMT שלב 3.6](images/devices/YOK-SW-MGMT/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 10,11,12` | עושים את הבדיקה ב-VLANs של המחלקות (10,11,12). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-MGMT שלב 3.7](images/devices/YOK-SW-MGMT/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 10
 ip address 192.168.10.243 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 10` | הממשק הווירטואלי של המתג ב-VLAN 10 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.10.243 255.255.255.0` | כתובת IP `192.168.10.243`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.10.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.10.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-MGMT שלב 3.8](images/devices/YOK-SW-MGMT/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-MGMT שלב 3.9](images/devices/YOK-SW-MGMT/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![YOK-SW-MGMT נשמר](images/devices/YOK-SW-MGMT/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 10 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-SW-MGMT בדיקה](images/devices/YOK-SW-MGMT/c01-show_vlan_brief.png)

![YOK-SW-MGMT בדיקה](images/devices/YOK-SW-MGMT/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 10 מתוך 29: `YOK-SW-SOFT` (מתג 2960)

**מה זה:** מתג המחלקה של יקנעם עבור VLAN 11 SOFTWARE-ENG.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `YOK-SW-DIST1` `FastEthernet0/2`
* `GigabitEthernet0/2` → `YOK-MLS-CORE` `FastEthernet0/2`
* `FastEthernet0/1` → `YOK-PC4` `FastEthernet0`
* `FastEthernet0/2` → `YOK-PC5` `FastEthernet0`
* `FastEthernet0/3` → `YOK-PC6` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `YOK-SW-SOFT` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של YOK-SW-SOFT חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-SW-SOFT עלייה ראשונה](images/devices/YOK-SW-SOFT/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-SW-SOFT](images/devices/YOK-SW-SOFT/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-SW-SOFT במצב הגדרות](images/devices/YOK-SW-SOFT/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-SW-SOFT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-SW-SOFT` | נותנים למכשיר את השם `YOK-SW-SOFT`. ה-prompt משתנה ל-`YOK-SW-SOFT(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SOFT שלב 3.1](images/devices/YOK-SW-SOFT/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain YOK` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SOFT שלב 3.2](images/devices/YOK-SW-SOFT/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SOFT שלב 3.3](images/devices/YOK-SW-SOFT/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 11
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 11` | מכניסים את הפורט(ים) ל-VLAN 11 (SOFTWARE-ENG). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SOFT שלב 3.4](images/devices/YOK-SW-SOFT/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SOFT שלב 3.5](images/devices/YOK-SW-SOFT/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SOFT שלב 3.6](images/devices/YOK-SW-SOFT/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 10,11,12` | עושים את הבדיקה ב-VLANs של המחלקות (10,11,12). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SOFT שלב 3.7](images/devices/YOK-SW-SOFT/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 10
 ip address 192.168.10.244 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 10` | הממשק הווירטואלי של המתג ב-VLAN 10 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.10.244 255.255.255.0` | כתובת IP `192.168.10.244`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.10.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.10.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SOFT שלב 3.8](images/devices/YOK-SW-SOFT/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-SOFT שלב 3.9](images/devices/YOK-SW-SOFT/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![YOK-SW-SOFT נשמר](images/devices/YOK-SW-SOFT/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 11 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-SW-SOFT בדיקה](images/devices/YOK-SW-SOFT/c01-show_vlan_brief.png)

![YOK-SW-SOFT בדיקה](images/devices/YOK-SW-SOFT/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 11 מתוך 29: `YOK-SW-AVIO` (מתג 2960)

**מה זה:** מתג המחלקה של יקנעם עבור VLAN 12 AVIONICS.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `YOK-SW-DIST1` `FastEthernet0/3`
* `GigabitEthernet0/2` → `YOK-MLS-CORE` `FastEthernet0/3`
* `FastEthernet0/1` → `YOK-PC7` `FastEthernet0`
* `FastEthernet0/2` → `YOK-PC8` `FastEthernet0`
* `FastEthernet0/3` → `YOK-PC9` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `YOK-SW-AVIO` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של YOK-SW-AVIO חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-SW-AVIO עלייה ראשונה](images/devices/YOK-SW-AVIO/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-SW-AVIO](images/devices/YOK-SW-AVIO/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-SW-AVIO במצב הגדרות](images/devices/YOK-SW-AVIO/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-SW-AVIO
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-SW-AVIO` | נותנים למכשיר את השם `YOK-SW-AVIO`. ה-prompt משתנה ל-`YOK-SW-AVIO(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-AVIO שלב 3.1](images/devices/YOK-SW-AVIO/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain YOK` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-AVIO שלב 3.2](images/devices/YOK-SW-AVIO/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-AVIO שלב 3.3](images/devices/YOK-SW-AVIO/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 12
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 12` | מכניסים את הפורט(ים) ל-VLAN 12 (AVIONICS). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-AVIO שלב 3.4](images/devices/YOK-SW-AVIO/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-AVIO שלב 3.5](images/devices/YOK-SW-AVIO/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-AVIO שלב 3.6](images/devices/YOK-SW-AVIO/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 10,11,12` | עושים את הבדיקה ב-VLANs של המחלקות (10,11,12). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-AVIO שלב 3.7](images/devices/YOK-SW-AVIO/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 10
 ip address 192.168.10.245 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 10` | הממשק הווירטואלי של המתג ב-VLAN 10 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.10.245 255.255.255.0` | כתובת IP `192.168.10.245`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.10.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.10.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-AVIO שלב 3.8](images/devices/YOK-SW-AVIO/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-AVIO שלב 3.9](images/devices/YOK-SW-AVIO/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![YOK-SW-AVIO נשמר](images/devices/YOK-SW-AVIO/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 12 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-SW-AVIO בדיקה](images/devices/YOK-SW-AVIO/c01-show_vlan_brief.png)

![YOK-SW-AVIO בדיקה](images/devices/YOK-SW-AVIO/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 12 מתוך 29: `YOK-SW-SRV` (מתג 2960)

**מה זה:** מתג המחלקה של יקנעם עבור VLAN 13 SERVERS.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `YOK-SW-DIST1` `FastEthernet0/4`
* `GigabitEthernet0/2` → `YOK-MLS-CORE` `FastEthernet0/4`
* `FastEthernet0/1` → `YOK-SRV` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `YOK-SW-SRV` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של YOK-SW-SRV חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-SW-SRV עלייה ראשונה](images/devices/YOK-SW-SRV/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-SW-SRV](images/devices/YOK-SW-SRV/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-SW-SRV במצב הגדרות](images/devices/YOK-SW-SRV/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-SW-SRV
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-SW-SRV` | נותנים למכשיר את השם `YOK-SW-SRV`. ה-prompt משתנה ל-`YOK-SW-SRV(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SRV שלב 3.1](images/devices/YOK-SW-SRV/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain YOK` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SRV שלב 3.2](images/devices/YOK-SW-SRV/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SRV שלב 3.3](images/devices/YOK-SW-SRV/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1
 switchport mode access
 switchport access vlan 13
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1` | בוחרים כמה פורטים בבת אחת (fa0/1). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 13` | מכניסים את הפורט(ים) ל-VLAN 13 (SERVERS). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SRV שלב 3.4](images/devices/YOK-SW-SRV/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/2 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/2 - 24` | בוחרים כמה פורטים בבת אחת (fa0/2 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SRV שלב 3.5](images/devices/YOK-SW-SRV/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SRV שלב 3.6](images/devices/YOK-SW-SRV/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range gi0/1 - 2 , fa0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 10,11,12` | עושים את הבדיקה ב-VLANs של המחלקות (10,11,12). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2 , fa0/1` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2 , fa0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SRV שלב 3.7](images/devices/YOK-SW-SRV/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 10
 ip address 192.168.10.246 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 10` | הממשק הווירטואלי של המתג ב-VLAN 10 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.10.246 255.255.255.0` | כתובת IP `192.168.10.246`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.10.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.10.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-SW-SRV שלב 3.8](images/devices/YOK-SW-SRV/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-SRV שלב 3.9](images/devices/YOK-SW-SRV/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![YOK-SW-SRV נשמר](images/devices/YOK-SW-SRV/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 13 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-SW-SRV בדיקה](images/devices/YOK-SW-SRV/c01-show_vlan_brief.png)

![YOK-SW-SRV בדיקה](images/devices/YOK-SW-SRV/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

### מתגי מצפה רמון

#### מכשיר 13 מתוך 29: `MR-SW-DIST1` (מתג 2960)

**מה זה:** מתג ההפצה של מצפה רמון: trunks לכל מתגי המחלקות ול-R-MAIN.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `FastEthernet0/1` → `MR-SW-MGMT` `GigabitEthernet0/1`
* `FastEthernet0/2` → `MR-SW-GROUND` `GigabitEthernet0/1`
* `FastEthernet0/3` → `MR-SW-SAT` `GigabitEthernet0/1`
* `FastEthernet0/4` → `MR-SW-SRV` `GigabitEthernet0/1`
* `FastEthernet0/24` → `MR-SW-DIST2` `FastEthernet0/24`
* `GigabitEthernet0/1` → `MR-R-MAIN` `GigabitEthernet0/0`

**1. פותחים אותו:** לוחצים על `MR-SW-DIST1` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של MR-SW-DIST1 חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-SW-DIST1 עלייה ראשונה](images/devices/MR-SW-DIST1/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-SW-DIST1](images/devices/MR-SW-DIST1/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-SW-DIST1 במצב הגדרות](images/devices/MR-SW-DIST1/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-SW-DIST1
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-SW-DIST1` | נותנים למכשיר את השם `MR-SW-DIST1`. ה-prompt משתנה ל-`MR-SW-DIST1(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST1 שלב 3.1](images/devices/MR-SW-DIST1/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode server
vtp domain MR
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode server` | המתג הזה הוא **שרת** ה-VTP: כאן יוצרים את ה-VLANs והם נשלחים לכל שאר המתגים. |
| `vtp domain MR` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST1 שלב 3.2](images/devices/MR-SW-DIST1/g02-vtp.png)

**3.3 יוצרים את ה-VLANs**

*למה:* כל מחלקה מקבלת VLAN משלה (180 MANAGEMENT, 190 GROUND-STATION, 200 SATELLITE-CTRL, 210 SERVERS). מכשירים ב-VLANs שונים יכולים לדבר רק דרך נתב, וזה נותן אבטחה ופחות תעבורת broadcast.

```
vlan 180
 name MANAGEMENT
 exit
vlan 190
 name GROUND-STATION
 exit
vlan 200
 name SATELLITE-CTRL
 exit
vlan 210
 name SERVERS
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vlan 180` | יוצרים את VLAN 180 (MANAGEMENT). |
| ` name MANAGEMENT` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 190` | יוצרים את VLAN 190 (GROUND-STATION). |
| ` name GROUND-STATION` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 200` | יוצרים את VLAN 200 (SATELLITE-CTRL). |
| ` name SATELLITE-CTRL` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `vlan 210` | יוצרים את VLAN 210 (SERVERS). |
| ` name SERVERS` | נותנים ל-VLAN שם. רואים אותו ב-`show vlan brief`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST1 שלב 3.3](images/devices/MR-SW-DIST1/g03-vlans.png)

**3.4 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST1 שלב 3.4](images/devices/MR-SW-DIST1/g04-trunk.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | בוחרים כמה פורטים בבת אחת (fa0/5 - 23 , gi0/2). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST1 שלב 3.5](images/devices/MR-SW-DIST1/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 180,190,200,210 root primary
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |
| `spanning-tree vlan 180,190,200,210 root primary` | הופכים את המתג הזה ל-**root** של STP (מרכז העץ) עבור ה-VLANs האלה: הוא מקבל את ה-priority הנמוך ביותר (24576). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST1 שלב 3.6](images/devices/MR-SW-DIST1/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 180,190,200` | עושים את הבדיקה ב-VLANs של המחלקות (180,190,200). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST1 שלב 3.7](images/devices/MR-SW-DIST1/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 180
 ip address 192.168.180.241 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 180` | הממשק הווירטואלי של המתג ב-VLAN 180 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.180.241 255.255.255.0` | כתובת IP `192.168.180.241`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.180.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.180.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST1 שלב 3.8](images/devices/MR-SW-DIST1/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-DIST1 שלב 3.9](images/devices/MR-SW-DIST1/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![MR-SW-DIST1 נשמר](images/devices/MR-SW-DIST1/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vtp status` | `VTP Operating Mode : Server`, `VTP Domain Name : MR` |
| `show vlan brief` | 4 ה-VLANs שלך: 180 MANAGEMENT, 190 GROUND-STATION, 200 SATELLITE-CTRL, 210 SERVERS |
| `show interfaces trunk` | Fa0/1-4, Fa0/24 ו-Gig0/1 במצב trunking (רק אחרי שגם הצד השני מוגדר) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-SW-DIST1 בדיקה](images/devices/MR-SW-DIST1/c01-show_vtp_status.png)

![MR-SW-DIST1 בדיקה](images/devices/MR-SW-DIST1/c02-show_vlan_brief.png)

![MR-SW-DIST1 בדיקה](images/devices/MR-SW-DIST1/c03-show_interfaces_trunk.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 14 מתוך 29: `MR-SW-DIST2` (מתג 2960)

**מה זה:** מתג ההפצה של מצפה רמון: trunks לכל מתגי המחלקות ול-R-BKP.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `FastEthernet0/1` → `MR-SW-MGMT` `GigabitEthernet0/2`
* `FastEthernet0/2` → `MR-SW-GROUND` `GigabitEthernet0/2`
* `FastEthernet0/3` → `MR-SW-SAT` `GigabitEthernet0/2`
* `FastEthernet0/4` → `MR-SW-SRV` `GigabitEthernet0/2`
* `FastEthernet0/24` → `MR-SW-DIST1` `FastEthernet0/24`
* `GigabitEthernet0/1` → `MR-R-BKP` `GigabitEthernet0/0`

**1. פותחים אותו:** לוחצים על `MR-SW-DIST2` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של MR-SW-DIST2 חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-SW-DIST2 עלייה ראשונה](images/devices/MR-SW-DIST2/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-SW-DIST2](images/devices/MR-SW-DIST2/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-SW-DIST2 במצב הגדרות](images/devices/MR-SW-DIST2/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-SW-DIST2
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-SW-DIST2` | נותנים למכשיר את השם `MR-SW-DIST2`. ה-prompt משתנה ל-`MR-SW-DIST2(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST2 שלב 3.1](images/devices/MR-SW-DIST2/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain MR` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST2 שלב 3.2](images/devices/MR-SW-DIST2/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST2 שלב 3.3](images/devices/MR-SW-DIST2/g03-trunk.png)

**3.4 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | בוחרים כמה פורטים בבת אחת (fa0/5 - 23 , gi0/2). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST2 שלב 3.4](images/devices/MR-SW-DIST2/g04-unused.png)

**3.5 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 180,190,200,210 root secondary
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |
| `spanning-tree vlan 180,190,200,210 root secondary` | הופכים את המתג הזה ל-**root הגיבוי**: אם ה-root נופל, המתג הזה הופך ל-root (priority 28672). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST2 שלב 3.5](images/devices/MR-SW-DIST2/g05-stp.png)

**3.6 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 180,190,200` | עושים את הבדיקה ב-VLANs של המחלקות (180,190,200). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | בוחרים כמה פורטים בבת אחת (fa0/1 - 4 , fa0/24 , gi0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST2 שלב 3.6](images/devices/MR-SW-DIST2/g06-snoop.png)

**3.7 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 180
 ip address 192.168.180.242 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 180` | הממשק הווירטואלי של המתג ב-VLAN 180 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.180.242 255.255.255.0` | כתובת IP `192.168.180.242`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.180.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.180.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-DIST2 שלב 3.7](images/devices/MR-SW-DIST2/g07-mgmt.png)

**3.8 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-DIST2 שלב 3.8](images/devices/MR-SW-DIST2/g08-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![MR-SW-DIST2 נשמר](images/devices/MR-SW-DIST2/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vtp status` | `Client`, domain `MR`, `Number of existing VLANs : 9` (5 ברירת המחדל + 4 שלך: נלמדו מ-DIST1!) |
| `show spanning-tree vlan 190` | ה-Root ID הוא של DIST1 (המתג הזה לא root; הוא יהפוך ל-root אם DIST1 נופל) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-SW-DIST2 בדיקה](images/devices/MR-SW-DIST2/c01-show_vtp_status.png)

![MR-SW-DIST2 בדיקה](images/devices/MR-SW-DIST2/c02-show_spanning-tree_vlan_190.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 15 מתוך 29: `MR-SW-MGMT` (מתג 2960)

**מה זה:** מתג המחלקה של מצפה רמון עבור VLAN 180 MANAGEMENT.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `MR-SW-DIST1` `FastEthernet0/1`
* `GigabitEthernet0/2` → `MR-SW-DIST2` `FastEthernet0/1`
* `FastEthernet0/1` → `MR-PC1` `FastEthernet0`
* `FastEthernet0/2` → `MR-PC2` `FastEthernet0`
* `FastEthernet0/3` → `MR-PC3` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `MR-SW-MGMT` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של MR-SW-MGMT חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-SW-MGMT עלייה ראשונה](images/devices/MR-SW-MGMT/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-SW-MGMT](images/devices/MR-SW-MGMT/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-SW-MGMT במצב הגדרות](images/devices/MR-SW-MGMT/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-SW-MGMT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-SW-MGMT` | נותנים למכשיר את השם `MR-SW-MGMT`. ה-prompt משתנה ל-`MR-SW-MGMT(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-MGMT שלב 3.1](images/devices/MR-SW-MGMT/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain MR` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-MGMT שלב 3.2](images/devices/MR-SW-MGMT/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-MGMT שלב 3.3](images/devices/MR-SW-MGMT/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 180
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 180` | מכניסים את הפורט(ים) ל-VLAN 180 (MANAGEMENT). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-MGMT שלב 3.4](images/devices/MR-SW-MGMT/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-MGMT שלב 3.5](images/devices/MR-SW-MGMT/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-MGMT שלב 3.6](images/devices/MR-SW-MGMT/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 180,190,200` | עושים את הבדיקה ב-VLANs של המחלקות (180,190,200). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-MGMT שלב 3.7](images/devices/MR-SW-MGMT/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 180
 ip address 192.168.180.243 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 180` | הממשק הווירטואלי של המתג ב-VLAN 180 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.180.243 255.255.255.0` | כתובת IP `192.168.180.243`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.180.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.180.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-MGMT שלב 3.8](images/devices/MR-SW-MGMT/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-MGMT שלב 3.9](images/devices/MR-SW-MGMT/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![MR-SW-MGMT נשמר](images/devices/MR-SW-MGMT/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 180 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-SW-MGMT בדיקה](images/devices/MR-SW-MGMT/c01-show_vlan_brief.png)

![MR-SW-MGMT בדיקה](images/devices/MR-SW-MGMT/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 16 מתוך 29: `MR-SW-GROUND` (מתג 2960)

**מה זה:** מתג המחלקה של מצפה רמון עבור VLAN 190 GROUND-STATION.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `MR-SW-DIST1` `FastEthernet0/2`
* `GigabitEthernet0/2` → `MR-SW-DIST2` `FastEthernet0/2`
* `FastEthernet0/1` → `MR-PC4` `FastEthernet0`
* `FastEthernet0/2` → `MR-PC5` `FastEthernet0`
* `FastEthernet0/3` → `MR-PC6` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `MR-SW-GROUND` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של MR-SW-GROUND חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-SW-GROUND עלייה ראשונה](images/devices/MR-SW-GROUND/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-SW-GROUND](images/devices/MR-SW-GROUND/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-SW-GROUND במצב הגדרות](images/devices/MR-SW-GROUND/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-SW-GROUND
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-SW-GROUND` | נותנים למכשיר את השם `MR-SW-GROUND`. ה-prompt משתנה ל-`MR-SW-GROUND(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-GROUND שלב 3.1](images/devices/MR-SW-GROUND/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain MR` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-GROUND שלב 3.2](images/devices/MR-SW-GROUND/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-GROUND שלב 3.3](images/devices/MR-SW-GROUND/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 190
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 190` | מכניסים את הפורט(ים) ל-VLAN 190 (GROUND-STATION). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-GROUND שלב 3.4](images/devices/MR-SW-GROUND/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-GROUND שלב 3.5](images/devices/MR-SW-GROUND/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-GROUND שלב 3.6](images/devices/MR-SW-GROUND/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 180,190,200` | עושים את הבדיקה ב-VLANs של המחלקות (180,190,200). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-GROUND שלב 3.7](images/devices/MR-SW-GROUND/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 180
 ip address 192.168.180.244 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 180` | הממשק הווירטואלי של המתג ב-VLAN 180 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.180.244 255.255.255.0` | כתובת IP `192.168.180.244`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.180.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.180.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-GROUND שלב 3.8](images/devices/MR-SW-GROUND/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-GROUND שלב 3.9](images/devices/MR-SW-GROUND/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![MR-SW-GROUND נשמר](images/devices/MR-SW-GROUND/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 190 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-SW-GROUND בדיקה](images/devices/MR-SW-GROUND/c01-show_vlan_brief.png)

![MR-SW-GROUND בדיקה](images/devices/MR-SW-GROUND/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 17 מתוך 29: `MR-SW-SAT` (מתג 2960)

**מה זה:** מתג המחלקה של מצפה רמון עבור VLAN 200 SATELLITE-CTRL.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `MR-SW-DIST1` `FastEthernet0/3`
* `GigabitEthernet0/2` → `MR-SW-DIST2` `FastEthernet0/3`
* `FastEthernet0/1` → `MR-PC7` `FastEthernet0`
* `FastEthernet0/2` → `MR-PC8` `FastEthernet0`
* `FastEthernet0/3` → `MR-PC9` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `MR-SW-SAT` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של MR-SW-SAT חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-SW-SAT עלייה ראשונה](images/devices/MR-SW-SAT/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-SW-SAT](images/devices/MR-SW-SAT/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-SW-SAT במצב הגדרות](images/devices/MR-SW-SAT/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-SW-SAT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-SW-SAT` | נותנים למכשיר את השם `MR-SW-SAT`. ה-prompt משתנה ל-`MR-SW-SAT(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SAT שלב 3.1](images/devices/MR-SW-SAT/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain MR` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SAT שלב 3.2](images/devices/MR-SW-SAT/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SAT שלב 3.3](images/devices/MR-SW-SAT/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 200
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1 - 3` | בוחרים כמה פורטים בבת אחת (fa0/1 - 3). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 200` | מכניסים את הפורט(ים) ל-VLAN 200 (SATELLITE-CTRL). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SAT שלב 3.4](images/devices/MR-SW-SAT/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/4 - 24` | בוחרים כמה פורטים בבת אחת (fa0/4 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SAT שלב 3.5](images/devices/MR-SW-SAT/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SAT שלב 3.6](images/devices/MR-SW-SAT/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 180,190,200` | עושים את הבדיקה ב-VLANs של המחלקות (180,190,200). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SAT שלב 3.7](images/devices/MR-SW-SAT/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 180
 ip address 192.168.180.245 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 180` | הממשק הווירטואלי של המתג ב-VLAN 180 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.180.245 255.255.255.0` | כתובת IP `192.168.180.245`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.180.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.180.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SAT שלב 3.8](images/devices/MR-SW-SAT/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-SAT שלב 3.9](images/devices/MR-SW-SAT/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![MR-SW-SAT נשמר](images/devices/MR-SW-SAT/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 200 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-SW-SAT בדיקה](images/devices/MR-SW-SAT/c01-show_vlan_brief.png)

![MR-SW-SAT בדיקה](images/devices/MR-SW-SAT/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 18 מתוך 29: `MR-SW-SRV` (מתג 2960)

**מה זה:** מתג המחלקה של מצפה רמון עבור VLAN 210 SERVERS.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/1` → `MR-SW-DIST1` `FastEthernet0/4`
* `GigabitEthernet0/2` → `MR-SW-DIST2` `FastEthernet0/4`
* `FastEthernet0/1` → `MR-SRV` `FastEthernet0`

**1. פותחים אותו:** לוחצים על `MR-SW-SRV` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Switch>`.

*מה רואים ב-CLI של MR-SW-SRV חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-SW-SRV עלייה ראשונה](images/devices/MR-SW-SRV/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-SW-SRV](images/devices/MR-SW-SRV/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-SW-SRV במצב הגדרות](images/devices/MR-SW-SRV/02-config-mode.png)

עכשיו ה-prompt הוא `Switch(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-SW-SRV
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-SW-SRV` | נותנים למכשיר את השם `MR-SW-SRV`. ה-prompt משתנה ל-`MR-SW-SRV(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SRV שלב 3.1](images/devices/MR-SW-SRV/g01-basic.png)

**3.2 VTP: משתפים את ה-VLANs אוטומטית**

*למה:* במקום ליצור את ה-VLANs ביד על 6 מתגים, יוצרים אותם **פעם אחת** ב-DIST1 (שרת VTP); כל מתג אחר עם אותו VTP domain + סיסמה לומד אותם דרך ה-trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `vtp mode client` | המתג הזה הוא **לקוח** VTP: הוא לא יוצר VLANs, הוא **לומד** אותם מ-DIST1 דרך ה-trunk. |
| `vtp domain MR` | שם קבוצת ה-VTP. רק מתגים עם **אותו** domain חולקים VLANs. |
| `vtp password spacexVTP` | סיסמת VTP, כדי שמתג זר לא יוכל להוסיף או למחוק VLANs. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SRV שלב 3.2](images/devices/MR-SW-SRV/g02-vtp.png)

**3.3 פורטי trunk (כבלים שנושאים את כל ה-VLANs)**

*למה:* הפורטים האלה מתחברים למתגים אחרים או לנתב. הם חייבים לשאת את **כל** ה-VLANs, ולכן הם trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range gi0/1 - 2` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2). הפקודות הבאות חלות על כולם. |
| ` switchport mode trunk` | הופכים את הפורט(ים) ל-**trunk**: כבל אחד שנושא את **כל** ה-VLANs, וכל frame מסומן במספר ה-VLAN שלו (תג 802.1Q). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SRV שלב 3.3](images/devices/MR-SW-SRV/g03-trunk.png)

**3.4 פורטי המחלקה + port security**

*למה:* אלה הפורטים שאליהם מחוברים המחשבים (או השרת). כל אחד שייך ל-VLAN **אחד**. Port security, PortFast ו-BPDU Guard מגינים עליהם.

```
interface range fa0/1
 switchport mode access
 switchport access vlan 210
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/1` | בוחרים כמה פורטים בבת אחת (fa0/1). הפקודות הבאות חלות על כולם. |
| ` switchport mode access` | הופכים את הפורט(ים) לפורט **access**: למכשיר קצה אחד ב-VLAN אחד. |
| ` switchport access vlan 210` | מכניסים את הפורט(ים) ל-VLAN 210 (SERVERS). |
| ` switchport port-security` | מפעילים port security בפורטים האלה. |
| ` switchport port-security maximum 2` | לכל היותר 2 מכשירים שונים (כתובות MAC) יכולים להשתמש בפורט. |
| ` switchport port-security mac-address sticky` | המתג **לומד** לבד את כתובת ה-MAC של המחשב המחובר וזוכר אותה. |
| ` switchport port-security violation shutdown` | אם מחברים מכשיר אחר, הפורט נסגר (err-disabled). |
| ` spanning-tree portfast` | PortFast: פורט המחשב מתחיל לעבוד מיד במקום לחכות כ-30 שניות ל-STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: אם מישהו מחבר **מתג** לפורט של מחשב, הפורט נסגר (הגנה מפני לולאות/התקפות). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SRV שלב 3.4](images/devices/MR-SW-SRV/g04-access.png)

**3.5 סוגרים את הפורטים שלא בשימוש**

*למה:* פורטים שאף אחד לא משתמש בהם נסגרים, כדי שאף אחד לא יוכל לחבר מכשיר זר.

```
interface range fa0/2 - 24
 shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface range fa0/2 - 24` | בוחרים כמה פורטים בבת אחת (fa0/2 - 24). הפקודות הבאות חלות על כולם. |
| ` shutdown` | **מכבים** את הפורטים האלה. פורטים פתוחים שלא בשימוש הם סיכון אבטחה. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SRV שלב 3.5](images/devices/MR-SW-SRV/g05-unused.png)

**3.6 Spanning Tree (בלי לולאות)**

*למה:* לכל מתג מחלקה יש שני חיבורי uplink (ל-DIST1 ול-DIST2) = לולאה. Spanning Tree חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. אנחנו בוחרים את ה-root בעצמנו כדי שהתעבורה תזרום לכיוון הנתב הראשי. **למה uplink אחד נשאר כתום?** זה STP שחוסם אותו, וזה רגיל ונכון.

```
spanning-tree mode rapid-pvst
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `spanning-tree mode rapid-pvst` | משתמשים ב-Rapid PVST+, הגרסה המהירה של Spanning Tree (עץ אחד לכל VLAN). זה מונע לולאות בין הכבלים הכפולים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SRV שלב 3.6](images/devices/MR-SW-SRV/g06-stp.png)

**3.7 DHCP Snooping (חוסמים שרתי DHCP מזויפים)**

*למה:* רק שרת ה-DHCP האמיתי (מאחורי הפורטים המהימנים) רשאי לחלק כתובות. תלמיד שמביא נתב ביתי לא יוכל לחלק כתובות מזויפות.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range gi0/1 - 2 , fa0/1
 ip dhcp snooping trust
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip dhcp snooping` | מפעילים DHCP Snooping: המתג בודק כל הודעת DHCP. |
| `ip dhcp snooping vlan 180,190,200` | עושים את הבדיקה ב-VLANs של המחלקות (180,190,200). |
| `no ip dhcp snooping information option` | לא מוסיפים "option 82" לבקשות DHCP. איתו, ה-relay בנתב זורק את הבקשות ו-DHCP נכשל. |
| `interface range gi0/1 - 2 , fa0/1` | בוחרים כמה פורטים בבת אחת (gi0/1 - 2 , fa0/1). הפקודות הבאות חלות על כולם. |
| ` ip dhcp snooping trust` | הפורטים האלה **מהימנים** (trusted): תשובות DHCP יכולות להגיע מכאן (ה-uplinks לכיוון השרת, או השרת עצמו). כל שאר הפורטים יכולים רק לשלוח בקשות DHCP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SRV שלב 3.7](images/devices/MR-SW-SRV/g07-snoop.png)

**3.8 כתובת הניהול של המתג**

*למה:* המתג צריך כתובת IP משלו כדי שמנהל הרשת יוכל להתחבר אליו ב-SSH. היא נמצאת ב-VLAN של MANAGEMENT.

```
interface vlan 180
 ip address 192.168.180.246 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface vlan 180` | הממשק הווירטואלי של המתג ב-VLAN 180 (MANAGEMENT): "כרטיס הרשת" שלו לניהול. |
| ` ip address 192.168.180.246 255.255.255.0` | כתובת IP `192.168.180.246`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip default-gateway 192.168.180.254` | לאן המתג שולח תעבורה לרשתות אחרות: השער הווירטואלי של HSRP `192.168.180.254`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-SW-SRV שלב 3.8](images/devices/MR-SW-SRV/g08-mgmt.png)

**3.9 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 15` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 15). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-SRV שלב 3.9](images/devices/MR-SW-SRV/g09-ssh.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![MR-SW-SRV נשמר](images/devices/MR-SW-SRV/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show vlan brief` | הפורטים Fa0/1-3 (או Fa0/1 במתג השרת) ב-VLAN 210 |
| `show port-security` | הפורטים עם פעולת `Shutdown`, MaxSecureAddr 2 |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-SW-SRV בדיקה](images/devices/MR-SW-SRV/c01-show_vlan_brief.png)

![MR-SW-SRV בדיקה](images/devices/MR-SW-SRV/c02-show_port-security.png)

</details>

ואז `Ctrl + S`.

### נתבי תל אביב (MAIN + BKP)

#### מכשיר 19 מתוך 29: `TLV-R-MAIN` (נתב 1941)

**מה זה:** הנתב הראשי של תל אביב: השער (HSRP Active) של כל ה-VLANs של תל אביב.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/0` → `TLV-SW-DIST1` `GigabitEthernet0/1`
* `Serial0/0/0` → `TLV-R-EDGE` `Serial0/0/0`

**1. פותחים אותו:** לוחצים על `TLV-R-MAIN` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של TLV-R-MAIN חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-R-MAIN עלייה ראשונה](images/devices/TLV-R-MAIN/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-R-MAIN](images/devices/TLV-R-MAIN/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-R-MAIN במצב הגדרות](images/devices/TLV-R-MAIN/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-R-MAIN
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-R-MAIN` | נותנים למכשיר את השם `TLV-R-MAIN`. ה-prompt משתנה ל-`TLV-R-MAIN(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-MAIN שלב 3.1](images/devices/TLV-R-MAIN/g01-basic.png)

**3.2 Router-on-a-stick: תת-ממשק אחד לכל VLAN + HSRP + DHCP relay**

*למה:* לנתב יש **כבל אחד** למתגים, אבל הוא חייב להיות השער של **4** VLANs. מחלקים את הפורט ל-4 תת-ממשקים. MAIN ו-BKP חולקים את השער הווירטואלי `.254` עם **HSRP**, כך שאם MAIN נופל, BKP לוקח את מקומו בלי שהמחשבים מרגישים. `ip helper-address` מעביר את בקשות ה-DHCP של המחשבים לשרת.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.100
 description MANAGEMENT
 encapsulation dot1Q 100
 ip address 192.168.100.252 255.255.255.0
 standby 100 ip 192.168.100.254
 standby 100 priority 110
 standby 100 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.120
 description STARLINK-SALES
 encapsulation dot1Q 120
 ip address 192.168.120.252 255.255.255.0
 standby 120 ip 192.168.120.254
 standby 120 priority 110
 standby 120 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.140
 description CUSTOMER-SERVICE
 encapsulation dot1Q 140
 ip address 192.168.140.252 255.255.255.0
 standby 140 ip 192.168.140.254
 standby 140 priority 110
 standby 140 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.160
 description SERVERS
 encapsulation dot1Q 160
 ip address 192.168.160.252 255.255.255.0
 standby 160 ip 192.168.160.254
 standby 160 priority 110
 standby 160 preempt
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface gi0/0` | הפורט הפיזי לכיוון מתג ההפצה. הוא עצמו לא מקבל IP; תתי-הממשקים נושאים את כתובות ה-IP. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.100` | יוצרים **תת-ממשק** gi0/0.100 עבור VLAN 100 (MANAGEMENT). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description MANAGEMENT` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 100` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 100. |
| ` ip address 192.168.100.252 255.255.255.0` | כתובת IP `192.168.100.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 100 ip 192.168.100.254` | **HSRP**: כתובת השער הווירטואלי `192.168.100.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 100 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 100 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.160.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.120` | יוצרים **תת-ממשק** gi0/0.120 עבור VLAN 120 (STARLINK-SALES). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description STARLINK-SALES` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 120` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 120. |
| ` ip address 192.168.120.252 255.255.255.0` | כתובת IP `192.168.120.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 120 ip 192.168.120.254` | **HSRP**: כתובת השער הווירטואלי `192.168.120.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 120 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 120 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.160.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.140` | יוצרים **תת-ממשק** gi0/0.140 עבור VLAN 140 (CUSTOMER-SERVICE). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description CUSTOMER-SERVICE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 140` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 140. |
| ` ip address 192.168.140.252 255.255.255.0` | כתובת IP `192.168.140.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 140 ip 192.168.140.254` | **HSRP**: כתובת השער הווירטואלי `192.168.140.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 140 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 140 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.160.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.160` | יוצרים **תת-ממשק** gi0/0.160 עבור VLAN 160 (SERVERS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SERVERS` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 160` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 160. |
| ` ip address 192.168.160.252 255.255.255.0` | כתובת IP `192.168.160.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 160 ip 192.168.160.254` | **HSRP**: כתובת השער הווירטואלי `192.168.160.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 160 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 160 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-MAIN שלב 3.2](images/devices/TLV-R-MAIN/g02a-subif.png)

![TLV-R-MAIN שלב 3.2](images/devices/TLV-R-MAIN/g02b-subif.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to TLV-R-EDGE
 ip address 200.1.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to TLV-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.1.0.1 255.255.255.0` | כתובת IP `200.1.0.1`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-MAIN שלב 3.3](images/devices/TLV-R-MAIN/g03-wan.png)

**3.4 ACL: מחלקה מסוימת לא יכולה להגיע ל-VLAN של MANAGEMENT**

*למה:* מדיניות אבטחה: המחלקה הזו לא יכולה להגיע ל-VLAN של MANAGEMENT. כל השאר מותר.

```
ip access-list extended BLOCK-140-TO-MGMT
 deny ip 192.168.140.0 0.0.0.255 192.168.100.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.140
 ip access-group BLOCK-140-TO-MGMT in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip access-list extended BLOCK-140-TO-MGMT` | יוצרים **extended ACL** עם שם `BLOCK-140-TO-MGMT` (רשימה של חוקי אישור/חסימה). |
| ` deny ip 192.168.140.0 0.0.0.255 192.168.100.0 0.0.0.255` | חוסמים הכול מ-`192.168.140.0/24` אל `192.168.100.0/24` (מחלקה → MANAGEMENT). |
| ` permit ip any any` | מאשרים את כל השאר. (כל ACL מסתיים ב-"deny all" נסתר, ולכן השורה הזו חובה.) |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.140` | יוצרים **תת-ממשק** gi0/0.140 עבור VLAN 140 (CUSTOMER-SERVICE). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` ip access-group BLOCK-140-TO-MGMT in` | מחילים את ה-ACL על התעבורה **שנכנסת** לתת-הממשק הזה (מהמחשבים של המחלקה). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-MAIN שלב 3.4](images/devices/TLV-R-MAIN/g04-acl.png)

**3.5 ניתוב OSPF**

*למה:* OSPF מאפשר לנתבים לספר אחד לשני אילו רשתות הם מכירים, כך שכל נתב לומד אוטומטית את הדרך לכל רשת.

```
router ospf 1
 router-id 1.1.1.1
 network 192.168.100.0 0.0.0.255 area 0
 network 192.168.120.0 0.0.0.255 area 0
 network 192.168.140.0 0.0.0.255 area 0
 network 192.168.160.0 0.0.0.255 area 0
 network 200.1.0.0 0.0.0.255 area 0
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router ospf 1` | מפעילים OSPF, process מספר 1 (משמעות מקומית בלבד). |
| ` router-id 1.1.1.1` | השם של הנתב ב-OSPF הוא `1.1.1.1`. רואים אותו ב-`show ip ospf neighbor`. |
| ` network 192.168.100.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`192.168.100.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 192.168.120.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`192.168.120.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 192.168.140.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`192.168.140.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 192.168.160.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`192.168.160.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 200.1.0.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`200.1.0.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-MAIN שלב 3.5](images/devices/TLV-R-MAIN/g05-ospf.png)

**3.6 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-R-MAIN שלב 3.6](images/devices/TLV-R-MAIN/g06-ssh.png)

**3.7 AAA + RADIUS + חוקי SSH (מי יכול להתחבר, ומאיפה)**

*למה:* מנהלי הרשת מתחברים עם משתמש ששמור על **שרת ה-RADIUS** (ניהול מרכזי: מוסיפים/מוחקים מנהל במקום אחד). אם השרת לא זמין, המשתמש המקומי עובד. SSH מותר רק מה-VLAN של MANAGEMENT.

```
aaa new-model
radius-server host 192.168.160.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.100.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `aaa new-model` | מפעילים AAA (Authentication, Authorization, Accounting): שליטה מרכזית בהתחברויות. |
| `radius-server host 192.168.160.1 key spacexRAD` | שרת ה-RADIUS הוא שרת הסניף `192.168.160.1`, עם המפתח המשותף `spacexRAD`. |
| `aaa authentication login default group radius local` | התחברויות מרחוק: קודם שואלים את **שרת ה-RADIUS**; אם הוא לא עונה, משתמשים במשתמש **המקומי**. |
| `aaa authentication login CONSOLE local` | רשימה בשם `CONSOLE` שמשתמשת רק במשתמש המקומי, כדי שאף פעם לא ננעלים מחוץ ל-console. |
| `aaa authorization exec default group radius local` | שואלים את RADIUS גם אילו הרשאות המשתמש מקבל. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | הערה בתוך ה-ACL. |
| `access-list 10 permit 192.168.100.0 0.0.0.255` | Standard ACL 10: מאשר את ה-VLAN של MANAGEMENT `192.168.100.0/24`. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` login authentication CONSOLE` | ה-console משתמש ברשימת ה-AAA `CONSOLE` (משתמש מקומי `admin`). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login authentication default` | התחברות מרחוק משתמשת ברשימת ה-AAA `default` (קודם שרת RADIUS, ואז מקומי). |
| ` access-class 10 in` | רק כתובות שמאושרות ב-access-list 10 (ה-VLAN של MANAGEMENT) יכולות לפתוח SSH. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-MAIN שלב 3.7](images/devices/TLV-R-MAIN/g07-aaa.png)

**3.8 זמן (NTP) ויומנים (Syslog)**

*למה:* כל המכשירים לוקחים את אותה שעה נכונה מהשרת (צריך את זה ליומנים), ושולחים את ההודעות שלהם לשרת ה-Syslog.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.160.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.160.1
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | מפתח NTP מספר 1 עם הסיסמה `spacexNTP` (כדי שאי אפשר יהיה להשתמש בשרת זמן מזויף). |
| `ntp authenticate` | דורשים אימות (authentication) ל-NTP. |
| `ntp trusted-key 1` | מפתח 1 מהימן. |
| `ntp server 192.168.160.1 key 1` | לוקחים את השעה משרת הסניף `192.168.160.1`, עם מפתח 1. |
| `ntp update-calendar` | מעדכנים גם את שעון החומרה. |
| `service timestamps log datetime msec` | מוסיפים תאריך ושעה לכל הודעת יומן. |
| `logging host 192.168.160.1` | שולחים את כל הודעות היומן לשרת ה-Syslog `192.168.160.1`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-MAIN שלב 3.8](images/devices/TLV-R-MAIN/g08-ntp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Username:` → `admin`, `Password:` → `spacexADM1`; ואז `enable` → `spacexEN1`.

![TLV-R-MAIN נשמר](images/devices/TLV-R-MAIN/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show ip interface brief` | כל `GigabitEthernet0/0.x` תתי-הממשקים `up up`; Serial0/0/0 `up up` אחרי שה-EDGE מוגדר |
| `show standby brief` | אחרי ש-BKP מוגדר: `Active` בכל 4 הקבוצות, Virtual IP `.254` |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-R-MAIN בדיקה](images/devices/TLV-R-MAIN/c01-show_ip_interface_brief.png)

![TLV-R-MAIN בדיקה](images/devices/TLV-R-MAIN/c02-show_standby_brief.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 20 מתוך 29: `TLV-R-BKP` (נתב 1941)

**מה זה:** נתב הגיבוי של תל אביב (HSRP Standby). לוקח את מקומו של MAIN אם הוא נופל.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/0` → `TLV-SW-DIST2` `GigabitEthernet0/1`
* `Serial0/0/0` → `TLV-R-EDGE` `Serial0/0/1`

**1. פותחים אותו:** לוחצים על `TLV-R-BKP` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של TLV-R-BKP חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-R-BKP עלייה ראשונה](images/devices/TLV-R-BKP/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-R-BKP](images/devices/TLV-R-BKP/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-R-BKP במצב הגדרות](images/devices/TLV-R-BKP/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-R-BKP
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-R-BKP` | נותנים למכשיר את השם `TLV-R-BKP`. ה-prompt משתנה ל-`TLV-R-BKP(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-BKP שלב 3.1](images/devices/TLV-R-BKP/g01-basic.png)

**3.2 Router-on-a-stick: תת-ממשק אחד לכל VLAN + HSRP + DHCP relay**

*למה:* לנתב יש **כבל אחד** למתגים, אבל הוא חייב להיות השער של **4** VLANs. מחלקים את הפורט ל-4 תת-ממשקים. MAIN ו-BKP חולקים את השער הווירטואלי `.254` עם **HSRP**, כך שאם MAIN נופל, BKP לוקח את מקומו בלי שהמחשבים מרגישים. `ip helper-address` מעביר את בקשות ה-DHCP של המחשבים לשרת.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.100
 description MANAGEMENT
 encapsulation dot1Q 100
 ip address 192.168.100.253 255.255.255.0
 standby 100 ip 192.168.100.254
 standby 100 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.120
 description STARLINK-SALES
 encapsulation dot1Q 120
 ip address 192.168.120.253 255.255.255.0
 standby 120 ip 192.168.120.254
 standby 120 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.140
 description CUSTOMER-SERVICE
 encapsulation dot1Q 140
 ip address 192.168.140.253 255.255.255.0
 standby 140 ip 192.168.140.254
 standby 140 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.160
 description SERVERS
 encapsulation dot1Q 160
 ip address 192.168.160.253 255.255.255.0
 standby 160 ip 192.168.160.254
 standby 160 preempt
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface gi0/0` | הפורט הפיזי לכיוון מתג ההפצה. הוא עצמו לא מקבל IP; תתי-הממשקים נושאים את כתובות ה-IP. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.100` | יוצרים **תת-ממשק** gi0/0.100 עבור VLAN 100 (MANAGEMENT). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description MANAGEMENT` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 100` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 100. |
| ` ip address 192.168.100.253 255.255.255.0` | כתובת IP `192.168.100.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 100 ip 192.168.100.254` | **HSRP**: כתובת השער הווירטואלי `192.168.100.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 100 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.160.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.120` | יוצרים **תת-ממשק** gi0/0.120 עבור VLAN 120 (STARLINK-SALES). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description STARLINK-SALES` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 120` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 120. |
| ` ip address 192.168.120.253 255.255.255.0` | כתובת IP `192.168.120.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 120 ip 192.168.120.254` | **HSRP**: כתובת השער הווירטואלי `192.168.120.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 120 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.160.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.140` | יוצרים **תת-ממשק** gi0/0.140 עבור VLAN 140 (CUSTOMER-SERVICE). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description CUSTOMER-SERVICE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 140` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 140. |
| ` ip address 192.168.140.253 255.255.255.0` | כתובת IP `192.168.140.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 140 ip 192.168.140.254` | **HSRP**: כתובת השער הווירטואלי `192.168.140.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 140 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.160.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.160` | יוצרים **תת-ממשק** gi0/0.160 עבור VLAN 160 (SERVERS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SERVERS` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 160` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 160. |
| ` ip address 192.168.160.253 255.255.255.0` | כתובת IP `192.168.160.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 160 ip 192.168.160.254` | **HSRP**: כתובת השער הווירטואלי `192.168.160.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 160 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-BKP שלב 3.2](images/devices/TLV-R-BKP/g02a-subif.png)

![TLV-R-BKP שלב 3.2](images/devices/TLV-R-BKP/g02b-subif.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to TLV-R-EDGE
 ip address 200.2.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to TLV-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.2.0.1 255.255.255.0` | כתובת IP `200.2.0.1`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-BKP שלב 3.3](images/devices/TLV-R-BKP/g03-wan.png)

**3.4 ACL: מחלקה מסוימת לא יכולה להגיע ל-VLAN של MANAGEMENT**

*למה:* מדיניות אבטחה: המחלקה הזו לא יכולה להגיע ל-VLAN של MANAGEMENT. כל השאר מותר.

```
ip access-list extended BLOCK-140-TO-MGMT
 deny ip 192.168.140.0 0.0.0.255 192.168.100.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.140
 ip access-group BLOCK-140-TO-MGMT in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip access-list extended BLOCK-140-TO-MGMT` | יוצרים **extended ACL** עם שם `BLOCK-140-TO-MGMT` (רשימה של חוקי אישור/חסימה). |
| ` deny ip 192.168.140.0 0.0.0.255 192.168.100.0 0.0.0.255` | חוסמים הכול מ-`192.168.140.0/24` אל `192.168.100.0/24` (מחלקה → MANAGEMENT). |
| ` permit ip any any` | מאשרים את כל השאר. (כל ACL מסתיים ב-"deny all" נסתר, ולכן השורה הזו חובה.) |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.140` | יוצרים **תת-ממשק** gi0/0.140 עבור VLAN 140 (CUSTOMER-SERVICE). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` ip access-group BLOCK-140-TO-MGMT in` | מחילים את ה-ACL על התעבורה **שנכנסת** לתת-הממשק הזה (מהמחשבים של המחלקה). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-BKP שלב 3.4](images/devices/TLV-R-BKP/g04-acl.png)

**3.5 ניתוב OSPF**

*למה:* OSPF מאפשר לנתבים לספר אחד לשני אילו רשתות הם מכירים, כך שכל נתב לומד אוטומטית את הדרך לכל רשת.

```
router ospf 1
 router-id 1.1.1.2
 network 192.168.100.0 0.0.0.255 area 0
 network 192.168.120.0 0.0.0.255 area 0
 network 192.168.140.0 0.0.0.255 area 0
 network 192.168.160.0 0.0.0.255 area 0
 network 200.2.0.0 0.0.0.255 area 0
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router ospf 1` | מפעילים OSPF, process מספר 1 (משמעות מקומית בלבד). |
| ` router-id 1.1.1.2` | השם של הנתב ב-OSPF הוא `1.1.1.2`. רואים אותו ב-`show ip ospf neighbor`. |
| ` network 192.168.100.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`192.168.100.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 192.168.120.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`192.168.120.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 192.168.140.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`192.168.140.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 192.168.160.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`192.168.160.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 200.2.0.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`200.2.0.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-BKP שלב 3.5](images/devices/TLV-R-BKP/g05-ospf.png)

**3.6 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-R-BKP שלב 3.6](images/devices/TLV-R-BKP/g06-ssh.png)

**3.7 AAA + RADIUS + חוקי SSH (מי יכול להתחבר, ומאיפה)**

*למה:* מנהלי הרשת מתחברים עם משתמש ששמור על **שרת ה-RADIUS** (ניהול מרכזי: מוסיפים/מוחקים מנהל במקום אחד). אם השרת לא זמין, המשתמש המקומי עובד. SSH מותר רק מה-VLAN של MANAGEMENT.

```
aaa new-model
radius-server host 192.168.160.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.100.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `aaa new-model` | מפעילים AAA (Authentication, Authorization, Accounting): שליטה מרכזית בהתחברויות. |
| `radius-server host 192.168.160.1 key spacexRAD` | שרת ה-RADIUS הוא שרת הסניף `192.168.160.1`, עם המפתח המשותף `spacexRAD`. |
| `aaa authentication login default group radius local` | התחברויות מרחוק: קודם שואלים את **שרת ה-RADIUS**; אם הוא לא עונה, משתמשים במשתמש **המקומי**. |
| `aaa authentication login CONSOLE local` | רשימה בשם `CONSOLE` שמשתמשת רק במשתמש המקומי, כדי שאף פעם לא ננעלים מחוץ ל-console. |
| `aaa authorization exec default group radius local` | שואלים את RADIUS גם אילו הרשאות המשתמש מקבל. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | הערה בתוך ה-ACL. |
| `access-list 10 permit 192.168.100.0 0.0.0.255` | Standard ACL 10: מאשר את ה-VLAN של MANAGEMENT `192.168.100.0/24`. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` login authentication CONSOLE` | ה-console משתמש ברשימת ה-AAA `CONSOLE` (משתמש מקומי `admin`). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login authentication default` | התחברות מרחוק משתמשת ברשימת ה-AAA `default` (קודם שרת RADIUS, ואז מקומי). |
| ` access-class 10 in` | רק כתובות שמאושרות ב-access-list 10 (ה-VLAN של MANAGEMENT) יכולות לפתוח SSH. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-BKP שלב 3.7](images/devices/TLV-R-BKP/g07-aaa.png)

**3.8 זמן (NTP) ויומנים (Syslog)**

*למה:* כל המכשירים לוקחים את אותה שעה נכונה מהשרת (צריך את זה ליומנים), ושולחים את ההודעות שלהם לשרת ה-Syslog.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.160.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.160.1
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | מפתח NTP מספר 1 עם הסיסמה `spacexNTP` (כדי שאי אפשר יהיה להשתמש בשרת זמן מזויף). |
| `ntp authenticate` | דורשים אימות (authentication) ל-NTP. |
| `ntp trusted-key 1` | מפתח 1 מהימן. |
| `ntp server 192.168.160.1 key 1` | לוקחים את השעה משרת הסניף `192.168.160.1`, עם מפתח 1. |
| `ntp update-calendar` | מעדכנים גם את שעון החומרה. |
| `service timestamps log datetime msec` | מוסיפים תאריך ושעה לכל הודעת יומן. |
| `logging host 192.168.160.1` | שולחים את כל הודעות היומן לשרת ה-Syslog `192.168.160.1`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-BKP שלב 3.8](images/devices/TLV-R-BKP/g08-ntp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Username:` → `admin`, `Password:` → `spacexADM1`; ואז `enable` → `spacexEN1`.

![TLV-R-BKP נשמר](images/devices/TLV-R-BKP/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show standby brief` | `Standby` בכל 4 הקבוצות; Active = `.252` (MAIN) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-R-BKP בדיקה](images/devices/TLV-R-BKP/c01-show_standby_brief.png)

</details>

ואז `Ctrl + S`.

### נתבי יקנעם (MAIN + BKP)

#### מכשיר 21 מתוך 29: `YOK-R-MAIN` (נתב 1941)

**מה זה:** הנתב הראשי של יקנעם: השער (HSRP Active) של כל ה-VLANs של יקנעם.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/0` → `YOK-SW-DIST1` `GigabitEthernet0/1`
* `Serial0/0/0` → `YOK-R-EDGE` `Serial0/0/0`
* `GigabitEthernet0/1` → `YOK-ASA` `GigabitEthernet1/2`

**1. פותחים אותו:** לוחצים על `YOK-R-MAIN` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של YOK-R-MAIN חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-R-MAIN עלייה ראשונה](images/devices/YOK-R-MAIN/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-R-MAIN](images/devices/YOK-R-MAIN/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-R-MAIN במצב הגדרות](images/devices/YOK-R-MAIN/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-R-MAIN
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-R-MAIN` | נותנים למכשיר את השם `YOK-R-MAIN`. ה-prompt משתנה ל-`YOK-R-MAIN(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.1](images/devices/YOK-R-MAIN/g01-basic.png)

**3.2 Router-on-a-stick: תת-ממשק אחד לכל VLAN + HSRP + DHCP relay**

*למה:* לנתב יש **כבל אחד** למתגים, אבל הוא חייב להיות השער של **4** VLANs. מחלקים את הפורט ל-4 תת-ממשקים. MAIN ו-BKP חולקים את השער הווירטואלי `.254` עם **HSRP**, כך שאם MAIN נופל, BKP לוקח את מקומו בלי שהמחשבים מרגישים. `ip helper-address` מעביר את בקשות ה-DHCP של המחשבים לשרת.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.10
 description MANAGEMENT
 encapsulation dot1Q 10
 ip address 192.168.10.252 255.255.255.0
 standby 10 ip 192.168.10.254
 standby 10 priority 110
 standby 10 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.11
 description SOFTWARE-ENG
 encapsulation dot1Q 11
 ip address 192.168.11.252 255.255.255.0
 standby 11 ip 192.168.11.254
 standby 11 priority 110
 standby 11 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.12
 description AVIONICS
 encapsulation dot1Q 12
 ip address 192.168.12.252 255.255.255.0
 standby 12 ip 192.168.12.254
 standby 12 priority 110
 standby 12 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.13
 description SERVERS
 encapsulation dot1Q 13
 ip address 192.168.13.252 255.255.255.0
 standby 13 ip 192.168.13.254
 standby 13 priority 110
 standby 13 preempt
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface gi0/0` | הפורט הפיזי לכיוון מתג ההפצה. הוא עצמו לא מקבל IP; תתי-הממשקים נושאים את כתובות ה-IP. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.10` | יוצרים **תת-ממשק** gi0/0.10 עבור VLAN 10 (MANAGEMENT). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description MANAGEMENT` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 10` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 10. |
| ` ip address 192.168.10.252 255.255.255.0` | כתובת IP `192.168.10.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 10 ip 192.168.10.254` | **HSRP**: כתובת השער הווירטואלי `192.168.10.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 10 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 10 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.13.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.11` | יוצרים **תת-ממשק** gi0/0.11 עבור VLAN 11 (SOFTWARE-ENG). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SOFTWARE-ENG` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 11` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 11. |
| ` ip address 192.168.11.252 255.255.255.0` | כתובת IP `192.168.11.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 11 ip 192.168.11.254` | **HSRP**: כתובת השער הווירטואלי `192.168.11.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 11 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 11 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.13.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.12` | יוצרים **תת-ממשק** gi0/0.12 עבור VLAN 12 (AVIONICS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description AVIONICS` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 12` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 12. |
| ` ip address 192.168.12.252 255.255.255.0` | כתובת IP `192.168.12.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 12 ip 192.168.12.254` | **HSRP**: כתובת השער הווירטואלי `192.168.12.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 12 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 12 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.13.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.13` | יוצרים **תת-ממשק** gi0/0.13 עבור VLAN 13 (SERVERS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SERVERS` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 13` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 13. |
| ` ip address 192.168.13.252 255.255.255.0` | כתובת IP `192.168.13.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 13 ip 192.168.13.254` | **HSRP**: כתובת השער הווירטואלי `192.168.13.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 13 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 13 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.2](images/devices/YOK-R-MAIN/g02a-subif.png)

![YOK-R-MAIN שלב 3.2](images/devices/YOK-R-MAIN/g02b-subif.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to YOK-R-EDGE
 ip address 200.5.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to YOK-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.5.0.1 255.255.255.0` | כתובת IP `200.5.0.1`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.3](images/devices/YOK-R-MAIN/g03-wan.png)

**3.4 ACL: מחלקה מסוימת לא יכולה להגיע ל-VLAN של MANAGEMENT**

*למה:* מדיניות אבטחה: המחלקה הזו לא יכולה להגיע ל-VLAN של MANAGEMENT. כל השאר מותר.

```
ip access-list extended BLOCK-12-TO-MGMT
 deny ip 192.168.12.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.12
 ip access-group BLOCK-12-TO-MGMT in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip access-list extended BLOCK-12-TO-MGMT` | יוצרים **extended ACL** עם שם `BLOCK-12-TO-MGMT` (רשימה של חוקי אישור/חסימה). |
| ` deny ip 192.168.12.0 0.0.0.255 192.168.10.0 0.0.0.255` | חוסמים הכול מ-`192.168.12.0/24` אל `192.168.10.0/24` (מחלקה → MANAGEMENT). |
| ` permit ip any any` | מאשרים את כל השאר. (כל ACL מסתיים ב-"deny all" נסתר, ולכן השורה הזו חובה.) |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.12` | יוצרים **תת-ממשק** gi0/0.12 עבור VLAN 12 (AVIONICS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` ip access-group BLOCK-12-TO-MGMT in` | מחילים את ה-ACL על התעבורה **שנכנסת** לתת-הממשק הזה (מהמחשבים של המחלקה). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.4](images/devices/YOK-R-MAIN/g04-acl.png)

**3.5 ניתוב EIGRP**

*למה:* ביקנעם משתמשים ב-EIGRP (פרוטוקול הניתוב של Cisco) במקום OSPF, כמו שכתוב בהצעה שלך.

```
router eigrp 20
 network 192.168.10.0 0.0.0.255
 network 192.168.11.0 0.0.0.255
 network 192.168.12.0 0.0.0.255
 network 192.168.13.0 0.0.0.255
 network 200.5.0.0 0.0.0.255
 no auto-summary
 network 10.10.10.0 0.0.0.255
 redistribute static
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router eigrp 20` | מפעילים EIGRP, autonomous system 20. כל הנתבים של יקנעם חייבים להשתמש באותו מספר. |
| ` network 192.168.10.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`192.168.10.0/24`. |
| ` network 192.168.11.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`192.168.11.0/24`. |
| ` network 192.168.12.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`192.168.12.0/24`. |
| ` network 192.168.13.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`192.168.13.0/24`. |
| ` network 200.5.0.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`200.5.0.0/24`. |
| ` no auto-summary` | לא מסכמים רשתות לפי גבולות ה-class (נדרש לניתוב נכון). |
| ` network 10.10.10.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`10.10.10.0/24`. |
| ` redistribute static` | מפרסמים את ה-default route הסטטי (ל-ASA) לשאר הנתבים של יקנעם. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.5](images/devices/YOK-R-MAIN/g05-eigrp.png)

**3.6 פורט לכיוון חומת האש ASA**

*למה:* ביקנעם האינטרנט עובר דרך חומת האש ASA, לא דרך נתב ה-EDGE.

```
interface gi0/1
 description to YOK-ASA inside
 ip address 10.10.10.2 255.255.255.0
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface gi0/1` | פורט לכיוון חומת האש ASA. |
| ` description to YOK-ASA inside` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 10.10.10.2 255.255.255.0` | כתובת IP `10.10.10.2`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.6](images/devices/YOK-R-MAIN/g06-toasa.png)

**3.7 Default route (הדרך לאינטרנט)**

*למה:* כל חבילה ליעד לא מוכר (= האינטרנט) הולכת לפי ה-default route.

```
ip route 0.0.0.0 0.0.0.0 10.10.10.1
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip route 0.0.0.0 0.0.0.0 10.10.10.1` | **Default route**: כל מה שלא מוכר (האינטרנט) הולך ל-`10.10.10.1`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.7](images/devices/YOK-R-MAIN/g07-default.png)

**3.8 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-R-MAIN שלב 3.8](images/devices/YOK-R-MAIN/g08-ssh.png)

**3.9 AAA + RADIUS + חוקי SSH (מי יכול להתחבר, ומאיפה)**

*למה:* מנהלי הרשת מתחברים עם משתמש ששמור על **שרת ה-RADIUS** (ניהול מרכזי: מוסיפים/מוחקים מנהל במקום אחד). אם השרת לא זמין, המשתמש המקומי עובד. SSH מותר רק מה-VLAN של MANAGEMENT.

```
aaa new-model
radius-server host 192.168.13.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.10.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `aaa new-model` | מפעילים AAA (Authentication, Authorization, Accounting): שליטה מרכזית בהתחברויות. |
| `radius-server host 192.168.13.1 key spacexRAD` | שרת ה-RADIUS הוא שרת הסניף `192.168.13.1`, עם המפתח המשותף `spacexRAD`. |
| `aaa authentication login default group radius local` | התחברויות מרחוק: קודם שואלים את **שרת ה-RADIUS**; אם הוא לא עונה, משתמשים במשתמש **המקומי**. |
| `aaa authentication login CONSOLE local` | רשימה בשם `CONSOLE` שמשתמשת רק במשתמש המקומי, כדי שאף פעם לא ננעלים מחוץ ל-console. |
| `aaa authorization exec default group radius local` | שואלים את RADIUS גם אילו הרשאות המשתמש מקבל. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | הערה בתוך ה-ACL. |
| `access-list 10 permit 192.168.10.0 0.0.0.255` | Standard ACL 10: מאשר את ה-VLAN של MANAGEMENT `192.168.10.0/24`. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` login authentication CONSOLE` | ה-console משתמש ברשימת ה-AAA `CONSOLE` (משתמש מקומי `admin`). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login authentication default` | התחברות מרחוק משתמשת ברשימת ה-AAA `default` (קודם שרת RADIUS, ואז מקומי). |
| ` access-class 10 in` | רק כתובות שמאושרות ב-access-list 10 (ה-VLAN של MANAGEMENT) יכולות לפתוח SSH. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.9](images/devices/YOK-R-MAIN/g09-aaa.png)

**3.10 זמן (NTP) ויומנים (Syslog)**

*למה:* כל המכשירים לוקחים את אותה שעה נכונה מהשרת (צריך את זה ליומנים), ושולחים את ההודעות שלהם לשרת ה-Syslog.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.13.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.13.1
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | מפתח NTP מספר 1 עם הסיסמה `spacexNTP` (כדי שאי אפשר יהיה להשתמש בשרת זמן מזויף). |
| `ntp authenticate` | דורשים אימות (authentication) ל-NTP. |
| `ntp trusted-key 1` | מפתח 1 מהימן. |
| `ntp server 192.168.13.1 key 1` | לוקחים את השעה משרת הסניף `192.168.13.1`, עם מפתח 1. |
| `ntp update-calendar` | מעדכנים גם את שעון החומרה. |
| `service timestamps log datetime msec` | מוסיפים תאריך ושעה לכל הודעת יומן. |
| `logging host 192.168.13.1` | שולחים את כל הודעות היומן לשרת ה-Syslog `192.168.13.1`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-MAIN שלב 3.10](images/devices/YOK-R-MAIN/g10-ntp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Username:` → `admin`, `Password:` → `spacexADM1`; ואז `enable` → `spacexEN1`.

![YOK-R-MAIN נשמר](images/devices/YOK-R-MAIN/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show ip interface brief` | כל `GigabitEthernet0/0.x` תתי-הממשקים `up up`; Serial0/0/0 `up up` אחרי שה-EDGE מוגדר |
| `show standby brief` | אחרי ש-BKP מוגדר: `Active` בכל 4 הקבוצות, Virtual IP `.254` |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-R-MAIN בדיקה](images/devices/YOK-R-MAIN/c01-show_ip_interface_brief.png)

![YOK-R-MAIN בדיקה](images/devices/YOK-R-MAIN/c02-show_standby_brief.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 22 מתוך 29: `YOK-R-BKP` (נתב 1941)

**מה זה:** נתב הגיבוי של יקנעם (HSRP Standby). לוקח את מקומו של MAIN אם הוא נופל.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/0` → `YOK-MLS-CORE` `GigabitEthernet0/1`
* `Serial0/0/0` → `YOK-R-EDGE` `Serial0/0/1`

**1. פותחים אותו:** לוחצים על `YOK-R-BKP` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של YOK-R-BKP חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-R-BKP עלייה ראשונה](images/devices/YOK-R-BKP/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-R-BKP](images/devices/YOK-R-BKP/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-R-BKP במצב הגדרות](images/devices/YOK-R-BKP/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-R-BKP
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-R-BKP` | נותנים למכשיר את השם `YOK-R-BKP`. ה-prompt משתנה ל-`YOK-R-BKP(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-BKP שלב 3.1](images/devices/YOK-R-BKP/g01-basic.png)

**3.2 Router-on-a-stick: תת-ממשק אחד לכל VLAN + HSRP + DHCP relay**

*למה:* לנתב יש **כבל אחד** למתגים, אבל הוא חייב להיות השער של **4** VLANs. מחלקים את הפורט ל-4 תת-ממשקים. MAIN ו-BKP חולקים את השער הווירטואלי `.254` עם **HSRP**, כך שאם MAIN נופל, BKP לוקח את מקומו בלי שהמחשבים מרגישים. `ip helper-address` מעביר את בקשות ה-DHCP של המחשבים לשרת.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.10
 description MANAGEMENT
 encapsulation dot1Q 10
 ip address 192.168.10.253 255.255.255.0
 standby 10 ip 192.168.10.254
 standby 10 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.11
 description SOFTWARE-ENG
 encapsulation dot1Q 11
 ip address 192.168.11.253 255.255.255.0
 standby 11 ip 192.168.11.254
 standby 11 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.12
 description AVIONICS
 encapsulation dot1Q 12
 ip address 192.168.12.253 255.255.255.0
 standby 12 ip 192.168.12.254
 standby 12 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.13
 description SERVERS
 encapsulation dot1Q 13
 ip address 192.168.13.253 255.255.255.0
 standby 13 ip 192.168.13.254
 standby 13 preempt
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface gi0/0` | הפורט הפיזי לכיוון מתג ההפצה. הוא עצמו לא מקבל IP; תתי-הממשקים נושאים את כתובות ה-IP. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.10` | יוצרים **תת-ממשק** gi0/0.10 עבור VLAN 10 (MANAGEMENT). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description MANAGEMENT` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 10` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 10. |
| ` ip address 192.168.10.253 255.255.255.0` | כתובת IP `192.168.10.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 10 ip 192.168.10.254` | **HSRP**: כתובת השער הווירטואלי `192.168.10.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 10 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.13.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.11` | יוצרים **תת-ממשק** gi0/0.11 עבור VLAN 11 (SOFTWARE-ENG). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SOFTWARE-ENG` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 11` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 11. |
| ` ip address 192.168.11.253 255.255.255.0` | כתובת IP `192.168.11.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 11 ip 192.168.11.254` | **HSRP**: כתובת השער הווירטואלי `192.168.11.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 11 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.13.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.12` | יוצרים **תת-ממשק** gi0/0.12 עבור VLAN 12 (AVIONICS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description AVIONICS` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 12` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 12. |
| ` ip address 192.168.12.253 255.255.255.0` | כתובת IP `192.168.12.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 12 ip 192.168.12.254` | **HSRP**: כתובת השער הווירטואלי `192.168.12.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 12 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.13.1` (נתבים לא מעבירים broadcast). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.13` | יוצרים **תת-ממשק** gi0/0.13 עבור VLAN 13 (SERVERS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SERVERS` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 13` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 13. |
| ` ip address 192.168.13.253 255.255.255.0` | כתובת IP `192.168.13.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 13 ip 192.168.13.254` | **HSRP**: כתובת השער הווירטואלי `192.168.13.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 13 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-BKP שלב 3.2](images/devices/YOK-R-BKP/g02a-subif.png)

![YOK-R-BKP שלב 3.2](images/devices/YOK-R-BKP/g02b-subif.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to YOK-R-EDGE
 ip address 200.6.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to YOK-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.6.0.1 255.255.255.0` | כתובת IP `200.6.0.1`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-BKP שלב 3.3](images/devices/YOK-R-BKP/g03-wan.png)

**3.4 ACL: מחלקה מסוימת לא יכולה להגיע ל-VLAN של MANAGEMENT**

*למה:* מדיניות אבטחה: המחלקה הזו לא יכולה להגיע ל-VLAN של MANAGEMENT. כל השאר מותר.

```
ip access-list extended BLOCK-12-TO-MGMT
 deny ip 192.168.12.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.12
 ip access-group BLOCK-12-TO-MGMT in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip access-list extended BLOCK-12-TO-MGMT` | יוצרים **extended ACL** עם שם `BLOCK-12-TO-MGMT` (רשימה של חוקי אישור/חסימה). |
| ` deny ip 192.168.12.0 0.0.0.255 192.168.10.0 0.0.0.255` | חוסמים הכול מ-`192.168.12.0/24` אל `192.168.10.0/24` (מחלקה → MANAGEMENT). |
| ` permit ip any any` | מאשרים את כל השאר. (כל ACL מסתיים ב-"deny all" נסתר, ולכן השורה הזו חובה.) |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.12` | יוצרים **תת-ממשק** gi0/0.12 עבור VLAN 12 (AVIONICS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` ip access-group BLOCK-12-TO-MGMT in` | מחילים את ה-ACL על התעבורה **שנכנסת** לתת-הממשק הזה (מהמחשבים של המחלקה). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-BKP שלב 3.4](images/devices/YOK-R-BKP/g04-acl.png)

**3.5 ניתוב EIGRP**

*למה:* ביקנעם משתמשים ב-EIGRP (פרוטוקול הניתוב של Cisco) במקום OSPF, כמו שכתוב בהצעה שלך.

```
router eigrp 20
 network 192.168.10.0 0.0.0.255
 network 192.168.11.0 0.0.0.255
 network 192.168.12.0 0.0.0.255
 network 192.168.13.0 0.0.0.255
 network 200.6.0.0 0.0.0.255
 no auto-summary
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router eigrp 20` | מפעילים EIGRP, autonomous system 20. כל הנתבים של יקנעם חייבים להשתמש באותו מספר. |
| ` network 192.168.10.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`192.168.10.0/24`. |
| ` network 192.168.11.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`192.168.11.0/24`. |
| ` network 192.168.12.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`192.168.12.0/24`. |
| ` network 192.168.13.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`192.168.13.0/24`. |
| ` network 200.6.0.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`200.6.0.0/24`. |
| ` no auto-summary` | לא מסכמים רשתות לפי גבולות ה-class (נדרש לניתוב נכון). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-BKP שלב 3.5](images/devices/YOK-R-BKP/g05-eigrp.png)

**3.6 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-R-BKP שלב 3.6](images/devices/YOK-R-BKP/g06-ssh.png)

**3.7 AAA + RADIUS + חוקי SSH (מי יכול להתחבר, ומאיפה)**

*למה:* מנהלי הרשת מתחברים עם משתמש ששמור על **שרת ה-RADIUS** (ניהול מרכזי: מוסיפים/מוחקים מנהל במקום אחד). אם השרת לא זמין, המשתמש המקומי עובד. SSH מותר רק מה-VLAN של MANAGEMENT.

```
aaa new-model
radius-server host 192.168.13.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.10.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `aaa new-model` | מפעילים AAA (Authentication, Authorization, Accounting): שליטה מרכזית בהתחברויות. |
| `radius-server host 192.168.13.1 key spacexRAD` | שרת ה-RADIUS הוא שרת הסניף `192.168.13.1`, עם המפתח המשותף `spacexRAD`. |
| `aaa authentication login default group radius local` | התחברויות מרחוק: קודם שואלים את **שרת ה-RADIUS**; אם הוא לא עונה, משתמשים במשתמש **המקומי**. |
| `aaa authentication login CONSOLE local` | רשימה בשם `CONSOLE` שמשתמשת רק במשתמש המקומי, כדי שאף פעם לא ננעלים מחוץ ל-console. |
| `aaa authorization exec default group radius local` | שואלים את RADIUS גם אילו הרשאות המשתמש מקבל. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | הערה בתוך ה-ACL. |
| `access-list 10 permit 192.168.10.0 0.0.0.255` | Standard ACL 10: מאשר את ה-VLAN של MANAGEMENT `192.168.10.0/24`. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` login authentication CONSOLE` | ה-console משתמש ברשימת ה-AAA `CONSOLE` (משתמש מקומי `admin`). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login authentication default` | התחברות מרחוק משתמשת ברשימת ה-AAA `default` (קודם שרת RADIUS, ואז מקומי). |
| ` access-class 10 in` | רק כתובות שמאושרות ב-access-list 10 (ה-VLAN של MANAGEMENT) יכולות לפתוח SSH. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-BKP שלב 3.7](images/devices/YOK-R-BKP/g07-aaa.png)

**3.8 זמן (NTP) ויומנים (Syslog)**

*למה:* כל המכשירים לוקחים את אותה שעה נכונה מהשרת (צריך את זה ליומנים), ושולחים את ההודעות שלהם לשרת ה-Syslog.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.13.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.13.1
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | מפתח NTP מספר 1 עם הסיסמה `spacexNTP` (כדי שאי אפשר יהיה להשתמש בשרת זמן מזויף). |
| `ntp authenticate` | דורשים אימות (authentication) ל-NTP. |
| `ntp trusted-key 1` | מפתח 1 מהימן. |
| `ntp server 192.168.13.1 key 1` | לוקחים את השעה משרת הסניף `192.168.13.1`, עם מפתח 1. |
| `ntp update-calendar` | מעדכנים גם את שעון החומרה. |
| `service timestamps log datetime msec` | מוסיפים תאריך ושעה לכל הודעת יומן. |
| `logging host 192.168.13.1` | שולחים את כל הודעות היומן לשרת ה-Syslog `192.168.13.1`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-BKP שלב 3.8](images/devices/YOK-R-BKP/g08-ntp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Username:` → `admin`, `Password:` → `spacexADM1`; ואז `enable` → `spacexEN1`.

![YOK-R-BKP נשמר](images/devices/YOK-R-BKP/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show standby brief` | `Standby` בכל 4 הקבוצות; Active = `.252` (MAIN) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-R-BKP בדיקה](images/devices/YOK-R-BKP/c01-show_standby_brief.png)

</details>

ואז `Ctrl + S`.

### נתבי מצפה רמון (MAIN + BKP)

#### מכשיר 23 מתוך 29: `MR-R-MAIN` (נתב 1941)

**מה זה:** הנתב הראשי של מצפה רמון: השער (HSRP Active) של כל ה-VLANs של מצפה רמון.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/0` → `MR-SW-DIST1` `GigabitEthernet0/1`
* `Serial0/0/0` → `MR-R-EDGE` `Serial0/0/0`

**1. פותחים אותו:** לוחצים על `MR-R-MAIN` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של MR-R-MAIN חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-R-MAIN עלייה ראשונה](images/devices/MR-R-MAIN/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-R-MAIN](images/devices/MR-R-MAIN/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-R-MAIN במצב הגדרות](images/devices/MR-R-MAIN/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-R-MAIN
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-R-MAIN` | נותנים למכשיר את השם `MR-R-MAIN`. ה-prompt משתנה ל-`MR-R-MAIN(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-MAIN שלב 3.1](images/devices/MR-R-MAIN/g01-basic.png)

**3.2 Router-on-a-stick: תת-ממשק אחד לכל VLAN + HSRP + DHCP relay**

*למה:* לנתב יש **כבל אחד** למתגים, אבל הוא חייב להיות השער של **4** VLANs. מחלקים את הפורט ל-4 תת-ממשקים. MAIN ו-BKP חולקים את השער הווירטואלי `.254` עם **HSRP**, כך שאם MAIN נופל, BKP לוקח את מקומו בלי שהמחשבים מרגישים. `ip helper-address` מעביר את בקשות ה-DHCP של המחשבים לשרת.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.180
 description MANAGEMENT
 encapsulation dot1Q 180
 ip address 192.168.180.252 255.255.255.0
 standby 180 ip 192.168.180.254
 standby 180 priority 110
 standby 180 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.190
 description GROUND-STATION
 encapsulation dot1Q 190
 ip address 192.168.190.252 255.255.255.0
 standby 190 ip 192.168.190.254
 standby 190 priority 110
 standby 190 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.200
 description SATELLITE-CTRL
 encapsulation dot1Q 200
 ip address 192.168.200.252 255.255.255.0
 standby 200 ip 192.168.200.254
 standby 200 priority 110
 standby 200 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.210
 description SERVERS
 encapsulation dot1Q 210
 ip address 192.168.210.252 255.255.255.0
 standby 210 ip 192.168.210.254
 standby 210 priority 110
 standby 210 preempt
 ip nat inside
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface gi0/0` | הפורט הפיזי לכיוון מתג ההפצה. הוא עצמו לא מקבל IP; תתי-הממשקים נושאים את כתובות ה-IP. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.180` | יוצרים **תת-ממשק** gi0/0.180 עבור VLAN 180 (MANAGEMENT). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description MANAGEMENT` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 180` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 180. |
| ` ip address 192.168.180.252 255.255.255.0` | כתובת IP `192.168.180.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 180 ip 192.168.180.254` | **HSRP**: כתובת השער הווירטואלי `192.168.180.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 180 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 180 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.210.1` (נתבים לא מעבירים broadcast). |
| ` ip nat inside` | NAT: הממשק הזה פונה לרשת **הפנימית** (הפרטית). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.190` | יוצרים **תת-ממשק** gi0/0.190 עבור VLAN 190 (GROUND-STATION). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description GROUND-STATION` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 190` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 190. |
| ` ip address 192.168.190.252 255.255.255.0` | כתובת IP `192.168.190.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 190 ip 192.168.190.254` | **HSRP**: כתובת השער הווירטואלי `192.168.190.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 190 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 190 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.210.1` (נתבים לא מעבירים broadcast). |
| ` ip nat inside` | NAT: הממשק הזה פונה לרשת **הפנימית** (הפרטית). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.200` | יוצרים **תת-ממשק** gi0/0.200 עבור VLAN 200 (SATELLITE-CTRL). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SATELLITE-CTRL` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 200` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 200. |
| ` ip address 192.168.200.252 255.255.255.0` | כתובת IP `192.168.200.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 200 ip 192.168.200.254` | **HSRP**: כתובת השער הווירטואלי `192.168.200.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 200 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 200 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.210.1` (נתבים לא מעבירים broadcast). |
| ` ip nat inside` | NAT: הממשק הזה פונה לרשת **הפנימית** (הפרטית). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.210` | יוצרים **תת-ממשק** gi0/0.210 עבור VLAN 210 (SERVERS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SERVERS` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 210` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 210. |
| ` ip address 192.168.210.252 255.255.255.0` | כתובת IP `192.168.210.252`, מסכה `255.255.255.0` (הכתובת האמיתית של MAIN). |
| ` standby 210 ip 192.168.210.254` | **HSRP**: כתובת השער הווירטואלי `192.168.210.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 210 priority 110` | HSRP priority 110 (ברירת המחדל היא 100). הגבוה מנצח, ולכן **MAIN הוא Active**. |
| ` standby 210 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip nat inside` | NAT: הממשק הזה פונה לרשת **הפנימית** (הפרטית). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-MAIN שלב 3.2](images/devices/MR-R-MAIN/g02a-subif.png)

![MR-R-MAIN שלב 3.2](images/devices/MR-R-MAIN/g02b-subif.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to MR-R-EDGE
 ip address 200.8.0.1 255.255.255.0
 ip nat outside
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to MR-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.8.0.1 255.255.255.0` | כתובת IP `200.8.0.1`, מסכה `255.255.255.0`. |
| ` ip nat outside` | NAT: הממשק הזה פונה **החוצה** (לאינטרנט). |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-MAIN שלב 3.3](images/devices/MR-R-MAIN/g03-wan.png)

**3.4 ACL: מחלקה מסוימת לא יכולה להגיע ל-VLAN של MANAGEMENT**

*למה:* מדיניות אבטחה: המחלקה הזו לא יכולה להגיע ל-VLAN של MANAGEMENT. כל השאר מותר.

```
ip access-list extended BLOCK-200-TO-MGMT
 deny ip 192.168.200.0 0.0.0.255 192.168.180.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.200
 ip access-group BLOCK-200-TO-MGMT in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip access-list extended BLOCK-200-TO-MGMT` | יוצרים **extended ACL** עם שם `BLOCK-200-TO-MGMT` (רשימה של חוקי אישור/חסימה). |
| ` deny ip 192.168.200.0 0.0.0.255 192.168.180.0 0.0.0.255` | חוסמים הכול מ-`192.168.200.0/24` אל `192.168.180.0/24` (מחלקה → MANAGEMENT). |
| ` permit ip any any` | מאשרים את כל השאר. (כל ACL מסתיים ב-"deny all" נסתר, ולכן השורה הזו חובה.) |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.200` | יוצרים **תת-ממשק** gi0/0.200 עבור VLAN 200 (SATELLITE-CTRL). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` ip access-group BLOCK-200-TO-MGMT in` | מחילים את ה-ACL על התעבורה **שנכנסת** לתת-הממשק הזה (מהמחשבים של המחלקה). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-MAIN שלב 3.4](images/devices/MR-R-MAIN/g04-acl.png)

**3.5 ניתוב OSPF**

*למה:* OSPF מאפשר לנתבים לספר אחד לשני אילו רשתות הם מכירים, כך שכל נתב לומד אוטומטית את הדרך לכל רשת.

```
router ospf 1
 router-id 3.3.3.1
 network 192.168.180.0 0.0.0.255 area 1
 network 192.168.190.0 0.0.0.255 area 1
 network 192.168.200.0 0.0.0.255 area 1
 network 192.168.210.0 0.0.0.255 area 1
 network 200.8.0.0 0.0.0.255 area 1
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router ospf 1` | מפעילים OSPF, process מספר 1 (משמעות מקומית בלבד). |
| ` router-id 3.3.3.1` | השם של הנתב ב-OSPF הוא `3.3.3.1`. רואים אותו ב-`show ip ospf neighbor`. |
| ` network 192.168.180.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`192.168.180.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 192.168.190.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`192.168.190.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 192.168.200.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`192.168.200.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 192.168.210.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`192.168.210.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 200.8.0.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`200.8.0.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-MAIN שלב 3.5](images/devices/MR-R-MAIN/g05-ospf.png)

**3.6 PAT (NAT overload) לאינטרנט**

*למה:* כתובות פרטיות (192.168.x.x) לא עובדות באינטרנט. PAT מחליף אותן בכתובת הציבורית של הנתב.

```
ip access-list extended NAT-MR
 deny ip any 192.168.0.0 0.0.255.255
 permit ip 192.168.180.0 0.0.0.255 any
 permit ip 192.168.190.0 0.0.0.255 any
 permit ip 192.168.200.0 0.0.0.255 any
 permit ip 192.168.210.0 0.0.0.255 any
 exit
ip nat inside source list NAT-MR interface s0/0/0 overload
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip access-list extended NAT-MR` | יוצרים **extended ACL** עם שם `NAT-MR` (רשימה של חוקי אישור/חסימה). |
| ` deny ip any 192.168.0.0 0.0.255.255` | **לא** מתרגמים תעבורה שהולכת לרשתות של החברה עצמה (הסניפים האחרים חייבים לראות את הכתובות האמיתיות). |
| ` permit ip 192.168.180.0 0.0.0.255 any` | מתרגמים תעבורה מ-`192.168.180.0/24` לכל מקום אחר (האינטרנט). |
| ` permit ip 192.168.190.0 0.0.0.255 any` | מתרגמים תעבורה מ-`192.168.190.0/24` לכל מקום אחר (האינטרנט). |
| ` permit ip 192.168.200.0 0.0.0.255 any` | מתרגמים תעבורה מ-`192.168.200.0/24` לכל מקום אחר (האינטרנט). |
| ` permit ip 192.168.210.0 0.0.0.255 any` | מתרגמים תעבורה מ-`192.168.210.0/24` לכל מקום אחר (האינטרנט). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip nat inside source list NAT-MR interface s0/0/0 overload` | **PAT (NAT overload)**: תעבורה שמאושרת ב-`NAT-MR` מקבלת את הכתובת של `s0/0/0`; הרבה מחשבים חולקים כתובת ציבורית אחת בעזרת מספרי פורט שונים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-MAIN שלב 3.6](images/devices/MR-R-MAIN/g06-nat.png)

**3.7 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-R-MAIN שלב 3.7](images/devices/MR-R-MAIN/g07-ssh.png)

**3.8 AAA + RADIUS + חוקי SSH (מי יכול להתחבר, ומאיפה)**

*למה:* מנהלי הרשת מתחברים עם משתמש ששמור על **שרת ה-RADIUS** (ניהול מרכזי: מוסיפים/מוחקים מנהל במקום אחד). אם השרת לא זמין, המשתמש המקומי עובד. SSH מותר רק מה-VLAN של MANAGEMENT.

```
aaa new-model
radius-server host 192.168.210.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.180.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `aaa new-model` | מפעילים AAA (Authentication, Authorization, Accounting): שליטה מרכזית בהתחברויות. |
| `radius-server host 192.168.210.1 key spacexRAD` | שרת ה-RADIUS הוא שרת הסניף `192.168.210.1`, עם המפתח המשותף `spacexRAD`. |
| `aaa authentication login default group radius local` | התחברויות מרחוק: קודם שואלים את **שרת ה-RADIUS**; אם הוא לא עונה, משתמשים במשתמש **המקומי**. |
| `aaa authentication login CONSOLE local` | רשימה בשם `CONSOLE` שמשתמשת רק במשתמש המקומי, כדי שאף פעם לא ננעלים מחוץ ל-console. |
| `aaa authorization exec default group radius local` | שואלים את RADIUS גם אילו הרשאות המשתמש מקבל. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | הערה בתוך ה-ACL. |
| `access-list 10 permit 192.168.180.0 0.0.0.255` | Standard ACL 10: מאשר את ה-VLAN של MANAGEMENT `192.168.180.0/24`. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` login authentication CONSOLE` | ה-console משתמש ברשימת ה-AAA `CONSOLE` (משתמש מקומי `admin`). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login authentication default` | התחברות מרחוק משתמשת ברשימת ה-AAA `default` (קודם שרת RADIUS, ואז מקומי). |
| ` access-class 10 in` | רק כתובות שמאושרות ב-access-list 10 (ה-VLAN של MANAGEMENT) יכולות לפתוח SSH. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-MAIN שלב 3.8](images/devices/MR-R-MAIN/g08-aaa.png)

**3.9 זמן (NTP) ויומנים (Syslog)**

*למה:* כל המכשירים לוקחים את אותה שעה נכונה מהשרת (צריך את זה ליומנים), ושולחים את ההודעות שלהם לשרת ה-Syslog.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.210.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.210.1
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | מפתח NTP מספר 1 עם הסיסמה `spacexNTP` (כדי שאי אפשר יהיה להשתמש בשרת זמן מזויף). |
| `ntp authenticate` | דורשים אימות (authentication) ל-NTP. |
| `ntp trusted-key 1` | מפתח 1 מהימן. |
| `ntp server 192.168.210.1 key 1` | לוקחים את השעה משרת הסניף `192.168.210.1`, עם מפתח 1. |
| `ntp update-calendar` | מעדכנים גם את שעון החומרה. |
| `service timestamps log datetime msec` | מוסיפים תאריך ושעה לכל הודעת יומן. |
| `logging host 192.168.210.1` | שולחים את כל הודעות היומן לשרת ה-Syslog `192.168.210.1`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-MAIN שלב 3.9](images/devices/MR-R-MAIN/g09-ntp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Username:` → `admin`, `Password:` → `spacexADM1`; ואז `enable` → `spacexEN1`.

![MR-R-MAIN נשמר](images/devices/MR-R-MAIN/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show ip interface brief` | כל `GigabitEthernet0/0.x` תתי-הממשקים `up up`; Serial0/0/0 `up up` אחרי שה-EDGE מוגדר |
| `show standby brief` | אחרי ש-BKP מוגדר: `Active` בכל 4 הקבוצות, Virtual IP `.254` |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-R-MAIN בדיקה](images/devices/MR-R-MAIN/c01-show_ip_interface_brief.png)

![MR-R-MAIN בדיקה](images/devices/MR-R-MAIN/c02-show_standby_brief.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 24 מתוך 29: `MR-R-BKP` (נתב 1941)

**מה זה:** נתב הגיבוי של מצפה רמון (HSRP Standby). לוקח את מקומו של MAIN אם הוא נופל.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet0/0` → `MR-SW-DIST2` `GigabitEthernet0/1`
* `Serial0/0/0` → `MR-R-EDGE` `Serial0/0/1`

**1. פותחים אותו:** לוחצים על `MR-R-BKP` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של MR-R-BKP חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-R-BKP עלייה ראשונה](images/devices/MR-R-BKP/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-R-BKP](images/devices/MR-R-BKP/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-R-BKP במצב הגדרות](images/devices/MR-R-BKP/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-R-BKP
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-R-BKP` | נותנים למכשיר את השם `MR-R-BKP`. ה-prompt משתנה ל-`MR-R-BKP(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-BKP שלב 3.1](images/devices/MR-R-BKP/g01-basic.png)

**3.2 Router-on-a-stick: תת-ממשק אחד לכל VLAN + HSRP + DHCP relay**

*למה:* לנתב יש **כבל אחד** למתגים, אבל הוא חייב להיות השער של **4** VLANs. מחלקים את הפורט ל-4 תת-ממשקים. MAIN ו-BKP חולקים את השער הווירטואלי `.254` עם **HSRP**, כך שאם MAIN נופל, BKP לוקח את מקומו בלי שהמחשבים מרגישים. `ip helper-address` מעביר את בקשות ה-DHCP של המחשבים לשרת.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.180
 description MANAGEMENT
 encapsulation dot1Q 180
 ip address 192.168.180.253 255.255.255.0
 standby 180 ip 192.168.180.254
 standby 180 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.190
 description GROUND-STATION
 encapsulation dot1Q 190
 ip address 192.168.190.253 255.255.255.0
 standby 190 ip 192.168.190.254
 standby 190 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.200
 description SATELLITE-CTRL
 encapsulation dot1Q 200
 ip address 192.168.200.253 255.255.255.0
 standby 200 ip 192.168.200.254
 standby 200 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.210
 description SERVERS
 encapsulation dot1Q 210
 ip address 192.168.210.253 255.255.255.0
 standby 210 ip 192.168.210.254
 standby 210 preempt
 ip nat inside
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface gi0/0` | הפורט הפיזי לכיוון מתג ההפצה. הוא עצמו לא מקבל IP; תתי-הממשקים נושאים את כתובות ה-IP. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.180` | יוצרים **תת-ממשק** gi0/0.180 עבור VLAN 180 (MANAGEMENT). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description MANAGEMENT` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 180` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 180. |
| ` ip address 192.168.180.253 255.255.255.0` | כתובת IP `192.168.180.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 180 ip 192.168.180.254` | **HSRP**: כתובת השער הווירטואלי `192.168.180.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 180 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.210.1` (נתבים לא מעבירים broadcast). |
| ` ip nat inside` | NAT: הממשק הזה פונה לרשת **הפנימית** (הפרטית). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.190` | יוצרים **תת-ממשק** gi0/0.190 עבור VLAN 190 (GROUND-STATION). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description GROUND-STATION` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 190` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 190. |
| ` ip address 192.168.190.253 255.255.255.0` | כתובת IP `192.168.190.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 190 ip 192.168.190.254` | **HSRP**: כתובת השער הווירטואלי `192.168.190.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 190 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.210.1` (נתבים לא מעבירים broadcast). |
| ` ip nat inside` | NAT: הממשק הזה פונה לרשת **הפנימית** (הפרטית). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.200` | יוצרים **תת-ממשק** gi0/0.200 עבור VLAN 200 (SATELLITE-CTRL). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SATELLITE-CTRL` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 200` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 200. |
| ` ip address 192.168.200.253 255.255.255.0` | כתובת IP `192.168.200.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 200 ip 192.168.200.254` | **HSRP**: כתובת השער הווירטואלי `192.168.200.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 200 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: מעבירים את הודעות ה-broadcast של DHCP מהמחשבים לשרת `192.168.210.1` (נתבים לא מעבירים broadcast). |
| ` ip nat inside` | NAT: הממשק הזה פונה לרשת **הפנימית** (הפרטית). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.210` | יוצרים **תת-ממשק** gi0/0.210 עבור VLAN 210 (SERVERS). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` description SERVERS` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` encapsulation dot1Q 210` | תת-הממשק הזה מטפל ב-frames שמתויגים ב-VLAN 210. |
| ` ip address 192.168.210.253 255.255.255.0` | כתובת IP `192.168.210.253`, מסכה `255.255.255.0` (הכתובת האמיתית של BKP). |
| ` standby 210 ip 192.168.210.254` | **HSRP**: כתובת השער הווירטואלי `192.168.210.254`, משותפת ל-MAIN ול-BKP. המחשבים משתמשים בה כ-Default Gateway. |
| ` standby 210 preempt` | אם נתב עם priority גבוה יותר חוזר, הוא לוקח בחזרה את תפקיד ה-Active. |
| ` ip nat inside` | NAT: הממשק הזה פונה לרשת **הפנימית** (הפרטית). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-BKP שלב 3.2](images/devices/MR-R-BKP/g02a-subif.png)

![MR-R-BKP שלב 3.2](images/devices/MR-R-BKP/g02b-subif.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to MR-R-EDGE
 ip address 200.9.0.1 255.255.255.0
 ip nat outside
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to MR-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.9.0.1 255.255.255.0` | כתובת IP `200.9.0.1`, מסכה `255.255.255.0`. |
| ` ip nat outside` | NAT: הממשק הזה פונה **החוצה** (לאינטרנט). |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-BKP שלב 3.3](images/devices/MR-R-BKP/g03-wan.png)

**3.4 ACL: מחלקה מסוימת לא יכולה להגיע ל-VLAN של MANAGEMENT**

*למה:* מדיניות אבטחה: המחלקה הזו לא יכולה להגיע ל-VLAN של MANAGEMENT. כל השאר מותר.

```
ip access-list extended BLOCK-200-TO-MGMT
 deny ip 192.168.200.0 0.0.0.255 192.168.180.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.200
 ip access-group BLOCK-200-TO-MGMT in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip access-list extended BLOCK-200-TO-MGMT` | יוצרים **extended ACL** עם שם `BLOCK-200-TO-MGMT` (רשימה של חוקי אישור/חסימה). |
| ` deny ip 192.168.200.0 0.0.0.255 192.168.180.0 0.0.0.255` | חוסמים הכול מ-`192.168.200.0/24` אל `192.168.180.0/24` (מחלקה → MANAGEMENT). |
| ` permit ip any any` | מאשרים את כל השאר. (כל ACL מסתיים ב-"deny all" נסתר, ולכן השורה הזו חובה.) |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0.200` | יוצרים **תת-ממשק** gi0/0.200 עבור VLAN 200 (SATELLITE-CTRL). פורט פיזי אחד, הרבה פורטים לוגיים = router-on-a-stick. |
| ` ip access-group BLOCK-200-TO-MGMT in` | מחילים את ה-ACL על התעבורה **שנכנסת** לתת-הממשק הזה (מהמחשבים של המחלקה). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-BKP שלב 3.4](images/devices/MR-R-BKP/g04-acl.png)

**3.5 ניתוב OSPF**

*למה:* OSPF מאפשר לנתבים לספר אחד לשני אילו רשתות הם מכירים, כך שכל נתב לומד אוטומטית את הדרך לכל רשת.

```
router ospf 1
 router-id 3.3.3.2
 network 192.168.180.0 0.0.0.255 area 1
 network 192.168.190.0 0.0.0.255 area 1
 network 192.168.200.0 0.0.0.255 area 1
 network 192.168.210.0 0.0.0.255 area 1
 network 200.9.0.0 0.0.0.255 area 1
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router ospf 1` | מפעילים OSPF, process מספר 1 (משמעות מקומית בלבד). |
| ` router-id 3.3.3.2` | השם של הנתב ב-OSPF הוא `3.3.3.2`. רואים אותו ב-`show ip ospf neighbor`. |
| ` network 192.168.180.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`192.168.180.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 192.168.190.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`192.168.190.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 192.168.200.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`192.168.200.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 192.168.210.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`192.168.210.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 200.9.0.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`200.9.0.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-BKP שלב 3.5](images/devices/MR-R-BKP/g05-ospf.png)

**3.6 PAT (NAT overload) לאינטרנט**

*למה:* כתובות פרטיות (192.168.x.x) לא עובדות באינטרנט. PAT מחליף אותן בכתובת הציבורית של הנתב.

```
ip access-list extended NAT-MR
 deny ip any 192.168.0.0 0.0.255.255
 permit ip 192.168.180.0 0.0.0.255 any
 permit ip 192.168.190.0 0.0.0.255 any
 permit ip 192.168.200.0 0.0.0.255 any
 permit ip 192.168.210.0 0.0.0.255 any
 exit
ip nat inside source list NAT-MR interface s0/0/0 overload
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip access-list extended NAT-MR` | יוצרים **extended ACL** עם שם `NAT-MR` (רשימה של חוקי אישור/חסימה). |
| ` deny ip any 192.168.0.0 0.0.255.255` | **לא** מתרגמים תעבורה שהולכת לרשתות של החברה עצמה (הסניפים האחרים חייבים לראות את הכתובות האמיתיות). |
| ` permit ip 192.168.180.0 0.0.0.255 any` | מתרגמים תעבורה מ-`192.168.180.0/24` לכל מקום אחר (האינטרנט). |
| ` permit ip 192.168.190.0 0.0.0.255 any` | מתרגמים תעבורה מ-`192.168.190.0/24` לכל מקום אחר (האינטרנט). |
| ` permit ip 192.168.200.0 0.0.0.255 any` | מתרגמים תעבורה מ-`192.168.200.0/24` לכל מקום אחר (האינטרנט). |
| ` permit ip 192.168.210.0 0.0.0.255 any` | מתרגמים תעבורה מ-`192.168.210.0/24` לכל מקום אחר (האינטרנט). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `ip nat inside source list NAT-MR interface s0/0/0 overload` | **PAT (NAT overload)**: תעבורה שמאושרת ב-`NAT-MR` מקבלת את הכתובת של `s0/0/0`; הרבה מחשבים חולקים כתובת ציבורית אחת בעזרת מספרי פורט שונים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-BKP שלב 3.6](images/devices/MR-R-BKP/g06-nat.png)

**3.7 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-R-BKP שלב 3.7](images/devices/MR-R-BKP/g07-ssh.png)

**3.8 AAA + RADIUS + חוקי SSH (מי יכול להתחבר, ומאיפה)**

*למה:* מנהלי הרשת מתחברים עם משתמש ששמור על **שרת ה-RADIUS** (ניהול מרכזי: מוסיפים/מוחקים מנהל במקום אחד). אם השרת לא זמין, המשתמש המקומי עובד. SSH מותר רק מה-VLAN של MANAGEMENT.

```
aaa new-model
radius-server host 192.168.210.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.180.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `aaa new-model` | מפעילים AAA (Authentication, Authorization, Accounting): שליטה מרכזית בהתחברויות. |
| `radius-server host 192.168.210.1 key spacexRAD` | שרת ה-RADIUS הוא שרת הסניף `192.168.210.1`, עם המפתח המשותף `spacexRAD`. |
| `aaa authentication login default group radius local` | התחברויות מרחוק: קודם שואלים את **שרת ה-RADIUS**; אם הוא לא עונה, משתמשים במשתמש **המקומי**. |
| `aaa authentication login CONSOLE local` | רשימה בשם `CONSOLE` שמשתמשת רק במשתמש המקומי, כדי שאף פעם לא ננעלים מחוץ ל-console. |
| `aaa authorization exec default group radius local` | שואלים את RADIUS גם אילו הרשאות המשתמש מקבל. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | הערה בתוך ה-ACL. |
| `access-list 10 permit 192.168.180.0 0.0.0.255` | Standard ACL 10: מאשר את ה-VLAN של MANAGEMENT `192.168.180.0/24`. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` login authentication CONSOLE` | ה-console משתמש ברשימת ה-AAA `CONSOLE` (משתמש מקומי `admin`). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login authentication default` | התחברות מרחוק משתמשת ברשימת ה-AAA `default` (קודם שרת RADIUS, ואז מקומי). |
| ` access-class 10 in` | רק כתובות שמאושרות ב-access-list 10 (ה-VLAN של MANAGEMENT) יכולות לפתוח SSH. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-BKP שלב 3.8](images/devices/MR-R-BKP/g08-aaa.png)

**3.9 זמן (NTP) ויומנים (Syslog)**

*למה:* כל המכשירים לוקחים את אותה שעה נכונה מהשרת (צריך את זה ליומנים), ושולחים את ההודעות שלהם לשרת ה-Syslog.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.210.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.210.1
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | מפתח NTP מספר 1 עם הסיסמה `spacexNTP` (כדי שאי אפשר יהיה להשתמש בשרת זמן מזויף). |
| `ntp authenticate` | דורשים אימות (authentication) ל-NTP. |
| `ntp trusted-key 1` | מפתח 1 מהימן. |
| `ntp server 192.168.210.1 key 1` | לוקחים את השעה משרת הסניף `192.168.210.1`, עם מפתח 1. |
| `ntp update-calendar` | מעדכנים גם את שעון החומרה. |
| `service timestamps log datetime msec` | מוסיפים תאריך ושעה לכל הודעת יומן. |
| `logging host 192.168.210.1` | שולחים את כל הודעות היומן לשרת ה-Syslog `192.168.210.1`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-BKP שלב 3.9](images/devices/MR-R-BKP/g09-ntp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Username:` → `admin`, `Password:` → `spacexADM1`; ואז `enable` → `spacexEN1`.

![MR-R-BKP נשמר](images/devices/MR-R-BKP/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show standby brief` | `Standby` בכל 4 הקבוצות; Active = `.252` (MAIN) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-R-BKP בדיקה](images/devices/MR-R-BKP/c01-show_standby_brief.png)

</details>

ואז `Ctrl + S`.

### נתבי ה-EDGE וה-ISP (BGP)

> הנתבים האלה מחברים את הסניפים. אחרי שה-ISP מוכן, כל סניף יכול להגיע לכל סניף אחר.

#### מכשיר 25 מתוך 29: `TLV-R-EDGE` (נתב 1941)

**מה זה:** נתב הגבול של תל אביב: מדבר OSPF עם MAIN/BKP ו-BGP (AS 100) עם ה-ISP.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `Serial0/0/0` → `TLV-R-MAIN` `Serial0/0/0`
* `Serial0/0/1` → `TLV-R-BKP` `Serial0/0/0`
* `Serial0/1/0` → `ISP` `Serial0/0/0`

**1. פותחים אותו:** לוחצים על `TLV-R-EDGE` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של TLV-R-EDGE חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![TLV-R-EDGE עלייה ראשונה](images/devices/TLV-R-EDGE/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של TLV-R-EDGE](images/devices/TLV-R-EDGE/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![TLV-R-EDGE במצב הגדרות](images/devices/TLV-R-EDGE/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname TLV-R-EDGE
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname TLV-R-EDGE` | נותנים למכשיר את השם `TLV-R-EDGE`. ה-prompt משתנה ל-`TLV-R-EDGE(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-EDGE שלב 3.1](images/devices/TLV-R-EDGE/g01-basic.png)

**3.2 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-R-EDGE שלב 3.2](images/devices/TLV-R-EDGE/g02-ssh.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to TLV-R-MAIN
 ip address 200.1.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/0/1
 description to TLV-R-BKP
 ip address 200.2.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/1/0
 description to ISP
 ip address 200.3.0.1 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to TLV-R-MAIN` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.1.0.2 255.255.255.0` | כתובת IP `200.1.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface s0/0/1` | פורט ה-WAN **הטורי** s0/0/1. |
| ` description to TLV-R-BKP` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.2.0.2 255.255.255.0` | כתובת IP `200.2.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface s0/1/0` | פורט ה-WAN **הטורי** s0/1/0. |
| ` description to ISP` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.3.0.1 255.255.255.0` | כתובת IP `200.3.0.1`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-EDGE שלב 3.3](images/devices/TLV-R-EDGE/g03-wan.png)

**3.4 ניתוב OSPF**

*למה:* OSPF מאפשר לנתבים לספר אחד לשני אילו רשתות הם מכירים, כך שכל נתב לומד אוטומטית את הדרך לכל רשת.

```
router ospf 1
 router-id 1.1.1.3
 network 200.1.0.0 0.0.0.255 area 0
 network 200.2.0.0 0.0.0.255 area 0
 redistribute bgp 100 subnets
 default-information originate
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router ospf 1` | מפעילים OSPF, process מספר 1 (משמעות מקומית בלבד). |
| ` router-id 1.1.1.3` | השם של הנתב ב-OSPF הוא `1.1.1.3`. רואים אותו ב-`show ip ospf neighbor`. |
| ` network 200.1.0.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`200.1.0.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` network 200.2.0.0 0.0.0.255 area 0` | מריצים OSPF על הממשקים ב-`200.2.0.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 0**. |
| ` redistribute bgp 100 subnets` | לוקחים את הנתיבים שנלמדו מה-ISP (BGP, הסניפים האחרים) ונותנים אותם לנתבי הסניף דרך OSPF. |
| ` default-information originate` | אומרים לנתבי הסניף: "שלחו אליי יעדים לא מוכרים (אינטרנט)". |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-EDGE שלב 3.4](images/devices/TLV-R-EDGE/g04-ospf.png)

**3.5 Default route (הדרך לאינטרנט)**

*למה:* כל חבילה ליעד לא מוכר (= האינטרנט) הולכת לפי ה-default route.

```
ip route 0.0.0.0 0.0.0.0 200.3.0.2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip route 0.0.0.0 0.0.0.0 200.3.0.2` | **Default route**: כל מה שלא מוכר (האינטרנט) הולך ל-`200.3.0.2`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-EDGE שלב 3.5](images/devices/TLV-R-EDGE/g05-default.png)

**3.6 BGP לכיוון ה-ISP**

*למה:* BGP הוא פרוטוקול הניתוב של האינטרנט: הוא מחבר בין ארגונים שונים (autonomous systems). נתב ה-EDGE מפרסם ל-ISP **רק את הרשתות של הסניף שלו**, ולומד ממנו את הסניפים האחרים.

```
router bgp 100
 neighbor 200.3.0.2 remote-as 400
 network 192.168.100.0 mask 255.255.255.0
 network 192.168.120.0 mask 255.255.255.0
 network 192.168.140.0 mask 255.255.255.0
 network 192.168.160.0 mask 255.255.255.0
 network 200.1.0.0 mask 255.255.255.0
 network 200.2.0.0 mask 255.255.255.0
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router bgp 100` | מפעילים BGP. הרשת הזו היא **AS 100**. |
| ` neighbor 200.3.0.2 remote-as 400` | שכן ה-BGP בכתובת `200.3.0.2` שייך ל-AS 400 (ה-ISP). |
| ` network 192.168.100.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.100.0/24` ל-ISP. |
| ` network 192.168.120.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.120.0/24` ל-ISP. |
| ` network 192.168.140.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.140.0/24` ל-ISP. |
| ` network 192.168.160.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.160.0/24` ל-ISP. |
| ` network 200.1.0.0 mask 255.255.255.0` | מפרסמים את הרשת `200.1.0.0/24` ל-ISP. |
| ` network 200.2.0.0 mask 255.255.255.0` | מפרסמים את הרשת `200.2.0.0/24` ל-ISP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![TLV-R-EDGE שלב 3.6](images/devices/TLV-R-EDGE/g06-bgp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![TLV-R-EDGE נשמר](images/devices/TLV-R-EDGE/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show ip interface brief` | Serial0/0/0, 0/0/1 ו-0/1/0 `up up` |
| `show ip route` | ה-VLANs של הסניף שנלמדו מ-MAIN/BKP (נתיבי `O` או `D`) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![TLV-R-EDGE בדיקה](images/devices/TLV-R-EDGE/c01-show_ip_interface_brief.png)

![TLV-R-EDGE בדיקה](images/devices/TLV-R-EDGE/c02-show_ip_route.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 26 מתוך 29: `YOK-R-EDGE` (נתב 1941)

**מה זה:** נתב הגבול של יקנעם: מדבר EIGRP עם MAIN/BKP ו-BGP (AS 200) עם ה-ISP.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `Serial0/0/0` → `YOK-R-MAIN` `Serial0/0/0`
* `Serial0/0/1` → `YOK-R-BKP` `Serial0/0/0`
* `Serial0/1/0` → `ISP` `Serial0/0/1`

**1. פותחים אותו:** לוחצים על `YOK-R-EDGE` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של YOK-R-EDGE חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![YOK-R-EDGE עלייה ראשונה](images/devices/YOK-R-EDGE/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של YOK-R-EDGE](images/devices/YOK-R-EDGE/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-R-EDGE במצב הגדרות](images/devices/YOK-R-EDGE/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname YOK-R-EDGE
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-R-EDGE` | נותנים למכשיר את השם `YOK-R-EDGE`. ה-prompt משתנה ל-`YOK-R-EDGE(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-EDGE שלב 3.1](images/devices/YOK-R-EDGE/g01-basic.png)

**3.2 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-R-EDGE שלב 3.2](images/devices/YOK-R-EDGE/g02-ssh.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to YOK-R-MAIN
 ip address 200.5.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/0/1
 description to YOK-R-BKP
 ip address 200.6.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/1/0
 description to ISP
 ip address 200.4.0.1 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to YOK-R-MAIN` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.5.0.2 255.255.255.0` | כתובת IP `200.5.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface s0/0/1` | פורט ה-WAN **הטורי** s0/0/1. |
| ` description to YOK-R-BKP` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.6.0.2 255.255.255.0` | כתובת IP `200.6.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface s0/1/0` | פורט ה-WAN **הטורי** s0/1/0. |
| ` description to ISP` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.4.0.1 255.255.255.0` | כתובת IP `200.4.0.1`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-EDGE שלב 3.3](images/devices/YOK-R-EDGE/g03-wan.png)

**3.4 ניתוב EIGRP**

*למה:* ביקנעם משתמשים ב-EIGRP (פרוטוקול הניתוב של Cisco) במקום OSPF, כמו שכתוב בהצעה שלך.

```
router eigrp 20
 network 200.5.0.0 0.0.0.255
 network 200.6.0.0 0.0.0.255
 no auto-summary
 redistribute bgp 200 metric 1544 2000 255 1 1500
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router eigrp 20` | מפעילים EIGRP, autonomous system 20. כל הנתבים של יקנעם חייבים להשתמש באותו מספר. |
| ` network 200.5.0.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`200.5.0.0/24`. |
| ` network 200.6.0.0 0.0.0.255` | מריצים EIGRP על הממשקים ב-`200.6.0.0/24`. |
| ` no auto-summary` | לא מסכמים רשתות לפי גבולות ה-class (נדרש לניתוב נכון). |
| ` redistribute bgp 200 metric 1544 2000 255 1 1500` | אותו דבר ל-EIGRP. ‏EIGRP צריך metric לנתיבים זרים: bandwidth 1544, delay 2000, reliability 255, load 1, MTU 1500. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-EDGE שלב 3.4](images/devices/YOK-R-EDGE/g04-eigrp.png)

**3.5 BGP לכיוון ה-ISP**

*למה:* BGP הוא פרוטוקול הניתוב של האינטרנט: הוא מחבר בין ארגונים שונים (autonomous systems). נתב ה-EDGE מפרסם ל-ISP **רק את הרשתות של הסניף שלו**, ולומד ממנו את הסניפים האחרים.

```
router bgp 200
 neighbor 200.4.0.2 remote-as 400
 network 192.168.10.0 mask 255.255.255.0
 network 192.168.11.0 mask 255.255.255.0
 network 192.168.12.0 mask 255.255.255.0
 network 192.168.13.0 mask 255.255.255.0
 network 200.5.0.0 mask 255.255.255.0
 network 200.6.0.0 mask 255.255.255.0
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router bgp 200` | מפעילים BGP. הרשת הזו היא **AS 200**. |
| ` neighbor 200.4.0.2 remote-as 400` | שכן ה-BGP בכתובת `200.4.0.2` שייך ל-AS 400 (ה-ISP). |
| ` network 192.168.10.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.10.0/24` ל-ISP. |
| ` network 192.168.11.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.11.0/24` ל-ISP. |
| ` network 192.168.12.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.12.0/24` ל-ISP. |
| ` network 192.168.13.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.13.0/24` ל-ISP. |
| ` network 200.5.0.0 mask 255.255.255.0` | מפרסמים את הרשת `200.5.0.0/24` ל-ISP. |
| ` network 200.6.0.0 mask 255.255.255.0` | מפרסמים את הרשת `200.6.0.0/24` ל-ISP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-R-EDGE שלב 3.5](images/devices/YOK-R-EDGE/g05-bgp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![YOK-R-EDGE נשמר](images/devices/YOK-R-EDGE/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show ip interface brief` | Serial0/0/0, 0/0/1 ו-0/1/0 `up up` |
| `show ip route` | ה-VLANs של הסניף שנלמדו מ-MAIN/BKP (נתיבי `O` או `D`) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-R-EDGE בדיקה](images/devices/YOK-R-EDGE/c01-show_ip_interface_brief.png)

![YOK-R-EDGE בדיקה](images/devices/YOK-R-EDGE/c02-show_ip_route.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 27 מתוך 29: `MR-R-EDGE` (נתב 1941)

**מה זה:** נתב הגבול של מצפה רמון: מדבר OSPF עם MAIN/BKP ו-BGP (AS 300) עם ה-ISP.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `Serial0/0/0` → `MR-R-MAIN` `Serial0/0/0`
* `Serial0/0/1` → `MR-R-BKP` `Serial0/0/0`
* `Serial0/1/0` → `ISP` `Serial0/1/0`

**1. פותחים אותו:** לוחצים על `MR-R-EDGE` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של MR-R-EDGE חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![MR-R-EDGE עלייה ראשונה](images/devices/MR-R-EDGE/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של MR-R-EDGE](images/devices/MR-R-EDGE/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![MR-R-EDGE במצב הגדרות](images/devices/MR-R-EDGE/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname MR-R-EDGE
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname MR-R-EDGE` | נותנים למכשיר את השם `MR-R-EDGE`. ה-prompt משתנה ל-`MR-R-EDGE(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-EDGE שלב 3.1](images/devices/MR-R-EDGE/g01-basic.png)

**3.2 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![MR-R-EDGE שלב 3.2](images/devices/MR-R-EDGE/g02-ssh.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to MR-R-MAIN
 ip address 200.8.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/0/1
 description to MR-R-BKP
 ip address 200.9.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/1/0
 description to ISP
 ip address 200.7.0.1 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to MR-R-MAIN` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.8.0.2 255.255.255.0` | כתובת IP `200.8.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface s0/0/1` | פורט ה-WAN **הטורי** s0/0/1. |
| ` description to MR-R-BKP` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.9.0.2 255.255.255.0` | כתובת IP `200.9.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface s0/1/0` | פורט ה-WAN **הטורי** s0/1/0. |
| ` description to ISP` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.7.0.1 255.255.255.0` | כתובת IP `200.7.0.1`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-EDGE שלב 3.3](images/devices/MR-R-EDGE/g03-wan.png)

**3.4 ניתוב OSPF**

*למה:* OSPF מאפשר לנתבים לספר אחד לשני אילו רשתות הם מכירים, כך שכל נתב לומד אוטומטית את הדרך לכל רשת.

```
router ospf 1
 router-id 3.3.3.3
 network 200.8.0.0 0.0.0.255 area 1
 network 200.9.0.0 0.0.0.255 area 1
 redistribute bgp 300 subnets
 default-information originate
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router ospf 1` | מפעילים OSPF, process מספר 1 (משמעות מקומית בלבד). |
| ` router-id 3.3.3.3` | השם של הנתב ב-OSPF הוא `3.3.3.3`. רואים אותו ב-`show ip ospf neighbor`. |
| ` network 200.8.0.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`200.8.0.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` network 200.9.0.0 0.0.0.255 area 1` | מריצים OSPF על הממשקים ב-`200.9.0.0` (wildcard `0.0.0.255` = /24) ומכניסים אותם ל-**area 1**. |
| ` redistribute bgp 300 subnets` | לוקחים את הנתיבים שנלמדו מה-ISP (BGP, הסניפים האחרים) ונותנים אותם לנתבי הסניף דרך OSPF. |
| ` default-information originate` | אומרים לנתבי הסניף: "שלחו אליי יעדים לא מוכרים (אינטרנט)". |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-EDGE שלב 3.4](images/devices/MR-R-EDGE/g04-ospf.png)

**3.5 Default route (הדרך לאינטרנט)**

*למה:* כל חבילה ליעד לא מוכר (= האינטרנט) הולכת לפי ה-default route.

```
ip route 0.0.0.0 0.0.0.0 200.7.0.2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip route 0.0.0.0 0.0.0.0 200.7.0.2` | **Default route**: כל מה שלא מוכר (האינטרנט) הולך ל-`200.7.0.2`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-EDGE שלב 3.5](images/devices/MR-R-EDGE/g05-default.png)

**3.6 BGP לכיוון ה-ISP**

*למה:* BGP הוא פרוטוקול הניתוב של האינטרנט: הוא מחבר בין ארגונים שונים (autonomous systems). נתב ה-EDGE מפרסם ל-ISP **רק את הרשתות של הסניף שלו**, ולומד ממנו את הסניפים האחרים.

```
router bgp 300
 neighbor 200.7.0.2 remote-as 400
 network 192.168.180.0 mask 255.255.255.0
 network 192.168.190.0 mask 255.255.255.0
 network 192.168.200.0 mask 255.255.255.0
 network 192.168.210.0 mask 255.255.255.0
 network 200.8.0.0 mask 255.255.255.0
 network 200.9.0.0 mask 255.255.255.0
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router bgp 300` | מפעילים BGP. הרשת הזו היא **AS 300**. |
| ` neighbor 200.7.0.2 remote-as 400` | שכן ה-BGP בכתובת `200.7.0.2` שייך ל-AS 400 (ה-ISP). |
| ` network 192.168.180.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.180.0/24` ל-ISP. |
| ` network 192.168.190.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.190.0/24` ל-ISP. |
| ` network 192.168.200.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.200.0/24` ל-ISP. |
| ` network 192.168.210.0 mask 255.255.255.0` | מפרסמים את הרשת `192.168.210.0/24` ל-ISP. |
| ` network 200.8.0.0 mask 255.255.255.0` | מפרסמים את הרשת `200.8.0.0/24` ל-ISP. |
| ` network 200.9.0.0 mask 255.255.255.0` | מפרסמים את הרשת `200.9.0.0/24` ל-ISP. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![MR-R-EDGE שלב 3.6](images/devices/MR-R-EDGE/g06-bgp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![MR-R-EDGE נשמר](images/devices/MR-R-EDGE/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show ip interface brief` | Serial0/0/0, 0/0/1 ו-0/1/0 `up up` |
| `show ip route` | ה-VLANs של הסניף שנלמדו מ-MAIN/BKP (נתיבי `O` או `D`) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![MR-R-EDGE בדיקה](images/devices/MR-R-EDGE/c01-show_ip_interface_brief.png)

![MR-R-EDGE בדיקה](images/devices/MR-R-EDGE/c02-show_ip_route.png)

</details>

ואז `Ctrl + S`.

#### מכשיר 28 מתוך 29: `ISP` (נתב 1941)

**מה זה:** ספק האינטרנט. הוא מחבר את שלושת נתבי ה-EDGE עם BGP ומחזיק את INTERNET-SRV.

**הכבלים שלו (בודקים לפני שמקלידים):**

* `Serial0/0/0` → `TLV-R-EDGE` `Serial0/1/0`
* `Serial0/0/1` → `YOK-R-EDGE` `Serial0/1/0`
* `Serial0/1/0` → `MR-R-EDGE` `Serial0/1/0`
* `GigabitEthernet0/0` → `INTERNET-SRV` `FastEthernet0`
* `GigabitEthernet0/1` → `YOK-ASA` `GigabitEthernet1/1`

**1. פותחים אותו:** לוחצים על `ISP` → הלשונית **CLI** → לוחצים באזור השחור. בפעם הראשונה רואים *"Would you like to enter the initial configuration dialog? [yes/no]:"* → מקלידים `no` → `Enter`. לוחצים שוב `Enter` עד שרואים `Router>`.

*מה רואים ב-CLI של ISP חדש לגמרי (הודעות עלייה; גוללים למטה עד שאלת ה-yes/no)*:

![ISP עלייה ראשונה](images/devices/ISP/00-boot.png)

*אחרי שעונים `no` ולוחצים `Enter`:*

![ה-prompt של ISP](images/devices/ISP/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![ISP במצב הגדרות](images/devices/ISP/02-config-mode.png)

עכשיו ה-prompt הוא `Router(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם, סיסמאות, הודעת אזהרה**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים), **סיסמת enable**, **סיסמת console** ו**הודעת אזהרה**. זה הדבר הראשון שהבוחן בודק.

```
hostname ISP
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname ISP` | נותנים למכשיר את השם `ISP`. ה-prompt משתנה ל-`ISP(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `no ip domain-lookup` | אם מקלידים פקודה עם שגיאה, המכשיר ינסה לחפש אותה כשם באינטרנט ויקפא לכ-30 שניות. זה מונע את זה. |
| `enable secret spacexEN1` | הסיסמה לפקודה `enable`. `secret` אומר שהיא נשמרת מוצפנת. |
| `service password-encryption` | מצפין את כל שאר הסיסמאות בתצורה, כך שאף אחד לא יכול לקרוא אותן על המסך. |
| `banner motd # SpaceX Israel - Authorized access only! #` | הודעת אזהרה שמוצגת לכל מי שמתחבר ("גישה למורשים בלבד"). סימני ה-`#` מסמנים את ההתחלה והסוף של הטקסט. |
| `line console 0` | נכנסים להגדרות של ה-**console** (לשונית ה-CLI המקומית / כבל ה-console הכחול). |
| ` password spacexCON1` | הסיסמה שצריך כדי לפתוח את ה-console. |
| ` login` | לבקש את סיסמת ה-console שלמעלה. |
| ` logging synchronous` | הודעות של המכשיר לא ישברו את השורה שמקלידים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![ISP שלב 3.1](images/devices/ISP/g01-basic.png)

**3.2 SSH (ניהול מרחוק מוצפן)**

*למה:* SSH = התחברות מרחוק מוצפנת (Telnet שולח סיסמאות כטקסט גלוי). SSH צריך domain name, משתמש ומפתחות RSA.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `ip domain-name spacex.com` | צריך domain name כדי ליצור את מפתחות ההצפנה של SSH. |
| `username admin privilege 15 secret spacexADM1` | משתמש מקומי `admin` עם הרשאות מלאות (privilege 15). משמש ל-SSH, וגם כגיבוי אם שרת ה-RADIUS לא זמין. |
| `crypto key generate rsa general-keys modulus 1024` | יוצרים את מפתחות ההצפנה RSA. בלעדיהם SSH לא עובד. תראו "% Generating 1024 bit RSA keys". זה רגיל. |
| `ip ssh version 2` | משתמשים ב-SSH גרסה 2 (הגרסה המאובטחת). |
| `line vty 0 4` | נכנסים להגדרות של **הקווים הווירטואליים** (התחברויות מרחוק, 0 4). |
| ` transport input ssh` | מאפשרים התחברות מרחוק **רק עם SSH** (מוצפן). Telnet (לא מוצפן) חסום. |
| ` login local` | התחברות מרחוק בודקת את המשתמש המקומי `admin`. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `% You already have RSA keys…` בתמונה מופיעה רק כי למכשיר הזה כבר היו מפתחות קודם. במכשיר חדש רואים רק `Generating 1024 bit RSA keys … [OK]`.)*

![ISP שלב 3.2](images/devices/ISP/g02-ssh.png)

**3.3 פורטי WAN (קווים טוריים)**

*למה:* קווים טוריים מחברים את הנתבים של ה-WAN.

```
interface s0/0/0
 description to TLV-R-EDGE
 ip address 200.3.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/0/1
 description to YOK-R-EDGE
 ip address 200.4.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/1/0
 description to MR-R-EDGE
 ip address 200.7.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface gi0/0
 description to INTERNET-SRV
 ip address 8.8.8.1 255.255.255.0
 no shutdown
 exit
interface gi0/1
 description to YOK-ASA outside
 ip address 200.0.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface s0/0/0` | פורט ה-WAN **הטורי** s0/0/0. |
| ` description to TLV-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.3.0.2 255.255.255.0` | כתובת IP `200.3.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface s0/0/1` | פורט ה-WAN **הטורי** s0/0/1. |
| ` description to YOK-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.4.0.2 255.255.255.0` | כתובת IP `200.4.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface s0/1/0` | פורט ה-WAN **הטורי** s0/1/0. |
| ` description to MR-R-EDGE` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.7.0.2 255.255.255.0` | כתובת IP `200.7.0.2`, מסכה `255.255.255.0`. |
| ` clock rate 2000000` | צד ה-DCE של כבל טורי נותן את השעון (מהירות: 2 Mbit/s). בצד ה-DTE מתעלמים מהשורה הזו, אז היא בטוחה. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/0` | הפורט הפיזי לכיוון מתג ההפצה. הוא עצמו לא מקבל IP; תתי-הממשקים נושאים את כתובות ה-IP. |
| ` description to INTERNET-SRV` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 8.8.8.1 255.255.255.0` | כתובת IP `8.8.8.1`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface gi0/1` | פורט לכיוון ה-ASA (חומת האש של יקנעם). |
| ` description to YOK-ASA outside` | רק תווית לבני אדם. היא מופיעה ב-`show interfaces`. |
| ` ip address 200.0.0.1 255.255.255.0` | כתובת IP `200.0.0.1`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![ISP שלב 3.3](images/devices/ISP/g03-wan.png)

**3.4 BGP עם שלושת הסניפים**

*למה:* BGP הוא פרוטוקול הניתוב של האינטרנט: הוא מחבר בין ארגונים שונים (autonomous systems). נתב ה-EDGE מפרסם ל-ISP **רק את הרשתות של הסניף שלו**, ולומד ממנו את הסניפים האחרים.

```
router bgp 400
 neighbor 200.3.0.1 remote-as 100
 neighbor 200.4.0.1 remote-as 200
 neighbor 200.7.0.1 remote-as 300
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `router bgp 400` | מפעילים BGP. הרשת הזו היא **AS 400**. |
| ` neighbor 200.3.0.1 remote-as 100` | שכן ה-BGP בכתובת `200.3.0.1` שייך ל-AS 100 (נתב EDGE של סניף). |
| ` neighbor 200.4.0.1 remote-as 200` | שכן ה-BGP בכתובת `200.4.0.1` שייך ל-AS 200 (נתב EDGE של סניף). |
| ` neighbor 200.7.0.1 remote-as 300` | שכן ה-BGP בכתובת `200.7.0.1` שייך ל-AS 300 (נתב EDGE של סניף). |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![ISP שלב 3.4](images/devices/ISP/g04-bgp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך, כשחוזרים למכשיר הזה:** הוא שואל `Password:` → `spacexCON1` (console); ואז `enable` → `spacexEN1`.

![ISP נשמר](images/devices/ISP/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show ip bgp summary` | 3 שכנים, לכל אחד **מספר** בעמודה האחרונה (לא `Idle`/`Active`) |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![ISP בדיקה](images/devices/ISP/c01-show_ip_bgp_summary.png)

</details>

ואז `Ctrl + S`.

### חומת האש ASA (יקנעם)

> ⚠️ **כלל של ASA:** לא מקלידים `exit` אחרי `object network …` או בתוך `policy-map …`. ה-ASA של Packet Tracer יוצא מהמצבים האלה לבד, ו-`exit` מיותר זורק אתכם ממצב ההגדרות (ואז כל שורה הבאה נותנת `% Invalid input`). אם זה קורה: מקלידים `configure terminal` וממשיכים מהשורה שנכשלה.

#### מכשיר 29 מתוך 29: `YOK-ASA` (ASA 5506-X)

**מה זה:** חומת האש של יקנעם, בין YOK-R-MAIN (inside) לבין ה-ISP (outside).

**הכבלים שלו (בודקים לפני שמקלידים):**

* `GigabitEthernet1/1` → `ISP` `GigabitEthernet0/1`
* `GigabitEthernet1/2` → `YOK-R-MAIN` `GigabitEthernet0/1`

**1. פותחים אותו:** לוחצים על `YOK-ASA` → הלשונית **CLI** → לוחצים באזור השחור. רואים `ciscoasa>`. מקלידים `enable` → ב-`Password:` פשוט לוחצים **Enter** (עדיין אין סיסמה).

*מה רואים ב-CLI של ASA חדש לגמרי: הודעות עלייה ואז ישר ה-prompt `ciscoasa>` (ב-ASA **אין** שאלת הגדרה yes/no)*:

![YOK-ASA עלייה ראשונה](images/devices/YOK-ASA/00-boot.png)

*אחרי `enable` (הסיסמה ריקה: פשוט לוחצים `Enter`) ה-prompt הוא `ciscoasa#`:*

![ה-prompt של YOK-ASA](images/devices/YOK-ASA/01-prompt.png)

**2. נכנסים למצב הגדרות:**

```
enable
configure terminal
```

![YOK-ASA במצב הגדרות](images/devices/YOK-ASA/02-config-mode.png)

עכשיו ה-prompt הוא `ciscoasa(config)#`. (ב-ASA, `enable` מבקש סיסמה: פשוט לוחצים `Enter`.)

**3.1 הגדרות בסיס: שם וסיסמת enable**

*למה:* כל מכשיר מקבל **שם** (כדי לדעת איפה נמצאים) וסיסמה ל-`enable`. ב-ASA מגדירים רק את שני אלה; בפרויקט הזה לא משתמשים ב-console ובהתחברות מרחוק ל-ASA.

```
hostname YOK-ASA
enable password spacexEN1
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `hostname YOK-ASA` | נותנים למכשיר את השם `YOK-ASA`. ה-prompt משתנה ל-`YOK-ASA(config)#`, כך שתמיד יודעים על איזה מכשיר עובדים. |
| `enable password spacexEN1` | הסיסמה ל-`enable` ב-ASA. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-ASA שלב 3.1](images/devices/YOK-ASA/g01-basic.png)

**3.2 הממשקים של ה-ASA ואזורי האבטחה**

*למה:* ה-ASA עובד עם אזורים: `inside` (רמה 100) מהימן, `outside` (רמה 0) הוא האינטרנט. מבפנים → החוצה מותר; מבחוץ → פנימה חסום, אלא אם חוק מאשר את זה.

```
interface g1/1
 nameif outside
 security-level 0
 ip address 200.0.0.2 255.255.255.0
 no shutdown
 exit
interface g1/2
 nameif inside
 security-level 100
 ip address 10.10.10.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `interface g1/1` | פורט ה-ASA ‏GigabitEthernet1/1 (לכיוון ה-ISP). |
| ` nameif outside` | השם של ממשק ה-ASA הזה: `outside`. |
| ` security-level 0` | רמת אבטחה 0 (0 = אינטרנט לא מהימן). תעבורה יכולה לזרום מרמה גבוהה לרמה נמוכה, לא להפך. |
| ` ip address 200.0.0.2 255.255.255.0` | כתובת IP `200.0.0.2`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |
| `interface g1/2` | פורט ה-ASA ‏GigabitEthernet1/2 (לכיוון YOK-R-MAIN). |
| ` nameif inside` | השם של ממשק ה-ASA הזה: `inside`. |
| ` security-level 100` | רמת אבטחה 100 (100 = רשת פנימית מהימנה לגמרי). תעבורה יכולה לזרום מרמה גבוהה לרמה נמוכה, לא להפך. |
| ` ip address 10.10.10.1 255.255.255.0` | כתובת IP `10.10.10.1`, מסכה `255.255.255.0`. |
| ` no shutdown` | **מדליקים** את הממשק. פורטים של נתב ו-ASA, ה-`interface vlan` של מתג, ופורטים שסגרנו כי הם לא בשימוש, כולם מתחילים כבויים. |
| ` exit` | חוזרים רמה אחת אחורה (לדוגמה מ-`(config-if)#` ל-`(config)#`). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-ASA שלב 3.2](images/devices/YOK-ASA/g02-asa-if.png)

**3.3 הנתיבים של ה-ASA**

*למה:* ה-ASA חייב לדעת איפה האינטרנט ואיפה הרשתות של יקנעם.

```
route outside 0.0.0.0 0.0.0.0 200.0.0.1
route inside 192.168.8.0 255.255.248.0 10.10.10.2
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `route outside 0.0.0.0 0.0.0.0 200.0.0.1` | ה-default route של ה-ASA: האינטרנט נמצא דרך ה-ISP `200.0.0.1`. |
| `route inside 192.168.8.0 255.255.248.0 10.10.10.2` | ה-VLANs של יקנעם (192.168.8.0/21 = 192.168.8.x–192.168.15.x) נמצאים מאחורי YOK-R-MAIN `10.10.10.2`. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-ASA שלב 3.3](images/devices/YOK-ASA/g03-asa-route.png)

**3.4 NAT ב-ASA (PAT + static NAT)**

*למה:* PAT: כל המחשבים של יקנעם יוצאים עם הכתובת של ה-ASA. Static NAT: שרת האתר של יקנעם נגיש מהאינטרנט בכתובת 200.0.0.10.

```
object network YOK-LAN
 subnet 192.168.8.0 255.255.248.0
 nat (inside,outside) dynamic interface
object network YOK-WEB
 host 192.168.13.1
 nat (inside,outside) static 200.0.0.10
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `object network YOK-LAN` | יוצרים אובייקט עם שם `YOK-LAN`. |
| ` subnet 192.168.8.0 255.255.248.0` | האובייקט הוא הרשת 192.168.8.0/21 (כל ה-VLANs של יקנעם). |
| ` nat (inside,outside) dynamic interface` | **PAT** ב-ASA: כתובות פנימיות יוצאות עם הכתובת החיצונית של ה-ASA `200.0.0.2`. |
| `object network YOK-WEB` | יוצרים אובייקט עם שם `YOK-WEB`. |
| ` host 192.168.13.1` | האובייקט הוא מחשב אחד: שרת יקנעם `192.168.13.1`. |
| ` nat (inside,outside) static 200.0.0.10` | **Static NAT**: השרת מתפרסם לאינטרנט בכתובת `200.0.0.10` (תמיד אותה כתובת). |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-ASA שלב 3.4](images/devices/YOK-ASA/g04-asa-nat.png)

**3.5 חוק חומת האש ב-ASA (מבחוץ → פנימה)**

*למה:* כברירת מחדל שום דבר לא יכול להיכנס מבחוץ. מאשרים רק תעבורת אתר לשרת, ואת התשובות לפינגים.

```
access-list OUTSIDE-IN extended permit tcp any host 192.168.13.1 eq www
access-list OUTSIDE-IN extended permit icmp any any echo-reply
access-group OUTSIDE-IN in interface outside
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `access-list OUTSIDE-IN extended permit tcp any host 192.168.13.1 eq www` | מאשרים תעבורת אתר (TCP פורט 80) מהאינטרנט לשרת של יקנעם (משתמשים בכתובת הפנימית **האמיתית**). |
| `access-list OUTSIDE-IN extended permit icmp any any echo-reply` | מאשרים ל**תשובות** של פינגים לחזור פנימה. |
| `access-group OUTSIDE-IN in interface outside` | מחילים את ה-ACL `OUTSIDE-IN` על התעבורה שנכנסת לממשק ה-**outside**. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

![YOK-ASA שלב 3.5](images/devices/YOK-ASA/g05-asa-acl.png)

**3.6 Inspection ב-ASA (מאפשרים לתשובות לחזור)**

*למה:* ה-ASA זוכר שיחות יוצאות ומאפשר אוטומטית לתשובות שלהן לחזור פנימה.

```
class-map inspection_default
 match default-inspection-traffic
policy-map global_policy
 class inspection_default
  inspect icmp
  inspect http
  inspect dns
service-policy global_policy global
```

<details><summary>הסבר לכל שורה (Explain every line)</summary>

| מה מקלידים | מה זה אומר / למה |
|---|---|
| `class-map inspection_default` | בוחרים קבוצת תעבורה בשם `inspection_default`. |
| ` match default-inspection-traffic` | הקבוצה = כל הפרוטוקולים הסטנדרטיים (ICMP, HTTP, DNS…). |
| `policy-map global_policy` | פותחים את מדיניות ה-inspection הכללית של ה-ASA. |
| ` class inspection_default` | בתוכה, עובדים על הקבוצה שלמעלה. |
| `  inspect icmp` | **Inspect** ICMP: ה-ASA זוכר שיחות ICMP יוצאות ומאפשר לתשובות שלהן לחזור. |
| `  inspect http` | **Inspect** HTTP: ה-ASA זוכר שיחות HTTP יוצאות ומאפשר לתשובות שלהן לחזור. |
| `  inspect dns` | **Inspect** DNS: ה-ASA זוכר שיחות DNS יוצאות ומאפשר לתשובות שלהן לחזור. |
| `service-policy global_policy global` | מפעילים את המדיניות על כל הממשקים. |

</details>

*כך נראה המסך אחרי שמדביקים (בודקים: אין שורות `% Invalid input`):*

*(השורה `WARNING: Policy map global_policy is already configured as a service policy` רגילה: ל-ASA כבר הייתה המדיניות הזו. אין מה לתקן.)*

![YOK-ASA שלב 3.6](images/devices/YOK-ASA/g06-asa-insp.png)

**4. שומרים:**

```
end
write memory
```

חייבים לראות `[OK]`. **בהמשך:** `enable` → `Password:` → `spacexEN1`.

![YOK-ASA נשמר](images/devices/YOK-ASA/s-save.png)

**5. ✅ בדיקה** (מקלידים במצב `#`):

| מקלידים | מה צריך לראות |
|---|---|
| `show interface ip brief` | GigabitEthernet1/1 200.0.0.2 up, GigabitEthernet1/2 10.10.10.1 up |
| `show nat` | שני חוקים: `dynamic YOK-LAN interface` ו-`static YOK-WEB 200.0.0.10` |

<details><summary>📷 צילומי מסך של הבדיקות האלה (מהבנייה שנבדקה)</summary>

![YOK-ASA בדיקה](images/devices/YOK-ASA/c01-show_interface_ip_brief.png)

![YOK-ASA בדיקה](images/devices/YOK-ASA/c02-show_nat.png)

</details>

ואז `Ctrl + S`.

✅ **בדיקה גדולה אחרי שלב D** (על `TLV-R-MAIN`, `show ip route`): רואים את הרשתות של הסניפים האחרים (`O E2 192.168.10.0/24 …`, `O E2 192.168.180.0/24 …`) ו-`Gateway of last resort is 200.1.0.2`. על `ISP`, `show ip bgp summary`:

```
Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
200.3.0.1       4   100      10       4        19    0    0 00:02:31        4
200.4.0.1       4   200      10       4        19    0    0 00:02:31        4
200.7.0.1       4   300       9       3        19    0    0 00:01:38        4
```

אם משהו חסר, עוברים ל[פתרון תקלות](#11-פתרון-תקלות).

---

## 7. שלב E: מגדירים את 4 השרתים

*למה שרתים?* שרת הסניף נותן למחשבים את הכתובות שלהם (**DHCP**), מתרגם שמות כמו `www.spacex.com` (**DNS**), בודק את הסיסמאות של מנהלי הרשת לנתבים (**AAA/RADIUS**), נותן את השעה (**NTP**), שומר את היומנים (**Syslog**), ומריץ את האתר (**HTTP**) ואת הדואר (**EMAIL**).

**איך פותחים את השרת:** לוחצים עליו → נפתח חלון עם לשוניות. משתמשים בשתי לשוניות: **Desktop** (לכתובת ה-IP שלו) ו-**Services** (לשירותים).

![הלשונית Desktop](images/22-desktop-tab.png)

### שרת 1 מתוך 4: `TLV-SRV`

**א) כתובת IP**: לוחצים על `TLV-SRV` → הלשונית **Desktop** → **IP Configuration** → לוחצים **Static** → מקלידים:

| שדה | מקלידים |
|---|---|
| IPv4 Address | `192.168.160.1` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.160.254` |
| DNS Server | `192.168.160.1` |

*למה סטטית?* לשרתים חייבת להיות תמיד אותה כתובת, כי כולם מחפשים אותם שם (ה-`ip helper-address`, `radius-server`, `ntp server`… של הנתבים).

*IP סטטי על `TLV-SRV`, כמו שזה צריך להיראות בסוף:*

![TLV-SRV IP סטטי](images/servers/TLV-SRV/ip.png)

סוגרים את ה-IP Configuration (`X` בפינה הימנית העליונה שלו). עכשיו לוחצים על הלשונית **Services**.

![Services](images/24-services-http.png)

**ב) DHCP**: בצד שמאל לוחצים על `DHCP` → לוחצים **On**. ואז, **לכל שורה בטבלה הזו**: לוחצים בכל שדה, מוחקים את מה שיש בו, מקלידים את הערך → לוחצים **Add**:

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Number of Users |
|---|---|---|---|---|---|
| `MANAGEMENT` | `192.168.100.254` | `192.168.160.1` | `192.168.100.11` | `255.255.255.0` | `100` |
| `STARLINK-SALES` | `192.168.120.254` | `192.168.160.1` | `192.168.120.11` | `255.255.255.0` | `100` |
| `CUSTOMER-SERVICE` | `192.168.140.254` | `192.168.160.1` | `192.168.140.11` | `255.255.255.0` | `100` |

*למה:* pool אחד לכל VLAN של מחלקה. השרת בוחר את ה-pool שה-gateway שלו נמצא ברשת שממנה הגיעה הבקשה (הנתב אומר לו). את `serverPool` של ברירת המחדל משאירים כמו שהוא.

*DHCP על `TLV-SRV`, כמו שזה צריך להיראות בסוף:*

![TLV-SRV DHCP](images/servers/TLV-SRV/dhcp.png)

**ג) DNS**: לוחצים על `DNS` → **On**. לכל שורה: מקלידים **Name**, **Address** (ה-Type נשאר `A Record`) → **Add**:

| Name | Address |
|---|---|
| `www.spacex.com` | `192.168.160.1` |
| `tlv-srv.spacex.com` | `192.168.160.1` |
| `yok-srv.spacex.com` | `192.168.13.1` |
| `mr-srv.spacex.com` | `192.168.210.1` |
| `mail.spacex.com` | `192.168.160.1` |
| `www.starlink.com` | `8.8.8.8` |

*DNS על `TLV-SRV`, כמו שזה צריך להיראות בסוף:*

![TLV-SRV DNS](images/servers/TLV-SRV/dns.png)

**ד) SYSLOG**: לוחצים על `SYSLOG` → **On**. *למה:* הנתבים שולחים לכאן את ההודעות שלהם (`logging host`).

*Syslog על `TLV-SRV`, כמו שזה צריך להיראות בסוף:*

![TLV-SRV Syslog](images/servers/TLV-SRV/syslog.png)

**ה) AAA**: לוחצים על `AAA` → Service **On**. תחת *Network Configuration* ממלאים **Client Name**, **Client IP**, **Secret**, ServerType `Radius` → **Add**, לשתי השורות:

| Client Name | Client IP | Secret | ServerType |
|---|---|---|---|
| `TLV-R-MAIN` | `192.168.160.252` | `spacexRAD` | `Radius` |
| `TLV-R-BKP` | `192.168.160.253` | `spacexRAD` | `Radius` |

תחת *User Setup*: Username `netadmin`, Password `spacexAAA1` → **Add**.

*למה הכתובות האלה?* נתב מדבר עם השרת מהממשק שלו **ב-VLAN של SERVERS**: MAIN = `.252`, BKP = `.253`. ה-Secret חייב להיות זהה ל-`radius-server host … key spacexRAD` בנתבים.

*AAA על `TLV-SRV`, כמו שזה צריך להיראות בסוף:*

![TLV-SRV AAA](images/servers/TLV-SRV/aaa.png)

**ו) NTP**: לוחצים על `NTP` → **On** → תחת Authentication לוחצים **Enable** → Key `1`, Password `spacexNTP`. *למה:* אותו מפתח כמו `ntp authentication-key 1 md5 spacexNTP` בנתבים.

*NTP על `TLV-SRV`, כמו שזה צריך להיראות בסוף:*

![TLV-SRV NTP](images/servers/TLV-SRV/ntp.png)

**ז) EMAIL**: לוחצים על `EMAIL` → Domain Name `spacex.com` → **Set**. ואז User `tlv1`, Password `spacexMAIL1` → **+**; User `tlv2`, Password `spacexMAIL1` → **+**.

*Email על `TLV-SRV`, כמו שזה צריך להיראות בסוף:*

![TLV-SRV Email](images/servers/TLV-SRV/email.png)

**ח) HTTP**: לוחצים על `HTTP`: הוא כבר **On**. אין מה לעשות (זה האתר של הסניף).

*HTTP על `TLV-SRV`, כמו שזה צריך להיראות בסוף:*

![TLV-SRV HTTP](images/servers/TLV-SRV/http.png)

סוגרים את החלון. `Ctrl + S`.

### שרת 2 מתוך 4: `YOK-SRV`

**א) כתובת IP**: לוחצים על `YOK-SRV` → הלשונית **Desktop** → **IP Configuration** → לוחצים **Static** → מקלידים:

| שדה | מקלידים |
|---|---|
| IPv4 Address | `192.168.13.1` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.13.254` |
| DNS Server | `192.168.13.1` |

*למה סטטית?* לשרתים חייבת להיות תמיד אותה כתובת, כי כולם מחפשים אותם שם (ה-`ip helper-address`, `radius-server`, `ntp server`… של הנתבים).

*IP סטטי על `YOK-SRV`, כמו שזה צריך להיראות בסוף:*

![YOK-SRV IP סטטי](images/servers/YOK-SRV/ip.png)

סוגרים את ה-IP Configuration (`X` בפינה הימנית העליונה שלו). עכשיו לוחצים על הלשונית **Services**.

**ב) DHCP**: בצד שמאל לוחצים על `DHCP` → לוחצים **On**. ואז, **לכל שורה בטבלה הזו**: לוחצים בכל שדה, מוחקים את מה שיש בו, מקלידים את הערך → לוחצים **Add**:

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Number of Users |
|---|---|---|---|---|---|
| `MANAGEMENT` | `192.168.10.254` | `192.168.13.1` | `192.168.10.11` | `255.255.255.0` | `100` |
| `SOFTWARE-ENG` | `192.168.11.254` | `192.168.13.1` | `192.168.11.11` | `255.255.255.0` | `100` |
| `AVIONICS` | `192.168.12.254` | `192.168.13.1` | `192.168.12.11` | `255.255.255.0` | `100` |

*למה:* pool אחד לכל VLAN של מחלקה. השרת בוחר את ה-pool שה-gateway שלו נמצא ברשת שממנה הגיעה הבקשה (הנתב אומר לו). את `serverPool` של ברירת המחדל משאירים כמו שהוא.

*DHCP על `YOK-SRV`, כמו שזה צריך להיראות בסוף:*

![YOK-SRV DHCP](images/servers/YOK-SRV/dhcp.png)

**ג) DNS**: לוחצים על `DNS` → **On**. לכל שורה: מקלידים **Name**, **Address** (ה-Type נשאר `A Record`) → **Add**:

| Name | Address |
|---|---|
| `www.spacex.com` | `192.168.160.1` |
| `tlv-srv.spacex.com` | `192.168.160.1` |
| `yok-srv.spacex.com` | `192.168.13.1` |
| `mr-srv.spacex.com` | `192.168.210.1` |
| `mail.spacex.com` | `192.168.160.1` |
| `www.starlink.com` | `8.8.8.8` |

*DNS על `YOK-SRV`, כמו שזה צריך להיראות בסוף:*

![YOK-SRV DNS](images/servers/YOK-SRV/dns.png)

**ד) SYSLOG**: לוחצים על `SYSLOG` → **On**. *למה:* הנתבים שולחים לכאן את ההודעות שלהם (`logging host`).

*Syslog על `YOK-SRV`, כמו שזה צריך להיראות בסוף:*

![YOK-SRV Syslog](images/servers/YOK-SRV/syslog.png)

**ה) AAA**: לוחצים על `AAA` → Service **On**. תחת *Network Configuration* ממלאים **Client Name**, **Client IP**, **Secret**, ServerType `Radius` → **Add**, לשתי השורות:

| Client Name | Client IP | Secret | ServerType |
|---|---|---|---|
| `YOK-R-MAIN` | `192.168.13.252` | `spacexRAD` | `Radius` |
| `YOK-R-BKP` | `192.168.13.253` | `spacexRAD` | `Radius` |

תחת *User Setup*: Username `netadmin`, Password `spacexAAA1` → **Add**.

*למה הכתובות האלה?* נתב מדבר עם השרת מהממשק שלו **ב-VLAN של SERVERS**: MAIN = `.252`, BKP = `.253`. ה-Secret חייב להיות זהה ל-`radius-server host … key spacexRAD` בנתבים.

*AAA על `YOK-SRV`, כמו שזה צריך להיראות בסוף:*

![YOK-SRV AAA](images/servers/YOK-SRV/aaa.png)

**ו) NTP**: לוחצים על `NTP` → **On** → תחת Authentication לוחצים **Enable** → Key `1`, Password `spacexNTP`. *למה:* אותו מפתח כמו `ntp authentication-key 1 md5 spacexNTP` בנתבים.

*NTP על `YOK-SRV`, כמו שזה צריך להיראות בסוף:*

![YOK-SRV NTP](images/servers/YOK-SRV/ntp.png)

**ז) EMAIL**: לוחצים על `EMAIL` → Domain Name `spacex.com` → **Set**. ואז User `yok1`, Password `spacexMAIL1` → **+**; User `yok2`, Password `spacexMAIL1` → **+**.

*Email על `YOK-SRV`, כמו שזה צריך להיראות בסוף:*

![YOK-SRV Email](images/servers/YOK-SRV/email.png)

**ח) HTTP**: לוחצים על `HTTP`: הוא כבר **On**. אין מה לעשות (זה האתר של הסניף).

*HTTP על `YOK-SRV`, כמו שזה צריך להיראות בסוף:*

![YOK-SRV HTTP](images/servers/YOK-SRV/http.png)

סוגרים את החלון. `Ctrl + S`.

### שרת 3 מתוך 4: `MR-SRV`

**א) כתובת IP**: לוחצים על `MR-SRV` → הלשונית **Desktop** → **IP Configuration** → לוחצים **Static** → מקלידים:

| שדה | מקלידים |
|---|---|
| IPv4 Address | `192.168.210.1` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.210.254` |
| DNS Server | `192.168.210.1` |

*למה סטטית?* לשרתים חייבת להיות תמיד אותה כתובת, כי כולם מחפשים אותם שם (ה-`ip helper-address`, `radius-server`, `ntp server`… של הנתבים).

*IP סטטי על `MR-SRV`, כמו שזה צריך להיראות בסוף:*

![MR-SRV IP סטטי](images/servers/MR-SRV/ip.png)

סוגרים את ה-IP Configuration (`X` בפינה הימנית העליונה שלו). עכשיו לוחצים על הלשונית **Services**.

**ב) DHCP**: בצד שמאל לוחצים על `DHCP` → לוחצים **On**. ואז, **לכל שורה בטבלה הזו**: לוחצים בכל שדה, מוחקים את מה שיש בו, מקלידים את הערך → לוחצים **Add**:

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Number of Users |
|---|---|---|---|---|---|
| `MANAGEMENT` | `192.168.180.254` | `192.168.210.1` | `192.168.180.11` | `255.255.255.0` | `100` |
| `GROUND-STATION` | `192.168.190.254` | `192.168.210.1` | `192.168.190.11` | `255.255.255.0` | `100` |
| `SATELLITE-CTRL` | `192.168.200.254` | `192.168.210.1` | `192.168.200.11` | `255.255.255.0` | `100` |

*למה:* pool אחד לכל VLAN של מחלקה. השרת בוחר את ה-pool שה-gateway שלו נמצא ברשת שממנה הגיעה הבקשה (הנתב אומר לו). את `serverPool` של ברירת המחדל משאירים כמו שהוא.

*DHCP על `MR-SRV`, כמו שזה צריך להיראות בסוף:*

![MR-SRV DHCP](images/servers/MR-SRV/dhcp.png)

**ג) DNS**: לוחצים על `DNS` → **On**. לכל שורה: מקלידים **Name**, **Address** (ה-Type נשאר `A Record`) → **Add**:

| Name | Address |
|---|---|
| `www.spacex.com` | `192.168.160.1` |
| `tlv-srv.spacex.com` | `192.168.160.1` |
| `yok-srv.spacex.com` | `192.168.13.1` |
| `mr-srv.spacex.com` | `192.168.210.1` |
| `mail.spacex.com` | `192.168.160.1` |
| `www.starlink.com` | `8.8.8.8` |

*DNS על `MR-SRV`, כמו שזה צריך להיראות בסוף:*

![MR-SRV DNS](images/servers/MR-SRV/dns.png)

**ד) SYSLOG**: לוחצים על `SYSLOG` → **On**. *למה:* הנתבים שולחים לכאן את ההודעות שלהם (`logging host`).

*Syslog על `MR-SRV`, כמו שזה צריך להיראות בסוף:*

![MR-SRV Syslog](images/servers/MR-SRV/syslog.png)

**ה) AAA**: לוחצים על `AAA` → Service **On**. תחת *Network Configuration* ממלאים **Client Name**, **Client IP**, **Secret**, ServerType `Radius` → **Add**, לשתי השורות:

| Client Name | Client IP | Secret | ServerType |
|---|---|---|---|
| `MR-R-MAIN` | `192.168.210.252` | `spacexRAD` | `Radius` |
| `MR-R-BKP` | `192.168.210.253` | `spacexRAD` | `Radius` |

תחת *User Setup*: Username `netadmin`, Password `spacexAAA1` → **Add**.

*למה הכתובות האלה?* נתב מדבר עם השרת מהממשק שלו **ב-VLAN של SERVERS**: MAIN = `.252`, BKP = `.253`. ה-Secret חייב להיות זהה ל-`radius-server host … key spacexRAD` בנתבים.

*AAA על `MR-SRV`, כמו שזה צריך להיראות בסוף:*

![MR-SRV AAA](images/servers/MR-SRV/aaa.png)

**ו) NTP**: לוחצים על `NTP` → **On** → תחת Authentication לוחצים **Enable** → Key `1`, Password `spacexNTP`. *למה:* אותו מפתח כמו `ntp authentication-key 1 md5 spacexNTP` בנתבים.

*NTP על `MR-SRV`, כמו שזה צריך להיראות בסוף:*

![MR-SRV NTP](images/servers/MR-SRV/ntp.png)

**ז) EMAIL**: לוחצים על `EMAIL` → Domain Name `spacex.com` → **Set**. ואז User `mr1`, Password `spacexMAIL1` → **+**; User `mr2`, Password `spacexMAIL1` → **+**.

*Email על `MR-SRV`, כמו שזה צריך להיראות בסוף:*

![MR-SRV Email](images/servers/MR-SRV/email.png)

**ח) HTTP**: לוחצים על `HTTP`: הוא כבר **On**. אין מה לעשות (זה האתר של הסניף).

*HTTP על `MR-SRV`, כמו שזה צריך להיראות בסוף:*

![MR-SRV HTTP](images/servers/MR-SRV/http.png)

סוגרים את החלון. `Ctrl + S`.

### שרת 4 מתוך 4: `INTERNET-SRV`

**א) כתובת IP**: לוחצים על `INTERNET-SRV` → הלשונית **Desktop** → **IP Configuration** → לוחצים **Static** → מקלידים:

| שדה | מקלידים |
|---|---|
| IPv4 Address | `8.8.8.8` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `8.8.8.1` |
| DNS Server | `8.8.8.8` |

*למה סטטית?* לשרתים חייבת להיות תמיד אותה כתובת, כי כולם מחפשים אותם שם (ה-`ip helper-address`, `radius-server`, `ntp server`… של הנתבים).

*IP סטטי על `INTERNET-SRV`, כמו שזה צריך להיראות בסוף:*

![INTERNET-SRV IP סטטי](images/servers/INTERNET-SRV/ip.png)

סוגרים את ה-IP Configuration (`X` בפינה הימנית העליונה שלו). עכשיו לוחצים על הלשונית **Services**.

**ב) DNS**: `DNS` → **On** → Name `www.starlink.com`, Address `8.8.8.8` → **Add**. ‏**HTTP** כבר On. *למה:* השרת הזה משחק את תפקיד "האינטרנט".

*DNS על `INTERNET-SRV`, כמו שזה צריך להיראות בסוף:*

![INTERNET-SRV DNS](images/servers/INTERNET-SRV/dns.png)

*HTTP על `INTERNET-SRV`, כמו שזה צריך להיראות בסוף:*

![INTERNET-SRV HTTP](images/servers/INTERNET-SRV/http.png)

סוגרים את החלון. `Ctrl + S`.

---

## 8. שלב F: מגדירים את 27 המחשבים

ב**כל מחשב**: לוחצים עליו → הלשונית **Desktop** → **IP Configuration** → לוחצים **DHCP**. מחכים 2–5 שניות: מופיע *"DHCP request successful"* והכתובת מתמלאת. סוגרים את החלון.

![DHCP במחשב](images/32-pc-ip-config-dhcp.png)

*למה DHCP?* אף אחד לא מקליד ביד כתובות ב-27 מחשבים. המחשב צועק בקשת DHCP → הנתב מעביר אותה (`ip helper-address`) → שרת הסניף עונה מה-pool של ה-VLAN הזה.

| מחשב | VLAN | מה צריך לקבל |
|---|---|---|
| `TLV-PC1` | 100 MANAGEMENT | `192.168.100.x` (x בין 11 ל-110), gateway `192.168.100.254`, DNS `192.168.160.1` |
| `TLV-PC2` | 100 MANAGEMENT | `192.168.100.x` (x בין 11 ל-110), gateway `192.168.100.254`, DNS `192.168.160.1` |
| `TLV-PC3` | 100 MANAGEMENT | `192.168.100.x` (x בין 11 ל-110), gateway `192.168.100.254`, DNS `192.168.160.1` |
| `TLV-PC4` | 120 STARLINK-SALES | `192.168.120.x` (x בין 11 ל-110), gateway `192.168.120.254`, DNS `192.168.160.1` |
| `TLV-PC5` | 120 STARLINK-SALES | `192.168.120.x` (x בין 11 ל-110), gateway `192.168.120.254`, DNS `192.168.160.1` |
| `TLV-PC6` | 120 STARLINK-SALES | `192.168.120.x` (x בין 11 ל-110), gateway `192.168.120.254`, DNS `192.168.160.1` |
| `TLV-PC7` | 140 CUSTOMER-SERVICE | `192.168.140.x` (x בין 11 ל-110), gateway `192.168.140.254`, DNS `192.168.160.1` |
| `TLV-PC8` | 140 CUSTOMER-SERVICE | `192.168.140.x` (x בין 11 ל-110), gateway `192.168.140.254`, DNS `192.168.160.1` |
| `TLV-PC9` | 140 CUSTOMER-SERVICE | `192.168.140.x` (x בין 11 ל-110), gateway `192.168.140.254`, DNS `192.168.160.1` |
| `YOK-PC1` | 10 MANAGEMENT | `192.168.10.x` (x בין 11 ל-110), gateway `192.168.10.254`, DNS `192.168.13.1` |
| `YOK-PC2` | 10 MANAGEMENT | `192.168.10.x` (x בין 11 ל-110), gateway `192.168.10.254`, DNS `192.168.13.1` |
| `YOK-PC3` | 10 MANAGEMENT | `192.168.10.x` (x בין 11 ל-110), gateway `192.168.10.254`, DNS `192.168.13.1` |
| `YOK-PC4` | 11 SOFTWARE-ENG | `192.168.11.x` (x בין 11 ל-110), gateway `192.168.11.254`, DNS `192.168.13.1` |
| `YOK-PC5` | 11 SOFTWARE-ENG | `192.168.11.x` (x בין 11 ל-110), gateway `192.168.11.254`, DNS `192.168.13.1` |
| `YOK-PC6` | 11 SOFTWARE-ENG | `192.168.11.x` (x בין 11 ל-110), gateway `192.168.11.254`, DNS `192.168.13.1` |
| `YOK-PC7` | 12 AVIONICS | `192.168.12.x` (x בין 11 ל-110), gateway `192.168.12.254`, DNS `192.168.13.1` |
| `YOK-PC8` | 12 AVIONICS | `192.168.12.x` (x בין 11 ל-110), gateway `192.168.12.254`, DNS `192.168.13.1` |
| `YOK-PC9` | 12 AVIONICS | `192.168.12.x` (x בין 11 ל-110), gateway `192.168.12.254`, DNS `192.168.13.1` |
| `MR-PC1` | 180 MANAGEMENT | `192.168.180.x` (x בין 11 ל-110), gateway `192.168.180.254`, DNS `192.168.210.1` |
| `MR-PC2` | 180 MANAGEMENT | `192.168.180.x` (x בין 11 ל-110), gateway `192.168.180.254`, DNS `192.168.210.1` |
| `MR-PC3` | 180 MANAGEMENT | `192.168.180.x` (x בין 11 ל-110), gateway `192.168.180.254`, DNS `192.168.210.1` |
| `MR-PC4` | 190 GROUND-STATION | `192.168.190.x` (x בין 11 ל-110), gateway `192.168.190.254`, DNS `192.168.210.1` |
| `MR-PC5` | 190 GROUND-STATION | `192.168.190.x` (x בין 11 ל-110), gateway `192.168.190.254`, DNS `192.168.210.1` |
| `MR-PC6` | 190 GROUND-STATION | `192.168.190.x` (x בין 11 ל-110), gateway `192.168.190.254`, DNS `192.168.210.1` |
| `MR-PC7` | 200 SATELLITE-CTRL | `192.168.200.x` (x בין 11 ל-110), gateway `192.168.200.254`, DNS `192.168.210.1` |
| `MR-PC8` | 200 SATELLITE-CTRL | `192.168.200.x` (x בין 11 ל-110), gateway `192.168.200.254`, DNS `192.168.210.1` |
| `MR-PC9` | 200 SATELLITE-CTRL | `192.168.200.x` (x בין 11 ל-110), gateway `192.168.200.254`, DNS `192.168.210.1` |

<details><summary>📷 צילום מסך של כל מחשב אחרי DHCP (מהבנייה שנבדקה)</summary>

**TLV-PC1**

![TLV-PC1](images/pcs/TLV-PC1.png)

**TLV-PC2**

![TLV-PC2](images/pcs/TLV-PC2.png)

**TLV-PC3**

![TLV-PC3](images/pcs/TLV-PC3.png)

**TLV-PC4**

![TLV-PC4](images/pcs/TLV-PC4.png)

**TLV-PC5**

![TLV-PC5](images/pcs/TLV-PC5.png)

**TLV-PC6**

![TLV-PC6](images/pcs/TLV-PC6.png)

**TLV-PC7**

![TLV-PC7](images/pcs/TLV-PC7.png)

**TLV-PC8**

![TLV-PC8](images/pcs/TLV-PC8.png)

**TLV-PC9**

![TLV-PC9](images/pcs/TLV-PC9.png)

**YOK-PC1**

![YOK-PC1](images/pcs/YOK-PC1.png)

**YOK-PC2**

![YOK-PC2](images/pcs/YOK-PC2.png)

**YOK-PC3**

![YOK-PC3](images/pcs/YOK-PC3.png)

**YOK-PC4**

![YOK-PC4](images/pcs/YOK-PC4.png)

**YOK-PC5**

![YOK-PC5](images/pcs/YOK-PC5.png)

**YOK-PC6**

![YOK-PC6](images/pcs/YOK-PC6.png)

**YOK-PC7**

![YOK-PC7](images/pcs/YOK-PC7.png)

**YOK-PC8**

![YOK-PC8](images/pcs/YOK-PC8.png)

**YOK-PC9**

![YOK-PC9](images/pcs/YOK-PC9.png)

**MR-PC1**

![MR-PC1](images/pcs/MR-PC1.png)

**MR-PC2**

![MR-PC2](images/pcs/MR-PC2.png)

**MR-PC3**

![MR-PC3](images/pcs/MR-PC3.png)

**MR-PC4**

![MR-PC4](images/pcs/MR-PC4.png)

**MR-PC5**

![MR-PC5](images/pcs/MR-PC5.png)

**MR-PC6**

![MR-PC6](images/pcs/MR-PC6.png)

**MR-PC7**

![MR-PC7](images/pcs/MR-PC7.png)

**MR-PC8**

![MR-PC8](images/pcs/MR-PC8.png)

**MR-PC9**

![MR-PC9](images/pcs/MR-PC9.png)

</details>

> שדות הכתובת **אפורים בהירים** אחרי DHCP: זה רגיל. Packet Tracer צובע אותם באפור כי DHCP מילא אותם, ולא אתם.

> אם מקבלים `169.254.x.x` (*"DHCP failed. APIPA is being used"*), ראו [פתרון תקלות](#11-פתרון-תקלות). לוחצים **Static** ואז שוב **DHCP** כדי לנסות שוב.

🎉 **הרשת בנויה.** `Ctrl + S`.

---

## 9. שלב G: בודקים הכול

### I1. בדיקות ping

פותחים מחשב → **Desktop** → **Command Prompt** ומקלידים את הפקודה. (הפינג הראשון מאבד לפעמים 1 חבילה בזמן ש-ARP עובד. זה רגיל.)

![Ping](images/33-pc-command-prompt-ping.png)

| # | מאיפה | פקודה | מה מצפים לראות | מה זה מוכיח |
|---|---|---|---|---|
| 1 | TLV-PC4 | `ping 192.168.160.1` | Reply | VLANs + router-on-a-stick + HSRP |
| 2 | TLV-PC1 | `ping 192.168.13.1` | Reply | תל אביב → יקנעם: OSPF + BGP + EIGRP + redistribution |
| 3 | TLV-PC2 | `ping 192.168.210.1` | Reply | תל אביב → מצפה רמון |
| 4 | MR-PC1 | `ping 192.168.13.1` | Reply | מצפה רמון → יקנעם (בלי תרגום, בזכות ה-ACL של ה-NAT) |
| 5 | TLV-PC5 | `ping 8.8.8.8` | Reply | אינטרנט דרך ה-default route של BGP |
| 6 | MR-PC4 | `ping 8.8.8.8` | Reply | אינטרנט עם **PAT** (על MR-R-MAIN: `show ip nat translations`) |
| 7 | YOK-PC1 | `ping 8.8.8.8` | Reply | אינטרנט דרך ה-**ASA** (על ה-ASA: `show nat` → hits) |
| 8 | TLV-PC8 | `ping www.starlink.com` | Reply from 8.8.8.8 | **DNS** עובד |
| 9 | TLV-PC7 (Customer Service) | `ping 192.168.100.11` | **Destination host unreachable** | ה-**ACL** חוסם CS → Management ✔ |
| 10 | YOK-PC7 (Avionics) | `ping 192.168.10.11` | **unreachable** | ה-ACL של יקנעם ✔ |
| 11 | MR-PC7 (Satellite ctrl) | `ping 192.168.180.11` | **unreachable** | ה-ACL של מצפה רמון ✔ |
| 12 | INTERNET-SRV → **Web Browser** | `http://200.0.0.10` | דף האתר של שרת יקנעם | **static NAT** + ה-ACL של ה-ASA ✔ |

> בבדיקות 9–11 משתמשים בכתובת IP של מחשב אמיתי ב-VLAN של הניהול (`ipconfig` על TLV-PC1 מראה אותה).

> **בדיקה 12 אומרת `Request Timeout` בפעם הראשונה?** זה רגיל, זו לא טעות בתצורה. בפעם הראשונה, כל מכשיר בדרך (ISP → ASA → YOK-R-MAIN → 2 מתגים → שרת) צריך קודם ללמוד את כתובות ה-MAC של השכנים שלו (ARP), והדפדפן מוותר לפני שזה נגמר. **פשוט לוחצים שוב `Go`**: בפעם השנייה דף יקנעם נפתח (נבדק). אם עדיין יש timeout:
> 1. לוחצים **Simulation** (למטה מימין, ליד Realtime).
> 2. בדפדפן לוחצים שוב **Go**.
> 3. ב-Simulation Panel לוחצים **Play** ▶ ומחכים 20–40 שניות: הדף נטען, ואפשר לראות את המעטפות עוברות ISP → ASA → YOK-R-MAIN → YOK-SRV ובחזרה. מעולה להראות לבוחן!
> 4. לוחצים **Realtime** כדי לחזור למצב רגיל.
>
> הוכחה שזה NAT: על `YOK-ASA` מקלידים `show xlate` → `NAT from inside:192.168.13.1/32 to outside:200.0.0.10/32`, ו-`show access-list` → בשורה `eq www` יש `hitcnt` גדול מ-0.

![בדיקת Static NAT](images/35-internet-browse-static-nat.png)

### I2. בדיקת SSH + RADIUS

מ-**TLV-PC1** (VLAN של הניהול) → Command Prompt:

```
ssh -l netadmin 192.168.100.254
Password: spacexAAA1          (the user is checked by TLV-SRV over RADIUS)
TLV-R-MAIN> enable
Password: spacexEN1
TLV-R-MAIN# show standby brief
```

![SSH](images/34-pc-ssh-radius.png)

מ-**TLV-PC4** (מכירות) אותה פקודה נותנת `% Connection refused by remote host` ✔: זה `access-class 10`, SSH מתקבל רק מה-VLAN של הניהול.
מ-**TLV-PC7** (שירות לקוחות) היא נותנת `% Connection timed out; remote host not responding` ✔: כאן ה-ACL של שירות הלקוחות זורק את החבילות עוד לפני שהן מגיעות לנתב.

### I3. פקודות show שמוכיחות כל תכונה

| תכונה | מכשיר | פקודה |
|---|---|---|
| VLANs / VTP | כל מתג | `show vlan brief`, `show vtp status` |
| Trunks | DIST1 | `show interfaces trunk` |
| STP root | DIST1 (TLV/MR), MLS (YOK) | `show spanning-tree vlan 120` → "This bridge is the root" |
| Port security | מתג גישה | `show port-security` |
| DHCP snooping | מתג גישה | `show ip dhcp snooping binding` |
| HSRP | MAIN / BKP | `show standby brief` |
| OSPF | TLV-R-MAIN | `show ip ospf neighbor`, `show ip route` |
| EIGRP | YOK-R-MAIN | `show ip eigrp neighbors`, `show ip route` |
| BGP | ISP / EDGE | `show ip bgp summary`, `show ip bgp` |
| PAT | MR-R-MAIN | `show ip nat translations` (מיד אחרי ping ל-8.8.8.8) |
| ASA | YOK-ASA | `show nat`, `show xlate`, `show route`, `show access-list` |
| NTP | כל MAIN / BKP | `show ntp status` → "Clock is synchronized, stratum 2, reference is" ואז שרת הסניף: `192.168.160.1` (TLV), `192.168.13.1` (YOK), `192.168.210.1` (MR) (לוקח כמה דקות) |
| ACL | MAIN | `show access-lists` (המונים גדלים כשתעבורה נחסמת) |

**הדגמת failover של HSRP:** על `TLV-R-MAIN` מקלידים `configure terminal` → `interface g0/0` → `shutdown`.
על `TLV-R-BKP` ‏`show standby brief` אומר עכשיו **Active**, ו-TLV-PC1 עדיין יכול לעשות ping ל-`192.168.160.1`.
אחר כך `no shutdown` על MAIN, ו-MAIN חוזר להיות Active (preempt).

### 📷 כל בדיקה בבנייה שנבדקה

צילומי המסך האלה צולמו על הרשת שנבנתה **רק עם הפקודות של המדריך הזה**. המסכים שלך צריכים להיראות אותו דבר (כתובות המחשבים יכולות להיות שונות בכמה מספרים, כי DHCP נותן את הכתובת הפנויה הבאה).

**בדיקה 1: TLV-PC4 `ping 192.168.160.1` → יש תשובות**

![בדיקה 1: TLV-PC4 `ping 192.168.160.1` → יש תשובות](images/tests/t01-TLV-PC4.png)

**בדיקה 2: TLV-PC1 `ping 192.168.13.1` → יש תשובות (תל אביב → יקנעם)**

![בדיקה 2: TLV-PC1 `ping 192.168.13.1` → יש תשובות (תל אביב → יקנעם)](images/tests/t02-TLV-PC1.png)

**בדיקה 3: TLV-PC2 `ping 192.168.210.1` → יש תשובות (תל אביב → מצפה רמון)**

![בדיקה 3: TLV-PC2 `ping 192.168.210.1` → יש תשובות (תל אביב → מצפה רמון)](images/tests/t03-TLV-PC2.png)

**בדיקה 4: MR-PC1 `ping 192.168.13.1` → יש תשובות**

![בדיקה 4: MR-PC1 `ping 192.168.13.1` → יש תשובות](images/tests/t04-MR-PC1.png)

**בדיקה 5: TLV-PC5 `ping 8.8.8.8` → יש תשובות (אינטרנט)**

![בדיקה 5: TLV-PC5 `ping 8.8.8.8` → יש תשובות (אינטרנט)](images/tests/t05-TLV-PC5.png)

**בדיקה 6: MR-PC4 `ping 8.8.8.8` → יש תשובות (PAT)**

![בדיקה 6: MR-PC4 `ping 8.8.8.8` → יש תשובות (PAT)](images/tests/t06-MR-PC4.png)

**בדיקה 6, על MR-R-MAIN: `show ip nat translations` → הכתובת של המחשב מתורגמת**

![בדיקה 6, על MR-R-MAIN: `show ip nat translations` → הכתובת של המחשב מתורגמת](images/tests/t06b-MR-R-MAIN.png)

**בדיקה 7: YOK-PC1 `ping 8.8.8.8` → יש תשובות (דרך ה-ASA)**

![בדיקה 7: YOK-PC1 `ping 8.8.8.8` → יש תשובות (דרך ה-ASA)](images/tests/t07-YOK-PC1.png)

**בדיקה 7, על YOK-ASA: `show nat` → `translate_hits` גדל**

![בדיקה 7, על YOK-ASA: `show nat` → `translate_hits` גדל](images/tests/t07b-YOK-ASA.png)

**בדיקה 8: TLV-PC8 `ping www.starlink.com` → תשובות מ-8.8.8.8 (DNS)**

![בדיקה 8: TLV-PC8 `ping www.starlink.com` → תשובות מ-8.8.8.8 (DNS)](images/tests/t08-TLV-PC8.png)

**בדיקה 9: TLV-PC7 `ping 192.168.100.11` → Destination host unreachable (ACL)**

![בדיקה 9: TLV-PC7 `ping 192.168.100.11` → Destination host unreachable (ACL)](images/tests/t09-TLV-PC7.png)

**בדיקה 10: YOK-PC7 `ping 192.168.10.11` → unreachable (ACL)**

![בדיקה 10: YOK-PC7 `ping 192.168.10.11` → unreachable (ACL)](images/tests/t10-YOK-PC7.png)

**בדיקה 11: MR-PC7 `ping 192.168.180.11` → unreachable (ACL)**

![בדיקה 11: MR-PC7 `ping 192.168.180.11` → unreachable (ACL)](images/tests/t11-MR-PC7.png)

**בדיקה 12, לחיצה ראשונה על Go: `Request Timeout` (המכשירים עדיין לומדים כתובות MAC): לוחצים שוב Go**

![בדיקה 12, לחיצה ראשונה על Go: `Request Timeout` (המכשירים עדיין לומדים כתובות MAC): לוחצים שוב Go](images/tests/t12a-first-try-timeout.png)

**בדיקה 12: INTERNET-SRV → Web Browser → `http://200.0.0.10` → Go בפעם השנייה → דף האתר של יקנעם (static NAT)**

![בדיקה 12: INTERNET-SRV → Web Browser → `http://200.0.0.10` → Go בפעם השנייה → דף האתר של יקנעם (static NAT)](images/tests/t12-INTERNET-SRV.png)

**בדיקה 12 בדרך השנייה: הדף נטען במצב Simulation עם Play**

![בדיקה 12 בדרך השנייה: הדף נטען במצב Simulation עם Play](images/tests/t12b-simulation-panel.png)

**בדיקת SSH: TLV-PC1 `ssh -l netadmin 192.168.100.254` → התחברות דרך RADIUS → `show standby brief`**

![בדיקת SSH: TLV-PC1 `ssh -l netadmin 192.168.100.254` → התחברות דרך RADIUS → `show standby brief`](images/tests/t13-TLV-PC1.png)

**בדיקת SSH: TLV-PC7 → `Connection timed out` (ה-ACL של שירות הלקוחות)**

![בדיקת SSH: TLV-PC7 → `Connection timed out` (ה-ACL של שירות הלקוחות)](images/tests/t14-TLV-PC7.png)

**בדיקת SSH: TLV-PC4 → `Connection refused by remote host` (access-class 10)**

![בדיקת SSH: TLV-PC4 → `Connection refused by remote host` (access-class 10)](images/tests/t15-TLV-PC4.png)

---

## 10. משימות מבחן: מתרגלים את מה שהבוחן ישאל

הרשת עובדת, אבל **זה רק חצי מהמבחן**. הבוחן:

1. יבקש **להסביר** תכונה ו**להראות** אותה בפרויקט;
2. ישאל **"מה קורה אם…"** וירצה לראות את זה בשידור חי;
3. יבקש **להוסיף** משהו (מחשב, מחלקה, חוק…);
4. **ישבור** משהו כשלא מסתכלים ויבקש **למצוא ולתקן** את זה.

בפרק הזה יש משימה לכל אחד מהם. **לפני כל משימה: `Ctrl + S`, ואז `File` → `Save As` → `SpaceX-Amir-practice.pkt`**, כדי שהקובץ האמיתי יישאר נקי.
אחרי המשימות, סוגרים את קובץ התרגול **בלי לשמור** ופותחים שוב את `SpaceX-Amir.pkt`.

> **איך עונים על כל שאלה (4 חלקים, פחות מדקה):**
> 1. **מה זה** (משפט אחד) → 2. **למה** (איזו בעיה זה פותר) → 3. **איפה** בפרויקט שלי (מכשיר + ממשק) → 4. **מראים** (מקלידים את פקודת ה-`show` ומצביעים על השורה).
> עוד על המבחן: [docs/exam-guide.md](../../docs/exam-guide.md).

### 10.1 מסבירים ומראים (30 שאלות)

קודם מנסים לענות בקול, **ורק אז** פותחים את התשובה.

<details><summary><b>Q1. מה זה VLAN ולמה השתמשת ב-VLANs?</b></summary>

**מה:** VLAN מחלק רשת מתגים פיזית אחת לכמה רשתות לוגיות נפרדות. **למה:** כל מחלקה היא broadcast domain משלה, כלומר פחות תעבורת broadcast ויותר אבטחה (מחלקות מדברות רק דרך הנתב, ושם אפשר לסנן אותן עם ACLs).
**איפה:** VLANs של תל אביב 100/120/140/160, יקנעם 10/11/12/13, מצפה רמון 180/190/200/210.
**מראים:** על `TLV-SW-DIST1`: `show vlan brief` → מצביעים על `120 STARLINK-SALES`.
</details>

<details><summary><b>Q2. מה זה trunk? מה זה 802.1Q?</b></summary>

trunk הוא קישור שנושא **הרבה VLANs** בכבל אחד. 802.1Q הוא התקן שמוסיף **תג** של 4 בתים עם מספר ה-VLAN לכל frame, כדי שהצד השני ידע לאיזה VLAN הוא שייך. (ה-native VLAN, כאן VLAN 1, נשלח בלי תג.)
**מראים:** `TLV-SW-DIST1`: `show interfaces trunk` → Fa0/1–4, Fa0/24, Gig0/1 במצב trunking, `802.1q`.
</details>

<details><summary><b>Q3. מה זה VTP? איזה מתג הוא השרת? מה קורה אם יוצרים VLAN על לקוח?</b></summary>

VTP מעתיק את רשימת ה-VLANs מה**שרת** לכל ה**לקוחות** באותו domain (אותו domain name ואותה סיסמה). DIST1 הוא השרת בכל סניף. על לקוח **אי אפשר** ליצור VLAN: מקבלים `VTP VLAN configuration not allowed when device is in CLIENT mode`.
**מראים:** `TLV-SW-SALES`: `show vtp status` → `VTP Operating Mode : Client`, `VTP Domain Name : TLV`.
</details>

<details><summary><b>Q4. מה זה STP ולמה צריך אותו כאן?</b></summary>

לכל מתג מחלקה יש **שני** חיבורי uplink (DIST1 ו-DIST2). שני מסלולים יוצרים **לולאה**, ובלולאה הודעות broadcast מסתובבות לנצח (broadcast storm). STP חוסם uplink אחד ופותח אותו אוטומטית אם השני נשבר. משתמשים ב-**Rapid PVST+**: עץ אחד לכל VLAN, מתייצב תוך שנייה בערך.
**מראים:** `TLV-SW-SALES`: `show spanning-tree vlan 120` → uplink אחד `Root FWD`, השני `Altn BLK`.
</details>

<details><summary><b>Q5. איזה מתג הוא ה-root bridge, ולמה בחרת בו?</b></summary>

ה-root הוא המתג עם ה-**bridge ID הנמוך ביותר** (priority + MAC). אנחנו קובעים אותו בעצמנו עם `spanning-tree vlan … root primary` (priority 24576) על **DIST1**, שמחובר ל-**R-MAIN** (השער הפעיל), כדי שהתעבורה תזרום בדרך הקצרה ביותר. DIST2 הוא `root secondary` (28672), ה-root של הגיבוי. ביקנעם ה-root הוא ה-3560 **YOK-MLS-CORE**.
**מראים:** `TLV-SW-DIST1`: `show spanning-tree vlan 120` → `This bridge is the root`.
</details>

<details><summary><b>Q6. מה זה PortFast ו-BPDU Guard?</b></summary>

**PortFast:** פורט של מחשב עובר מיד ל-forwarding במקום לעבור את כל מצבי ה-STP, כך שהמחשב מקבל DHCP מהר. **BPDU Guard:** אם BPDU (הודעת STP, כלומר **מתג**) מגיע לפורט עם PortFast, הפורט עובר ל-**err-disabled**, כך שאף אחד לא יכול לחבר מתג לפורט של מחשב וליצור לולאה או לתקוף את STP.
**מראים:** `TLV-SW-SALES`: `show running-config interface fa0/1` → `spanning-tree portfast`, `spanning-tree bpduguard enable`.
</details>

<details><summary><b>Q7. מה זה port security? מה המשמעות של max 2 / sticky / shutdown?</b></summary>

Port security מגביל **אילו כתובות MAC** יכולות להשתמש בפורט. `maximum 2` = לכל היותר 2 מכשירים. `sticky` = המתג לומד את כתובות ה-MAC לבד וכותב אותן ל-running-config. `violation shutdown` = כתובת MAC שלישית (זרה) סוגרת את הפורט (err-disabled).
**מראים:** `TLV-SW-SALES`: `show port-security` ו-`show port-security address` (כתובת ה-MAC שנלמדה של TLV-PC4).
</details>

<details><summary><b>Q8. איך מחשב מקבל כתובת IP? (DHCP, DORA)</b></summary>

**D**iscover (המחשב שולח broadcast "יש פה שרת DHCP?") → **O**ffer (השרת מציע כתובת) → **R**equest (המחשב מבקש אותה) → **A**ck (השרת מאשר). כאן השרת נמצא ב-VLAN אחר, ולכן הנתב מעביר את הבקשה (Q9).
**מראים:** TLV-PC4 → Command Prompt → `ipconfig /all` → כתובת `192.168.120.x`, gateway `192.168.120.254`, DNS `192.168.160.1`.
</details>

<details><summary><b>Q9. מה זה <code>ip helper-address</code>? למה צריך אותו?</b></summary>

נתבים **לא מעבירים broadcast**, ו-DHCP Discover הוא broadcast. `ip helper-address 192.168.160.1` על תת-הממשק של ה-VLAN בנתב הופך את ה-broadcast ל-**unicast** לשרת. הנתב כותב בבקשה את הכתובת שלו (למשל `192.168.120.252`), והשרת משתמש בה כדי לבחור את ה-**pool** הנכון (זה שה-gateway שלו נמצא ב-192.168.120.0/24).
**מראים:** `TLV-R-MAIN`: `show running-config | section 0.120`.
</details>

<details><summary><b>Q10. מה זה DHCP snooping ואיזו התקפה הוא עוצר?</b></summary>

הוא עוצר **שרת DHCP מזויף** (rogue: שרת שנותן את הכתובת של התוקף בתור gateway → man-in-the-middle) ו-**DHCP starvation**. רק פורטים **מהימנים** (ה-uplinks לכיוון השרת האמיתי) יכולים לשלוח DHCP Offers/Acks; פורטים לא מהימנים (מחשבים) יכולים רק לשלוח בקשות. המתג גם בונה **binding table** (MAC ↔ IP ↔ פורט).
**מראים:** `TLV-SW-SALES`: `show ip dhcp snooping` (פורטים מהימנים = Gig0/1, Gig0/2) ו-`show ip dhcp snooping binding`.
</details>

<details><summary><b>Q11. מה זה router-on-a-stick?</b></summary>

פורט נתב פיזי אחד (`gi0/0`) מחולק ל-**תתי-ממשקים**, אחד לכל VLAN (`gi0/0.100`, `.120`, `.140`, `.160`). בכל אחד יש `encapsulation dot1Q <vlan>` והוא השער של ה-VLAN הזה. כך תעבורה עוברת **בין VLANs** (inter-VLAN routing).
**מראים:** `TLV-R-MAIN`: `show ip interface brief` → 4 תתי-הממשקים `up up`.
</details>

<details><summary><b>Q12. מה זה HSRP? מי active, ולמה?</b></summary>

HSRP גורם לשני נתבים לחלוק **שער וירטואלי אחד** (`.254`). המחשבים משתמשים ב-`.254`; אם MAIN מת, BKP לוקח את אותה כתובת והמחשבים לא מרגישים. **MAIN הוא Active** כי יש לו priority **110** (ל-BKP יש את ברירת המחדל 100). `preempt` = כש-MAIN חוזר הוא לוקח בחזרה את תפקיד ה-Active. Hellos כל 3 שניות, hold time 10 שניות.
**מראים:** `TLV-R-MAIN`: `show standby brief` → `Active`, `local`, Virtual IP `192.168.120.254`. הדגמה חיה: [10.2 הדגמה 1](#102-מה-קורה-אם-הדגמות-חיות).
</details>

<details><summary><b>Q13. למה למתג יש כתובת IP (SVI) אם הוא מכשיר שכבה 2?</b></summary>

ה-IP לא משמש למיתוג. הוא קיים רק כדי ש**מנהל הרשת יוכל לנהל** את המתג מרחוק (SSH). הוא נמצא על `interface vlan 100` (ה-VLAN של MANAGEMENT), ו-`ip default-gateway 192.168.100.254` מאפשר למנהלים ברשתות אחרות להגיע אליו.
**מראים:** `TLV-SW-SALES`: `show ip interface brief` → `Vlan100 192.168.100.244 up`.
</details>

<details><summary><b>Q14. SSH מול Telnet. מה SSH צריך?</b></summary>

Telnet שולח הכול, **כולל סיסמאות, כטקסט גלוי**. SSH מצפין. SSH צריך: hostname, `ip domain-name`, **מפתחות RSA** (`crypto key generate rsa`), משתמש, ו-`transport input ssh` על קווי ה-VTY.
**מראים:** `TLV-R-MAIN`: `show ip ssh` → `SSH Enabled - version 2.0`.
</details>

<details><summary><b>Q15. מה זה AAA? RADIUS מול TACACS+?</b></summary>

**A**uthentication (מי מתחבר?), **A**uthorization (מה מותר לעשות?), **A**ccounting (מה נעשה?). משתמשי הניהול נשמרים **באופן מרכזי** על השרת (מקום אחד להוסיף/למחוק מנהל). **RADIUS**: UDP, מצפין רק את הסיסמה, תקן פתוח (משמש כאן). **TACACS+**: TCP, מצפין את כל החבילה, של Cisco, מפריד בין שלושת ה-A.
**איפה:** `aaa new-model`, `radius-server host 192.168.160.1 key spacexRAD`, `aaa authentication login default group radius local` → קודם RADIUS, משתמש מקומי אם השרת לא עונה.
**מראים:** SSH מ-TLV-PC1 עם `netadmin` (משתמש שקיים **רק** על השרת).
</details>

<details><summary><b>Q16. איך דאגת שרק אנשי ה-IT יוכלו לנהל את הנתבים?</b></summary>

`access-list 10 permit 192.168.100.0 0.0.0.255` + `access-class 10 in` על `line vty 0 4`: SSH מתקבל **רק** מה-VLAN של MANAGEMENT. ובנוסף `transport input ssh`.
**מראים:** SSH מ-TLV-PC1 עובד; מ-TLV-PC4 (מכירות) → `% Connection refused by remote host` (זה `access-class 10`). מ-TLV-PC7 (שירות לקוחות) → `% Connection timed out` (ה-ACL של שירות הלקוחות זורק את זה עוד קודם).
</details>

<details><summary><b>Q17. Standard ACL מול extended ACL? איפה שמים כל אחד?</b></summary>

**Standard** (1–99): בודק **רק את כתובת המקור** → שמים אותו **קרוב ליעד** (לדוגמה: ACL 10 על קווי ה-VTY). **Extended** (100–199 או עם שם): מקור, יעד, פרוטוקול, פורט → שמים אותו **קרוב למקור** (לדוגמה: `BLOCK-140-TO-MGMT` **in** על `gi0/0.140`, כך שתעבורה חסומה נזרקת ברגע שהיא נכנסת לנתב). כל ACL מסתיים ב-`deny any` נסתר, ולכן כתבנו `permit ip any any`.
**מראים:** `TLV-R-MAIN`: `show access-lists` → המונים `(n match(es))` גדלים אחרי ש-TLV-PC7 עושה ping ל-VLAN של MANAGEMENT.
</details>

<details><summary><b>Q18. מה זה OSPF? מה זה areas? מה זה router-id?</b></summary>

OSPF הוא פרוטוקול ניתוב **link-state**: כל נתב לומד את המפה המלאה של ה-area ומחשב את המסלול הקצר ביותר (Dijkstra, cost = bandwidth). **Areas** מגבילים את גודל המפה; area 0 הוא ה-backbone. תל אביב = area 0, מצפה רמון = area 1. ה-**router-id** (`1.1.1.1`) הוא השם של הנתב ב-OSPF.
**מראים:** `TLV-R-MAIN`: `show ip ospf neighbor` → 1.1.1.2 (BKP) ו-1.1.1.3 (EDGE) `FULL`.
</details>

<details><summary><b>Q19. מה הם נתיבי ה-<code>O E2</code> בטבלת הניתוב?</b></summary>

נתיבי OSPF **חיצוניים**: נתיבים שהגיעו מ**פרוטוקול אחר** (כאן BGP, שעבר redistribution ב-EDGE עם `redistribute bgp 100 subnets`). E2 = ה-cost נשאר אותו דבר בתוך ה-area (ברירת המחדל לנתיבים שעברו redistribution); E1 היה מוסיף את ה-cost הפנימי. `O*E2 0.0.0.0/0` הוא ה-default route שמגיע מ-`default-information originate`.
**מראים:** `TLV-R-MAIN`: `show ip route` → `O E2 192.168.10.0/24 …`.
</details>

<details><summary><b>Q20. מה זה EIGRP? מה הם נתיבי <code>D EX</code>? למה EIGRP צריך metric ל-redistribution?</b></summary>

EIGRP הוא פרוטוקול **advanced distance-vector** של Cisco (אלגוריתם DUAL, שומר נתיב גיבוי = feasible successor). ביקנעם משתמשים ב-AS 20 (חייב להיות זהה בכל הנתבים). `D EX` = נתיבי EIGRP חיצוניים (מ-BGP). ה-metric של EIGRP משתמש ב-bandwidth, delay, reliability, load ו-MTU, ולנתיב שמגיע מ-BGP אין אף אחד מהם, ולכן נותנים לו: `redistribute bgp 200 metric 1544 2000 255 1 1500`.
**מראים:** `YOK-R-MAIN`: `show ip eigrp neighbors`, `show ip route` → `D EX`.
</details>

<details><summary><b>Q21. מה זה BGP? מה זה AS? למה BGP ולא OSPF מול ה-ISP?</b></summary>

BGP הוא פרוטוקול הניתוב **בין ארגונים** (autonomous systems). **AS** הוא רשת בניהול אחד עם מספר משלה: TLV 100, YOK 200, MR 300, ISP 400. שכנים ב-AS שונים = **eBGP**. לא מריצים OSPF מול ה-ISP כי לא רוצים לשתף את המפה הפנימית שלנו, ו-BGP מאפשר **לבחור בדיוק מה לפרסם** (`network … mask …`: רק את הרשתות של הסניף שלנו).
**מראים:** `ISP`: `show ip bgp summary` → 3 שכנים, 4 prefixes לכל אחד; `show ip bgp`.
</details>

<details><summary><b>Q22. איך תל אביב לומדת את הרשתות של יקנעם? תאר את כל המסלול.</b></summary>

YOK-R-MAIN/BKP → (EIGRP) → YOK-R-EDGE → `network … mask` ב-BGP → (eBGP) → ISP → (eBGP) → TLV-R-EDGE → `redistribute bgp 100 subnets` לתוך OSPF → TLV-R-MAIN רואה `O E2 192.168.10.0/24`.
**מראים:** על TLV-PC1 → Command Prompt → `tracert 192.168.13.1` → `192.168.100.252` (TLV-R-MAIN) → `200.1.0.2` (TLV-R-EDGE) → `200.3.0.2` (ISP) → `200.4.0.1` (YOK-R-EDGE) → YOK-R-MAIN → `192.168.13.1`.
</details>

<details><summary><b>Q23. מה זה NAT? Static מול dynamic מול PAT? איפה כל אחד בפרויקט?</b></summary>

NAT מחליף כתובות פרטיות (192.168.x.x, שלא ניתנות לניתוב באינטרנט) בכתובות ציבוריות. **Static**: פרטית אחת ↔ ציבורית אחת, תמיד (YOK-SRV `192.168.13.1` ↔ `200.0.0.10` ב-ASA, כדי שהאינטרנט יוכל להגיע אליו). **Dynamic**: מתוך pool של כתובות ציבוריות. **PAT (overload)**: הרבה פרטיות → כתובת ציבורית **אחת**, ומבדילים ביניהן לפי **מספרי פורט** (ב-ASA עבור יקנעם, ב-MR-R-MAIN/BKP עבור מצפה רמון).
Inside local / inside global: הכתובת הפרטית / הכתובת שהאינטרנט רואה.
**מראים:** `MR-R-MAIN`: `show ip nat translations` מיד אחרי `ping 8.8.8.8` מ-MR-PC4; `YOK-ASA`: `show xlate`.
</details>

<details><summary><b>Q24. מה זה ASA? מה הן רמות אבטחה (security levels)?</b></summary>

**חומת אש** (firewall). לכל ממשק יש `nameif` ו-**security level** (0–100). תעבורה מרמה **גבוהה** לרמה **נמוכה** מותרת (inside 100 → outside 0); מנמוכה לגבוהה היא **חסומה**, אלא אם ACL מאשר אותה (`OUTSIDE-IN` מאשר רק HTTP לשרת ותשובות ל-ping). ה-ASA הוא **stateful**: עם `inspect icmp/http/dns` הוא זוכר שיחות ומאפשר לתשובות לחזור.
**מראים:** `YOK-ASA`: `show nameif`, `show access-list`, `show nat`.
</details>

<details><summary><b>Q25. למה השתמשת בכבלי Serial? מה זה DCE ו-DTE? למה <code>clock rate</code>?</b></summary>

קווים טוריים מדמים קווי WAN בין אתרים. צד אחד הוא **DCE** (ציוד הספק, נותן את השעון = המהירות) וצד אחד הוא **DTE**. צריך `clock rate 2000000` **בצד ה-DCE**. בבנייה הזו המכשיר הראשון שלוחצים עליו (EDGE / ISP) הוא ה-DCE.
**מראים:** `TLV-R-EDGE`: `show controllers s0/0/0` → `DCE V.35, clock rate 2000000`.
</details>

<details><summary><b>Q26. כבל straight-through מול cross-over?</b></summary>

Straight-through מחבר סוגים **שונים** של מכשירים (מחשב↔מתג, נתב↔מתג). Cross-over מחבר מכשירים **מאותו סוג** (מתג↔מתג, נתב↔נתב, מחשב↔מחשב) כי צריך להחליף בין השליחה לקבלה. (למכשירים מודרניים יש Auto-MDIX, אבל המבחן רוצה את הכלל הקלאסי.)
</details>

<details><summary><b>Q27. מה זה NTP ולמה צריך אותו? מה זה stratum?</b></summary>

NTP מסנכרן את השעונים של כל המכשירים, כך ש**הזמנים ביומנים נכונים** (ותעודות עובדות). Stratum = המרחק משעון הייחוס: השרת כאן הוא stratum 1, והנתבים הופכים ל-stratum 2. משתמשים ב-**authentication** של NTP (מפתח 1) כדי שאף אחד לא יוכל לתת לנו שעה מזויפת.
**מראים:** `TLV-R-MAIN`: `show ntp status` → `Clock is synchronized, stratum 2, reference is 192.168.160.1` (מחכים כמה דקות אחרי הבנייה).
</details>

<details><summary><b>Q28. מה זה Syslog? מה הן רמות החומרה (severity levels)?</b></summary>

כל המכשירים שולחים את ההודעות שלהם לשרת אחד, כך שמנהל הרשת רואה הכול במקום אחד. רמות 0–7: 0 emergency, 1 alert, 2 critical, 3 error, 4 warning, 5 notification, 6 informational, 7 debugging.
**מראים:** TLV-SRV → Services → SYSLOG: ההודעות של TLV-R-MAIN (עושים shut/no shut לתת-ממשק שלא בשימוש כדי ליצור הודעה).
</details>

<details><summary><b>Q29. מה DNS עושה? הראה את זה.</b></summary>

מתרגם **שם** לכתובת IP (A record). **מראים:** TLV-PC1 → `nslookup www.starlink.com` → `8.8.8.8`; Web Browser → `http://www.spacex.com`.
</details>

<details><summary><b>Q30. מה זה "Gateway of last resort"?</b></summary>

ה-default route `0.0.0.0/0`: לאן נתב שולח חבילות לרשתות שהוא לא מכיר (האינטרנט). על TLV-R-EDGE זה נתיב סטטי ל-ISP, ו-`default-information originate` נותן אותו ל-MAIN/BKP דרך OSPF. ביקנעם ל-YOK-R-MAIN יש default סטטי ל-ASA (`10.10.10.1`), ו-`redistribute static` נותן אותו לשאר הנתבים של יקנעם.
**מראים:** `TLV-R-MAIN`: `show ip route` → `Gateway of last resort is 200.1.0.2`.
</details>

### 10.2 מה קורה אם… (הדגמות חיות)

כל הדגמה עושים על **קובץ התרגול**. בכל אחת: מה עושים, מה רואים, ואיך מחזירים למצב הקודם.

#### הדגמה 1: הנתב הראשי מת (HSRP)

1. פותחים את `TLV-PC1` → Desktop → Command Prompt → מקלידים `ping -t 192.168.160.1` (`-t` = ping בלי סוף).
2. פותחים את `TLV-R-MAIN` → CLI → מתחברים → מקלידים:
   ```
   enable
   configure terminal
   interface gi0/0
    shutdown
   ```
3. **מה רואים:** במחשב כמה `Request timed out` (בערך 10 שניות, ה-hold time של HSRP), ואז התשובות **חוזרות**. על `TLV-R-BKP`: `show standby brief` → **`Active`** בכל 4 הקבוצות.
4. **למה:** BKP הפסיק לשמוע את ה-hellos של MAIN ולקח את הכתובת הווירטואלית `.254`. המחשבים לא שינו כלום.
5. **מחזירים:** על TLV-R-MAIN `no shutdown`. אחרי כמה שניות MAIN חוזר להיות Active (בזכות `preempt`). במחשב לוחצים `Ctrl + C` כדי לעצור את ה-ping.

<details><summary>📷 צילומי מסך של ההדגמה הזו, מהבנייה שנבדקה</summary>

**1. TLV-PC1 מריץ ping -t 192.168.160.1**

![1. TLV-PC1 מריץ ping -t 192.168.160.1](images/demos/d1-1-ping-running.png)

**2. TLV-R-MAIN: interface g0/0 shutdown**

![2. TLV-R-MAIN: interface g0/0 shutdown](images/demos/d1-2-main-shutdown.png)

**3. המחשב מאבד כמה פינגים, ואז התשובות חוזרות (BKP לקח את המקום)**

![3. המחשב מאבד כמה פינגים, ואז התשובות חוזרות (BKP לקח את המקום)](images/demos/d1-3-pc-timeouts-then-replies.png)

**4. TLV-R-BKP: show standby brief → Active**

![4. TLV-R-BKP: show standby brief → Active](images/demos/d1-4-bkp-active.png)

**5. TLV-R-MAIN: no shutdown → הוא לוקח בחזרה את ה-Active (preempt)**

![5. TLV-R-MAIN: no shutdown → הוא לוקח בחזרה את ה-Active (preempt)](images/demos/d1-5-main-back.png)

**6. Ctrl+C במחשב: רק 4 מתוך 112 פינגים אבדו**

![6. Ctrl+C במחשב: רק 4 מתוך 112 פינגים אבדו](images/demos/d1-6-ping-stopped.png)

</details>

#### הדגמה 2: כבל uplink נחתך (STP)

1. על `TLV-SW-SALES`: `show spanning-tree vlan 120` → רושמים איזה uplink הוא `Root FWD` ואיזה `Altn BLK`.
2. על `TLV-PC4`: `ping -t 192.168.160.1`.
3. על `TLV-SW-DIST1`: `configure terminal` → `interface fa0/2` → `shutdown` (זה הכבל ל-SALES).
4. **מה רואים:** לכל היותר פינג אחד או שניים שאבדו. על TLV-SW-SALES `show spanning-tree vlan 120` → ה-uplink שהיה `BLK` הוא עכשיו **`Root FWD`**.
5. **למה:** Rapid STP פתח את מסלול הגיבוי כי המסלול הראשי נעלם.
6. **מחזירים:** על DIST1 `no shutdown`.

<details><summary>📷 צילומי מסך של ההדגמה הזו, מהבנייה שנבדקה</summary>

**1. TLV-SW-SALES לפני: Gi0/2 הוא Altn BLK**

![1. TLV-SW-SALES לפני: Gi0/2 הוא Altn BLK](images/demos/d2-1-sales-stp-before.png)

**2. TLV-SW-DIST1: הקישור למכירות נסגר**

![2. TLV-SW-DIST1: הקישור למכירות נסגר](images/demos/d2-2-dist1-shutdown.png)

**3. TLV-SW-SALES אחרי: Gi0/2 הוא עכשיו Root FWD**

![3. TLV-SW-SALES אחרי: Gi0/2 הוא עכשיו Root FWD](images/demos/d2-3-sales-stp-after.png)

**4. TLV-PC4 עדיין עושה ping (0% איבוד)**

![4. TLV-PC4 עדיין עושה ping (0% איבוד)](images/demos/d2-4-pc4-ping.png)

**5. TLV-SW-DIST1: no shutdown**

![5. TLV-SW-DIST1: no shutdown](images/demos/d2-5-dist1-restored.png)

</details>

#### הדגמה 3: מחברים מחשב נייד זר (port security)

1. על `TLV-PC1` → הלשונית **Config** → **FastEthernet0** → רושמים את ה-**MAC Address**.
2. על `TLV-SW-MGMT`:
   ```
   configure terminal
   interface fa0/1
    switchport port-security maximum 1
   ```
   (בשביל ההדגמה מאשרים רק מכשיר אחד, PC1, שכבר נלמד)
3. על `TLV-PC1` → Config → FastEthernet0 → משנים את ה-MAC Address ל-`0000.1111.2222` (עכשיו זה "מחשב אחר") → Desktop → Command Prompt → `ping 192.168.100.254`.
4. **מה רואים:** ה-ping נכשל ונקודת הקישור של PC1 הופכת ל**אדומה**. על TLV-SW-MGMT: `show port-security interface fa0/1` → `Port Status : Secure-shutdown`, `Security Violation Count : 1`.
5. **מחזירים:** מחזירים למחשב את כתובת ה-MAC שרשמתם. על המתג:
   ```
   interface fa0/1
    switchport port-security maximum 2
    shutdown
    no shutdown
   ```
   פורט שנמצא ב-err-disabled **חוזר רק עם `shutdown` + `no shutdown`**.

<details><summary>📷 צילומי מסך של ההדגמה הזו, מהבנייה שנבדקה</summary>

**1. TLV-PC1 → Config → FastEthernet0: כתובת ה-MAC האמיתית**

![1. TLV-PC1 → Config → FastEthernet0: כתובת ה-MAC האמיתית](images/demos/d3-1-pc1-mac.png)

**2. TLV-SW-MGMT: maximum 1 → Port Status Secure-up, ה-MAC של המחשב נלמד**

![2. TLV-SW-MGMT: maximum 1 → Port Status Secure-up, ה-MAC של המחשב נלמד](images/demos/d3-2-max1.png)

**3. TLV-PC1: ה-MAC שונה ל-0000.1111.2222 ("מחשב אחר")**

![3. TLV-PC1: ה-MAC שונה ל-0000.1111.2222 ("מחשב אחר")](images/demos/d3-3-pc1-new-mac.png)

**4. ה-ping נכשל**

![4. ה-ping נכשל](images/demos/d3-4-pc1-ping-fails.png)

**5. המתג: PSECURE_VIOLATION, הפורט ב-err-disabled → Secure-shutdown, Violation Count 1**

![5. המתג: PSECURE_VIOLATION, הפורט ב-err-disabled → Secure-shutdown, Violation Count 1](images/demos/d3-5-secure-shutdown.png)

**6. מחזירים: ה-MAC שוחזר, maximum 2, shutdown + no shutdown → Secure-up**

![6. מחזירים: ה-MAC שוחזר, maximum 2, shutdown + no shutdown → Secure-up](images/demos/d3-7-restored.png)

**7. TLV-PC1 עושה ping שוב**

![7. TLV-PC1 עושה ping שוב](images/demos/d3-8-pc1-ping-works.png)

</details>

#### הדגמה 4: שרת DHCP מזויף (DHCP snooping)

1. מציבים **Server** חדש ליד TLV-SW-SALES, ונותנים לו את השם `ROGUE`. כבל: **Copper Straight-Through** `ROGUE FastEthernet0` → `TLV-SW-SALES FastEthernet0/4`. (אם כבר השתמשתם ב-Fa0/4 במשימה 1, לוקחים כל פורט פנוי, למשל Fa0/6, ומשתמשים במספר הזה בהמשך.)
2. על `TLV-SW-SALES` פותחים את הפורט (הוא נסגר כי לא היה בשימוש):
   ```
   configure terminal
   interface fa0/4
    switchport mode access
    switchport access vlan 120
    no shutdown
   ```
3. `ROGUE` → Desktop → IP Configuration → Static `192.168.120.200` / `255.255.255.0`. ‏Services → DHCP → **On** → עורכים את `serverPool`: Default Gateway `192.168.120.200`, Start IP `192.168.120.150` → **Save**.
4. על `TLV-PC4` → IP Configuration → לוחצים **Static**, ואז שוב **DHCP**.
5. **מה רואים:** PC4 עדיין מקבל gateway **`192.168.120.254`** (מהשרת האמיתי), אף פעם לא `.200`. על המתג: `show ip dhcp snooping` → Fa0/4 **לא** מהימן.
6. **למה:** ה-Offers של השרת המזויף מגיעים לפורט **לא מהימן**, ולכן המתג זורק אותם.
7. **מחזירים:** מוחקים את `ROGUE` (מסמנים → `Delete`), ועל המתג `interface fa0/4` → `shutdown`.

<details><summary>📷 צילומי מסך של ההדגמה הזו, מהבנייה שנבדקה</summary>

**1. Server הוצב מתחת ל-TLV-SW-SALES**

![1. Server הוצב מתחת ל-TLV-SW-SALES](images/demos/d4-1-rogue-placed.png)

**2. Config → Display Name ROGUE**

![2. Config → Display Name ROGUE](images/demos/d4-2-rename.png)

**3. מחובר בכבל ל-TLV-SW-SALES Fa0/4**

![3. מחובר בכבל ל-TLV-SW-SALES Fa0/4](images/demos/d4-3-rogue-cabled.png)

**4. TLV-SW-SALES: Fa0/4 נפתח ב-VLAN 120**

![4. TLV-SW-SALES: Fa0/4 נפתח ב-VLAN 120](images/demos/d4-4-sales-fa04.png)

**5. ROGUE: IP סטטי 192.168.120.200**

![5. ROGUE: IP סטטי 192.168.120.200](images/demos/d4-5-rogue-ip.png)

**6. ROGUE → Services → DHCP On, gateway .200, start .150 → Save**

![6. ROGUE → Services → DHCP On, gateway .200, start .150 → Save](images/demos/d4-6-rogue-dhcp-on.png)

**7. TLV-PC4 מחדש כתובת: עדיין הכתובת מהשרת האמיתי (gateway 192.168.120.254), אף פעם לא .150/.200**

![7. TLV-PC4 מחדש כתובת: עדיין הכתובת מהשרת האמיתי (gateway 192.168.120.254), אף פעם לא .150/.200](images/demos/d4-7-pc4-dhcp.png)

**8. TLV-SW-SALES: show ip dhcp snooping → Fa0/4 לא מהימן, רק ה-uplinks ‏Gi0/1–2 מהימנים**

![8. TLV-SW-SALES: show ip dhcp snooping → Fa0/4 לא מהימן, רק ה-uplinks ‏Gi0/1–2 מהימנים](images/demos/d4-8-snooping.png)

</details>

#### הדגמה 5: שרת ה-RADIUS נפל (גיבוי של AAA)

1. `TLV-SRV` → Services → **AAA** → **Off**.
2. `TLV-PC1` → Command Prompt → `ssh -l netadmin 192.168.100.254` → סיסמה `spacexAAA1` → **נכשל** (`netadmin` קיים רק על השרת).
3. עכשיו `ssh -l admin 192.168.100.254` → סיסמה `spacexADM1` → **עובד**. צריך סבלנות: זה לוקח 15–30 שניות, כי הנתב קודם מחכה שהשרת RADIUS יענה, ורק אז מנסה את המשתמשים המקומיים שלו.
4. **למה:** `aaa authentication login default group radius local`: אם RADIUS לא עונה, הנתב משתמש במשתמש **המקומי** שלו. בגלל זה תמיד משאירים מנהל מקומי.
5. **מחזירים:** AAA → **On**.

<details><summary>📷 צילומי מסך של ההדגמה הזו, מהבנייה שנבדקה</summary>

**1. TLV-SRV → Services → AAA → Off**

![1. TLV-SRV → Services → AAA → Off](images/demos/d5-1-aaa-off.png)

**2. ssh -l netadmin → % Login invalid**

![2. ssh -l netadmin → % Login invalid](images/demos/d5-2-netadmin-fails.png)

**3. ssh -l admin → עובד (משתמש מקומי); show users**

![3. ssh -l admin → עובד (משתמש מקומי); show users](images/demos/d5-3-local-admin-works.png)

</details>

#### הדגמה 6: סניף מאבד את קו האינטרנט שלו (BGP)

1. על `TLV-R-EDGE`: `configure terminal` → `interface s0/1/0` → `shutdown`.
2. **מה רואים:** על `ISP` את ההודעה `%BGP-5-ADJCHANGE: neighbor 200.3.0.1 Down Interface flap` (יכול להיות ש-Packet Tracer עדיין יציג את השכן ב-`show ip bgp summary` לזמן מה: ההודעה היא ההוכחה). מ-TLV-PC1: `ping 192.168.160.1` **עובד** (בתוך הסניף), `ping 192.168.13.1` ו-`ping 8.8.8.8` **נכשלים**.
3. על TLV-R-MAIN `show ip route`: נתיבי ה-`O E2` לסניפים האחרים נעלמו.
4. **מחזירים:** `no shutdown`. ‏BGP צריך עד דקה כדי לחזור; בודקים עם `show ip bgp summary`.
5. **אם האינטרנט לא חוזר:** אחרי הנפילה Packet Tracer לפעמים שוכח את ה-default route על `TLV-R-MAIN` (`show ip route | include 0.0.0.0` לא מראה כלום, ו-`ping 8.8.8.8` נותן `Destination host unreachable`). תיקון: על `TLV-R-MAIN` (וגם על `TLV-R-BKP` אם יש לו אותה בעיה) מקלידים `clear ip ospf process` → `yes`, מחכים 30 שניות, ו-`O*E2 0.0.0.0/0` חוזר.

<details><summary>📷 צילומי מסך של ההדגמה הזו, מהבנייה שנבדקה</summary>

**1. TLV-R-EDGE: interface s0/1/0 shutdown**

![1. TLV-R-EDGE: interface s0/1/0 shutdown](images/demos/d6-1-edge-shutdown.png)

**2. ISP: %BGP-5-ADJCHANGE neighbor 200.3.0.1 Down**

![2. ISP: %BGP-5-ADJCHANGE neighbor 200.3.0.1 Down](images/demos/d6-2-isp-bgp-down.png)

**3. TLV-PC1: הסניף שלו עובד, הסניפים האחרים והאינטרנט נכשלים**

![3. TLV-PC1: הסניף שלו עובד, הסניפים האחרים והאינטרנט נכשלים](images/demos/d6-3-pc1-pings.png)

**4. TLV-R-MAIN: נתיבי ה-O E2 נעלמו**

![4. TLV-R-MAIN: נתיבי ה-O E2 נעלמו](images/demos/d6-4-main-routes-gone.png)

**5. no shutdown → שכן ה-BGP שוב Up**

![5. no shutdown → שכן ה-BGP שוב Up](images/demos/d6-5-isp-bgp-back.png)

**6. אם ה-default route חסר: clear ip ospf process על TLV-R-MAIN → O*E2 0.0.0.0/0 חוזר**

![6. אם ה-default route חסר: clear ip ospf process על TLV-R-MAIN → O*E2 0.0.0.0/0 חוזר](images/demos/d6-6-main-clear-ospf.png)

</details>

#### הדגמה 7: מוכיחים שה-ACL עובד

1. על `TLV-R-MAIN`: `show access-lists` → רושמים את מספר ה-matches בשורת ה-`deny`.
2. מ-`TLV-PC7` (שירות לקוחות): `ping 192.168.100.11` → `Destination host unreachable`.
3. שוב `show access-lists` → מספר ה-**matches גדל**. זו ההוכחה שה-ACL זרק את החבילות.

<details><summary>📷 צילומי מסך של ההדגמה הזו, מהבנייה שנבדקה</summary>

**1. TLV-R-MAIN: show access-lists (לפני)**

![1. TLV-R-MAIN: show access-lists (לפני)](images/demos/d7-1-acl-before.png)

**2. TLV-PC7 → 192.168.100.11: חסום**

![2. TLV-PC7 → 192.168.100.11: חסום](images/demos/d7-2-pc7-blocked.png)

**3. שוב show access-lists: ה-matches של שורת ה-deny גדלו**

![3. שוב show access-lists: ה-matches של שורת ה-deny גדלו](images/demos/d7-3-acl-after.png)

</details>

#### הדגמה 8: האינטרנט מבקר בשרת האתר של יקנעם (static NAT)

1. `INTERNET-SRV` → Desktop → **Web Browser** → `http://200.0.0.10` → **Go** → דף האתר של YOK-SRV. (אם כתוב `Request Timeout`, לוחצים **Go** פעם שנייה: בפעם הראשונה המכשירים עדיין לומדים את כתובות ה-MAC אחד של השני. ראו שלב G בדיקה 12.)
2. על `YOK-ASA`: `show xlate` → `192.168.13.1` ↔ `200.0.0.10`. `show access-list` → בשורת ה-`eq www` יש hits.

<details><summary>📷 צילומי מסך של ההדגמה הזו, מהבנייה שנבדקה</summary>

**YOK-ASA: show xlate (192.168.13.1 ↔ 200.0.0.10) ו-show access-list**

![YOK-ASA: show xlate (192.168.13.1 ↔ 200.0.0.10) ו-show access-list](images/demos/d8-2-asa-xlate-acl.png)

**INTERNET-SRV → http://200.0.0.10 → הדף של YOK-SRV (לחיצה שנייה על Go)**

![INTERNET-SRV → http://200.0.0.10 → הדף של YOK-SRV (לחיצה שנייה על Go)](images/tests/t12-INTERNET-SRV.png)

</details>

### 10.3 משימות בנייה (הבוחן מבקש להוסיף משהו)

קודם עושים לבד, **ורק אז** בודקים את הפתרון.

#### משימה 1: מוסיפים מחשב חדש ל-STARLINK-SALES

*המשימה:* להוסיף את `TLV-PC10` למחלקת המכירות, על TLV-SW-SALES בפורט Fa0/4. הוא חייב לקבל כתובת מ-DHCP ואותה אבטחה כמו שאר המחשבים.

<details><summary>פתרון</summary>

1. מציבים מחשב, ונותנים לו את השם `TLV-PC10`. כבל **Copper Straight-Through**: `TLV-PC10 FastEthernet0` → `TLV-SW-SALES FastEthernet0/4`.
2. על `TLV-SW-SALES` (הפורט סגור כי לא היה בשימוש, אז מגדירים אותו כמו שאר פורטי המחשבים ופותחים אותו):
   ```
   configure terminal
   interface fa0/4
    switchport mode access
    switchport access vlan 120
    switchport port-security
    switchport port-security maximum 2
    switchport port-security mac-address sticky
    switchport port-security violation shutdown
    spanning-tree portfast
    spanning-tree bpduguard enable
    no shutdown
   end
   write memory
   ```
3. TLV-PC10 → Desktop → IP Configuration → **DHCP** → `192.168.120.x`, gateway `192.168.120.254`.
4. בדיקה: `ping 192.168.160.1` ✔, `ping 8.8.8.8` ✔.
</details>

<details><summary>📷 צילומי מסך של המשימה הזו, מהבנייה שנבדקה</summary>

**1. End Devices → גוררים PC לאזור העבודה**

![1. End Devices → גוררים PC לאזור העבודה](images/demos/m1-1-pc10-placed.png)

**2. הלשונית Config → Display Name TLV-PC10**

![2. הלשונית Config → Display Name TLV-PC10](images/demos/m1-2-rename.png)

**3. Copper Straight-Through → לוחצים על TLV-PC10 → FastEthernet0**

![3. Copper Straight-Through → לוחצים על TLV-PC10 → FastEthernet0](images/demos/m1-3-cable-pc-port.png)

**4. לוחצים על TLV-SW-SALES → FastEthernet0/4**

![4. לוחצים על TLV-SW-SALES → FastEthernet0/4](images/demos/m1-4-cable-switch-port.png)

**5. הקישור אדום: הפורט עדיין סגור**

![5. הקישור אדום: הפורט עדיין סגור](images/demos/m1-5-cabled-red.png)

**6. TLV-SW-SALES: הגדרות הפורט → line protocol up**

![6. TLV-SW-SALES: הגדרות הפורט → line protocol up](images/demos/m1-6-sales-fa04-config.png)

**7. TLV-PC10: DHCP request successful, 192.168.120.x**

![7. TLV-PC10: DHCP request successful, 192.168.120.x](images/demos/m1-7-pc10-dhcp.png)

**8. TLV-PC10: ping 8.8.8.8 עונה**

![8. TLV-PC10: ping 8.8.8.8 עונה](images/demos/m1-9-pc10-internet.png)

</details>

#### משימה 2: מוסיפים מחלקה חדשה (VLAN 150 STARSHIP-RND) בתל אביב

*המשימה:* ליצור מחלקה חדשה "Starship R&D", ‏VLAN 150, רשת `192.168.150.0/24`, עם DHCP, ‏HSRP, ניתוב לסניפים האחרים, ומחשב אחד (`TLV-PC11` על TLV-SW-SALES בפורט Fa0/5).

<details><summary>פתרון</summary>

1. **VLAN** (פעם אחת, על שרת ה-VTP) `TLV-SW-DIST1`:
   ```
   configure terminal
   vlan 150
    name STARSHIP-RND
    exit
   ip dhcp snooping vlan 100,120,140,150
   end
   write memory
   ```
   בודקים על כל לקוח: `show vlan brief` → VLAN 150 נמצא שם (VTP הביא אותו).
2. **פורט access** על `TLV-SW-SALES`: כמו במשימה 1 אבל `interface fa0/5` ו-`switchport access vlan 150`; וגם `ip dhcp snooping vlan 100,120,140,150` ב-global config.
3. **Gateway**, `TLV-R-MAIN`:
   ```
   configure terminal
   interface gi0/0.150
    description STARSHIP-RND
    encapsulation dot1Q 150
    ip address 192.168.150.252 255.255.255.0
    standby 150 ip 192.168.150.254
    standby 150 priority 110
    standby 150 preempt
    ip helper-address 192.168.160.1
    exit
   router ospf 1
    network 192.168.150.0 0.0.0.255 area 0
   end
   write memory
   ```
   `TLV-R-BKP`: אותו דבר עם `ip address 192.168.150.253 255.255.255.0`, `standby 150 ip 192.168.150.254`, **בלי** `priority 110` (ל-BKP נשאר ה-priority של ברירת המחדל 100, כך ש-MAIN נשאר Active). אפשר גם להוסיף `standby 150 preempt` כמו בשאר הקבוצות של BKP; זה לא משנה כלום כל עוד ל-MAIN יש priority גבוה יותר.
4. **לסניפים האחרים**, `TLV-R-EDGE`:
   ```
   configure terminal
   router bgp 100
    network 192.168.150.0 mask 255.255.255.0
   end
   write memory
   ```
5. **DHCP pool** על TLV-SRV → Services → DHCP: Pool Name `STARSHIP-RND`, Gateway `192.168.150.254`, DNS `192.168.160.1`, Start `192.168.150.11`, Mask `255.255.255.0`, Max users `100` → **Add**.
6. **מחשב** `TLV-PC11` על Fa0/5 → DHCP → `192.168.150.x`.
7. **בדיקה:** `ping 192.168.13.1` (יקנעם) ✔, `ping 8.8.8.8` ✔. על `ISP`: `show ip bgp` → `192.168.150.0` נמצא שם. על `TLV-R-MAIN`: `show standby brief` → קבוצה 150 היא **Active**.

*טיפ:* ה-console של TLV-R-MAIN / TLV-R-BKP שואל `Username:` → `admin`, `Password:` → `spacexADM1`, ואז **מחכים בערך 20 שניות** לפני שמקלידים משהו (הנתב קודם שואל את שרת ה-RADIUS). כל מה שמקלידים בזמן ההמתנה נחשב כשם משתמש חדש.
</details>

<details><summary>📷 צילומי מסך של המשימה הזו, מהבנייה שנבדקה</summary>

**1. TLV-SW-DIST1 (שרת VTP): VLAN 150 נוצר, רשימת ה-DHCP snooping הורחבה**

![1. TLV-SW-DIST1 (שרת VTP): VLAN 150 נוצר, רשימת ה-DHCP snooping הורחבה](images/demos/m2-01-dist1-vlan150.png)

**2. TLV-SW-SALES: show vlan brief → VLAN 150 STARSHIP-RND הגיע דרך VTP**

![2. TLV-SW-SALES: show vlan brief → VLAN 150 STARSHIP-RND הגיע דרך VTP](images/demos/m2-02-sales-vlan-brief.png)

**3. TLV-SW-SALES: Fa0/5 ב-VLAN 150 עם אותה אבטחה כמו שאר פורטי המחשבים**

![3. TLV-SW-SALES: Fa0/5 ב-VLAN 150 עם אותה אבטחה כמו שאר פורטי המחשבים](images/demos/m2-03-sales-fa05.png)

**4. TLV-R-MAIN: תת-ממשק .150, HSRP 150 (priority 110, preempt), helper, OSPF → HSRP הופך ל-Active**

![4. TLV-R-MAIN: תת-ממשק .150, HSRP 150 (priority 110, preempt), helper, OSPF → HSRP הופך ל-Active](images/demos/m2-04-main-sub150.png)

**5. TLV-R-BKP: אותו דבר, .253, בלי priority 110**

![5. TLV-R-BKP: אותו דבר, .253, בלי priority 110](images/demos/m2-05-bkp-sub150.png)

**6. TLV-R-EDGE: network 192.168.150.0 ב-BGP**

![6. TLV-R-EDGE: network 192.168.150.0 ב-BGP](images/demos/m2-06-edge-bgp.png)

**7. TLV-SRV → DHCP: נוסף pool בשם STARSHIP-RND**

![7. TLV-SRV → DHCP: נוסף pool בשם STARSHIP-RND](images/demos/m2-07-tlv-srv-pool.png)

**8. TLV-PC11 הוצב, Copper Straight-Through אל TLV-SW-SALES FastEthernet0/5**

![8. TLV-PC11 הוצב, Copper Straight-Through אל TLV-SW-SALES FastEthernet0/5](images/demos/m2-08-cable-fa05.png)

**9. TLV-PC11 → DHCP: 192.168.150.x, gateway 192.168.150.254**

![9. TLV-PC11 → DHCP: 192.168.150.x, gateway 192.168.150.254](images/demos/m2-09-pc11-dhcp.png)

**10. TLV-PC11 מגיע ליקנעם (192.168.13.1) ולאינטרנט (8.8.8.8)**

![10. TLV-PC11 מגיע ליקנעם (192.168.13.1) ולאינטרנט (8.8.8.8)](images/demos/m2-10-pc11-pings.png)

**11. ISP: show ip bgp → 192.168.150.0/24 נלמד מתל אביב (path 100)**

![11. ISP: show ip bgp → 192.168.150.0/24 נלמד מתל אביב (path 100)](images/demos/m2-11-isp-bgp.png)

**12. TLV-R-MAIN: show standby brief → קבוצה 150 Active**

![12. TLV-R-MAIN: show standby brief → קבוצה 150 Active](images/demos/m2-12-main-standby.png)

</details>


#### משימה 3: חוק אבטחה חדש

*המשימה:* מכירות Starlink (VLAN 120) **לא** יכולות להגיע לשירות לקוחות (VLAN 140). כל השאר נשאר מותר.

<details><summary>פתרון</summary>

Extended ACL, **קרוב למקור** (in על תת-הממשק של המכירות), על **שניהם**, MAIN ו-BKP (אם MAIN נופל, BKP חייב לאכוף את זה גם):
```
configure terminal
ip access-list extended BLOCK-SALES-TO-CS
 deny ip 192.168.120.0 0.0.0.255 192.168.140.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.120
 ip access-group BLOCK-SALES-TO-CS in
end
write memory
```
בדיקה: על TLV-PC7 מקלידים `ipconfig` כדי לראות את הכתובת שלו (בבנייה שנבדקה `192.168.140.11`). TLV-PC4 → `ping 192.168.140.11` → **עובד לפני** ה-ACL ו-**unreachable אחריו**; `ping 192.168.160.1` → עדיין עובד. על TLV-R-MAIN `show access-lists BLOCK-SALES-TO-CS` → לשורת ה-deny יש matches.
</details>

<details><summary>📷 צילומי מסך של המשימה הזו, מהבנייה שנבדקה</summary>

**1. לפני: TLV-PC4 (מכירות) עושה ping ל-TLV-PC7 (שירות לקוחות)**

![1. לפני: TLV-PC4 (מכירות) עושה ping ל-TLV-PC7 (שירות לקוחות)](images/demos/m3-1-pc4-to-cs-before.png)

**2. TLV-R-MAIN: ה-ACL, מוחל in על gi0/0.120**

![2. TLV-R-MAIN: ה-ACL, מוחל in על gi0/0.120](images/demos/m3-2-main-acl.png)

**3. TLV-R-BKP: אותו ACL**

![3. TLV-R-BKP: אותו ACL](images/demos/m3-3-bkp-acl.png)

**4. אחרי: מכירות → שירות לקוחות לא מגיע (unreachable), מכירות → שרת עדיין עובד**

![4. אחרי: מכירות → שירות לקוחות לא מגיע (unreachable), מכירות → שרת עדיין עובד](images/demos/m3-4-pc4-after.png)

**5. show access-lists: שורת ה-deny ספרה את הפינגים שנחסמו**

![5. show access-lists: שורת ה-deny ספרה את הפינגים שנחסמו](images/demos/m3-5-main-acl-matches.png)

</details>


#### משימה 4: שם אתר חדש

*המשימה:* `starbase.spacex.com` חייב לפתוח את האתר של תל אביב.

<details><summary>פתרון</summary>

1. TLV-SRV → **Services** → **DNS** → Name `starbase.spacex.com`, Type `A Record`, Address `192.168.160.1` → **Add**.
2. (לא חובה, כדי שהבוחן יראה דף משלך) **HTTP** → ב-File Manager לוחצים **(edit)** ליד `index.html` → מחליפים את הטקסט, למשל:
   ```
   <html><center><font size='+2' color='blue'>SpaceX Starbase</font></center><hr>Welcome to Starbase: the SpaceX Tel Aviv web site.</html>
   ```
   → **Save** → "There is already a file with the same name, overwrite?" → **Yes**.
3. בדיקה: TLV-PC1 → Command Prompt → `nslookup starbase.spacex.com` → `192.168.160.1`. אחר כך Web Browser → מקלידים `http://starbase.spacex.com` → לוחצים **Go** (לחיצה על Enter לא מספיקה). אם הדף נשאר לבן, לוחצים **Go** עוד פעם.
</details>

<details><summary>📷 צילומי מסך של המשימה הזו, מהבנייה שנבדקה</summary>

**1. TLV-SRV → DNS: starbase.spacex.com → 192.168.160.1**

![1. TLV-SRV → DNS: starbase.spacex.com → 192.168.160.1](images/demos/m4-1-dns-record.png)

**2. HTTP → index.html נערך**

![2. HTTP → index.html נערך](images/demos/m4-2-index-html.png)

**3. Save → overwrite → Yes**

![3. Save → overwrite → Yes](images/demos/m4-3-overwrite-yes.png)

**4. TLV-PC1: nslookup starbase.spacex.com**

![4. TLV-PC1: nslookup starbase.spacex.com](images/demos/m4-4-nslookup.png)

**5. TLV-PC1 Web Browser: http://starbase.spacex.com מציג את הדף החדש**

![5. TLV-PC1 Web Browser: http://starbase.spacex.com מציג את הדף החדש](images/demos/m4-5-browser.png)

</details>


#### משימה 5: מנהל רשת חדש

*המשימה:* לתת למנהל החדש `amir` (סיסמה `spacexAMIR1`) גישת SSH לנתבים של תל אביב, **בלי לגעת בנתבים**.

<details><summary>פתרון</summary>

TLV-SRV → Services → AAA → User Setup → Username `amir`, Password `spacexAMIR1` → **Add**. בדיקה מ-TLV-PC1: `ssh -l amir 192.168.100.254`. *בדיוק בגלל זה משתמשים ב-AAA:* שינוי אחד בשרת, וכל הנתבים מכירים את המשתמש.
</details>

<details><summary>📷 צילומי מסך של המשימה הזו, מהבנייה שנבדקה</summary>

**1. TLV-SRV → AAA → נוסף המשתמש amir**

![1. TLV-SRV → AAA → נוסף המשתמש amir](images/demos/m5-1-aaa-user-amir.png)

**2. TLV-PC1: ssh -l amir → עובד (show users)**

![2. TLV-PC1: ssh -l amir → עובד (show users)](images/demos/m5-2-ssh-amir.png)

</details>

#### משימה 6: משנים את סיסמת ה-enable של כל מתג בתל אביב

*המשימה:* סיסמת ה-enable של 6 המתגים של תל אביב (`TLV-SW-DIST1`, `TLV-SW-DIST2`, `TLV-SW-MGMT`, `TLV-SW-SALES`, `TLV-SW-CS`, `TLV-SW-SRV`) חייבת להפוך ל-`spacexEN2`.

<details><summary>פתרון</summary>

על **כל אחד** מ-6 המתגים (VTP לא מעתיק סיסמאות, אז אחד אחד):
```
configure terminal
enable secret spacexEN2
end
write memory
```
מראים שהיא מוצפנת: `show running-config | include enable secret` → `enable secret 5 $1$…` (ה-`5` אומר hash של MD5: אף אחד לא יכול לקרוא אותה).
מוכיחים שזה עובד: `disable` → `enable` → הסיסמה הישנה `spacexEN1` נדחית (הוא שואל שוב `Password:`) → `spacexEN2` → `#`.
</details>

<details><summary>📷 צילומי מסך של המשימה הזו, מהבנייה שנבדקה</summary>

**1. TLV-SW-DIST1: enable secret חדש, נשמר, מוצג מוצפן**

![1. TLV-SW-DIST1: enable secret חדש, נשמר, מוצג מוצפן](images/demos/m6-1-tlv-sw-dist1.png)

**2. TLV-SW-DIST2: enable secret חדש, נשמר, מוצג מוצפן**

![2. TLV-SW-DIST2: enable secret חדש, נשמר, מוצג מוצפן](images/demos/m6-2-tlv-sw-dist2.png)

**3. TLV-SW-MGMT: enable secret חדש, נשמר, מוצג מוצפן**

![3. TLV-SW-MGMT: enable secret חדש, נשמר, מוצג מוצפן](images/demos/m6-3-tlv-sw-mgmt.png)

**4. TLV-SW-SALES: enable secret חדש, נשמר, מוצג מוצפן**

![4. TLV-SW-SALES: enable secret חדש, נשמר, מוצג מוצפן](images/demos/m6-4-tlv-sw-sales.png)

**5. TLV-SW-CS: enable secret חדש, נשמר, מוצג מוצפן**

![5. TLV-SW-CS: enable secret חדש, נשמר, מוצג מוצפן](images/demos/m6-5-tlv-sw-cs.png)

**6. TLV-SW-SRV: enable secret חדש, נשמר, מוצג מוצפן**

![6. TLV-SW-SRV: enable secret חדש, נשמר, מוצג מוצפן](images/demos/m6-6-tlv-sw-srv.png)

**7. disable → enable: ‏spacexEN1 נדחה, spacexEN2 עובד (privilege level 15)**

![7. disable → enable: ‏spacexEN1 נדחה, spacexEN2 עובד (privilege level 15)](images/demos/m6-7-new-password-test.png)

</details>


### 10.4 מוצאים את התקלה (הבוחן שובר משהו)

מבקשים מחבר לעשות **אחת** מאלה על קובץ התרגול בלי לגלות איזו. אחר כך מוצאים אותה רק בעזרת הסימפטום ופקודות `show`. תמיד עובדים מהמחשב לכיוון האינטרנט: **מחשב → מתג → נתב → EDGE → ISP**.

<details><summary><b>תקלה 1.</b> סימפטום: TLV-PC4 מקבל כתובת <code>192.168.140.x</code> במקום <code>192.168.120.x</code>.</summary>

*מה נשבר:* `interface fa0/1` → `switchport access vlan 140` על TLV-SW-SALES.
*איך מוצאים:* `show vlan brief` על TLV-SW-SALES → Fa0/1 נמצא ב-VLAN 140.
*תיקון:* `interface fa0/1` → `switchport access vlan 120`; במחשב לוחצים Static → ושוב DHCP.
</details>

<details><summary><b>תקלה 2.</b> סימפטום: המחשבים של יקנעם לא מגיעים ל-VLAN של שירות הלקוחות בתל אביב, אבל מגיעים לכל שאר ה-VLANs של תל אביב.</summary>

*מה נשבר:* על TLV-R-EDGE `router bgp 100` → `no network 192.168.140.0 mask 255.255.255.0`.
*איך מוצאים:* על `ISP`: `show ip bgp` → `192.168.140.0` חסר. על TLV-R-EDGE `show running-config | section bgp`.
*תיקון:* מחזירים את שורת ה-`network`.
</details>

<details><summary><b>תקלה 3.</b> סימפטום: יקנעם לא מצליחה לעשות ping ל-8.8.8.8, אבל תל אביב כן.</summary>

*מה נשבר:* על YOK-ASA `no access-list OUTSIDE-IN extended permit icmp any any echo-reply`.
*איך מוצאים:* ה-ASA מראה תרגומים (`show xlate`), כלומר הפינגים יוצאים; התשובות נחסמות: `show access-list` → שורת ה-echo-reply נעלמה.
*תיקון:* `access-list OUTSIDE-IN extended permit icmp any any echo-reply`.
</details>

<details><summary><b>תקלה 4.</b> סימפטום: תל אביב לא מגיעה לאף סניף אחר ולא לאינטרנט. בתוך הסניף הכול עובד.</summary>

*מה נשבר:* על TLV-R-EDGE `interface s0/1/0` → `shutdown`.
*איך מוצאים:* `show ip interface brief` על TLV-R-EDGE → `Serial0/1/0 administratively down`. על TLV-R-MAIN: אין נתיבי `O E2` ואין gateway of last resort.
*תיקון:* `no shutdown`.
</details>

<details><summary><b>תקלה 5.</b> סימפטום: כל המחשבים החדשים בתל אביב מקבלים <code>169.254.x.x</code>.</summary>

*מה נשבר:* TLV-SRV → Desktop → IP Configuration → ה-Default Gateway נמחק.
*איך מוצאים:* בקשות ה-DHCP מגיעות לשרת דרך הנתבים (מ-`.252`/`.253`, רשת אחרת), ולכן השרת חייב **לענות דרך ה-gateway שלו**. בודקים את ה-IP Configuration של השרת.
*תיקון:* Default Gateway `192.168.160.254`.
</details>

<details><summary><b>תקלה 6.</b> סימפטום: נקודת הקישור של TLV-PC1 אדומה, והמחשב לא מצליח לעשות ping לשום דבר.</summary>

*מה נשבר:* הפרה של port-security או BPDU guard (הדגמה 3).
*איך מוצאים:* TLV-SW-MGMT: `show interfaces status` → `err-disabled` על Fa0/1; `show port-security interface fa0/1`.
*תיקון:* מסירים את הגורם, ואז `interface fa0/1` → `shutdown` → `no shutdown`.
</details>

<details><summary><b>תקלה 7.</b> סימפטום: SSH עם <code>netadmin</code> נכשל, אבל <code>admin</code> עובד.</summary>

*מה נשבר:* ב-TLV-SRV → AAA, ללקוח `TLV-R-MAIN` ניתן Secret שגוי (או IP שגוי).
*איך מוצאים:* הנתב חוזר למשתמש המקומי כי RADIUS לא מקבל אותו. משווים את רשימת הלקוחות בשרת ל-`show running-config | include radius` בנתב.
*תיקון:* Secret `spacexRAD`, Client IP `192.168.160.252`.
</details>

<details><summary><b>תקלה 8.</b> סימפטום: <code>show standby brief</code> מראה ש-MAIN <b>וגם</b> BKP הם Active ב-VLAN 120.</summary>

*מה נשבר:* על TLV-SW-DIST2 `interface gi0/1` → `switchport mode access` (הקישור ל-BKP כבר לא trunk).
*איך מוצאים:* `show interfaces trunk` על DIST2 → Gig0/1 חסר. שני הנתבים לא שומעים את ה-hellos אחד של השני, ולכן שניהם חושבים שהם לבד.
*תיקון:* `interface gi0/1` → `switchport mode trunk`.
</details>

### 10.5 פתיחה של 3 דקות (אומרים את זה בתחילת המבחן)

> "זו הרשת של SpaceX Israel: מטה ב**תל אביב** וסניפים ב**יקנעם** וב**מצפה רמון**, מחוברים דרך **ISP** עם **BGP**; כל סניף הוא autonomous system משלו.
> בכל סניף יש ארבע מחלקות ב-**VLANs**, שמשותפים עם **VTP** ועוברים על **802.1Q trunks**. לולאות נמנעות עם **Rapid PVST+** עם root שבחרתי. פורטי הגישה מוגנים עם **port security**, ‏**PortFast + BPDU Guard** ו-**DHCP snooping**.
> בכל סניף יש שני נתבים עם **HSRP**, כך שה-gateway אף פעם לא נופל, והם עושים **router-on-a-stick**. תל אביב ומצפה רמון מנתבות עם **OSPF** (areas 0 ו-1), יקנעם עם **EIGRP**; נתבי ה-EDGE עושים redistribution ל-BGP.
> שרת הסניף נותן **DHCP, DNS, Web, Mail, NTP, Syslog** ו-**RADIUS** בשביל **AAA**. הניהול הוא **רק ב-SSH**, ורק מה-VLAN של הניהול.
> האינטרנט של יקנעם עובר דרך **חומת אש ASA** עם **PAT**, ושרת האתר שלה מתפרסם עם **static NAT**. מצפה רמון משתמשת ב-**PAT** על הנתבים שלה.
> עכשיו אראה לכם…" → ואז עושים את טבלת הפינגים של שלב G.

---

## 11. פתרון תקלות

| בעיה | הסיבה הסבירה ביותר | תיקון |
|---|---|---|
| כבל טורי נשאר אדום | אין `no shutdown`, או `clock rate` בצד הלא נכון, או שהכבל מחובר לפורטים הלא נכונים | `show ip interface brief`; `show controllers s0/0/0` מראה DCE/DTE; שמים `clock rate 2000000` בצד ה-DCE |
| `Serial0/0/0` לא קיים | HWIC-2T בחריץ הלא נכון | מכבים, מעבירים את הכרטיס לחריץ **הימני** (slot 0) |
| המחשב מקבל 169.254.x.x | DHCP לא מגיע לשרת | בודקים: ה-VLAN של פורט המחשב (`show vlan brief`), trunks, `ip helper-address`, ה-gateway של ה-pool = `.254`, `ip dhcp snooping trust` על פורט השרת + ה-uplinks, `no ip dhcp snooping information option` |
| במתג הגישה אין VLANs | שגיאת הקלדה ב-VTP domain/סיסמה, או שאין trunk | `show vtp status` חייב להראות את אותו domain כמו ב-DIST1 |
| ב-HSRP שניהם "Active" | ה-trunk בין הנתב למתגים שבור | `show interfaces trunk` על DIST1/DIST2 |
| הפורט ב-`err-disabled` | port-security או BPDU guard הופעלו | `interface fa0/x` → `shutdown` → `no shutdown` |
| יש ping בתוך הסניף אבל לא לסניפים אחרים | BGP לא עלה או שאין redistribution | `show ip bgp summary` על ה-EDGE; `show ip route` על MAIN חייב להראות נתיבי O E2 / D EX |
| יקנעם לא מצליחה לעשות ping ל-8.8.8.8 | ב-ASA חסר route/NAT/echo-reply | `show route`, `show nat`, `show access-list` על ה-ASA; ל-YOK-R-MAIN חייב להיות `ip route 0.0.0.0 0.0.0.0 10.10.10.1` |
| התחברות SSH נכשלת עם netadmin | IP/מפתח של לקוח ה-AAA שגוי בשרת | כתובות הלקוחות חייבות להיות `.252` ו-`.253` **ב-VLAN של SERVERS**, מפתח `spacexRAD` |
| `% Invalid input` על ה-ASA | הקלדתם `exit` אחרי `object network` | מקלידים `configure terminal` וממשיכים |
| הכול נעלם אחרי שפותחים שוב את הקובץ | לא עשיתם `write memory` | תמיד `end` + `write memory` |
| הנתב "עדיין עולה" | הרגע הדלקתם אותו | מחכים כ-30 שניות |
| בתוך הסניף עובד, אבל `ping 8.8.8.8` נותן `Destination host unreachable` אחרי שקו אינטרנט נפל וחזר | Packet Tracer לפעמים שוכח את ה-default route של OSPF על MAIN/BKP אחרי נפילה | על TLV-R-MAIN `show ip route \| include 0.0.0.0`; אם זה ריק: `clear ip ospf process` → `yes`, מחכים 30 שניות (ראו הדגמה 6) |
| ה-Web Browser אומר `Request Timeout` בפעם הראשונה | המכשירים בדרך עדיין לומדים כתובות MAC (ARP) | לוחצים **Go** פעם שנייה (ראו שלב G בדיקה 12) |

**אחרי הרבה שינויים או טעינות מחדש, פינגים נכשלים או שכני ניתוב עולים ויורדים?** שומרים (`Ctrl + S`), סוגרים את Packet Tracer ופותחים שוב את הקובץ. כל המכשירים מתחילים מחדש מהתצורה השמורה שלהם (בגלל זה `write memory` כל כך חשוב). אחר כך לוחצים על הכפתור ⏩ **Fast Forward Time** (למטה משמאל) 5–6 פעמים ובודקים שוב. ראינו בדיוק את זה בזמן הבדיקות: אחרי איפוס של 29 מכשירים אחד אחד, הפינגים של יקנעם נכשלו. אחרי פתיחה מחדש של הקובץ, הכול עבד.

---

## 12. מה מכוסה מתוך ההצעה שלך

| מה ההצעה שלך אומרת | בבנייה הזו |
|---|---|
| 3 סניפים + מטה (תל אביב, יקנעם, מצפה רמון) | ✔ |
| VLANs, VTP, 802.1Q trunks | ✔ בכל הסניפים |
| STP (Rapid PVST+), root שנבחר ידנית, PortFast, BPDU Guard | ✔ |
| DHCP Snooping, Port Security | ✔ |
| OSPF (תל אביב) | ✔ area 0 (ו-area 1 במצפה רמון) |
| EIGRP (יקנעם) | ✔ EIGRP 20 |
| יתירות HSRP | ✔ MAIN/BKP בכל סניף |
| eBGP מכל סניף ל-ISP, רק הרשתות של הסניפים מתפרסמות | ✔ AS 100/200/300 ↔ ISP AS 400 |
| NAT: static / dynamic / overload | ✔ static NAT + PAT (overload) ב-ASA, ‏PAT בנתבי MR. ✘ dynamic NAT עם pool של כתובות ציבוריות לא נבנה (Q23 מסביר אותו; אפשר להוסיף אותו כתוספת) |
| ASA עם אזורים | ✔ inside/outside ביקנעם |
| שרתים: DHCP, DNS, Mail, Web, NTP, Syslog, AAA | ✔ בכל סניף |
| SSH + AAA, ניהול רק מה-VLAN של הניהול | ✔ RADIUS + `access-class` |
| ISP עם DNS + שרת אתר | ✔ INTERNET-SRV |
| IPv6 / OSPFv3 במצפה רמון, Wi-Fi, EtherChannel, VPN, DMZ, Dynamic ARP Inspection | ✘ לא בבנייה הבסיסית הזו. אלה **נקודות בונוס** שאפשר להוסיף אחרי שכל מה שלמעלה עובד (כדאי לשאול את המורה אילו) |

**רעיונות נוספים (רק אחרי שהבסיס עובד ושמור!):**
* **EtherChannel** בין TLV-SW-DIST1 ל-TLV-SW-DIST2: מוסיפים כבל **Copper Cross-Over** שני `Fa0/23` ↔ `Fa0/23`, ואז על **שני** המתגים: `interface range fa0/23 - 24` → `switchport mode trunk` → `channel-group 1 mode active` → `no shutdown` (Fa0/23 נסגר כי לא היה בשימוש). בדיקה: `show etherchannel summary` → `Po1(SU)`.
* **Site-to-site IPsec VPN** בין TLV-R-EDGE ל-MR-R-EDGE (צריך `license boot module c1900 technology-package securityk9`, ‏reload, ואז crypto map).
* **IPv6 dual stack** במצפה רמון (`ipv6 unicast-routing`, `ipv6 address …` על תתי-הממשקים, `ipv6 ospf 1 area 0`).
* **רשת אלחוטית** לאורחים בתל אביב (Access Point ב-VLAN חדש בשם GUEST).

---

## 13. נספח: קובצי תצורה

התצורה המלאה של כל מכשיר נמצאת גם ב-[`configs/`](configs/), קובץ אחד לכל מכשיר, מוכן להדבקה:

* [`configs/TLV-SW-DIST1.txt`](configs/TLV-SW-DIST1.txt)
* [`configs/TLV-SW-DIST2.txt`](configs/TLV-SW-DIST2.txt)
* [`configs/TLV-SW-MGMT.txt`](configs/TLV-SW-MGMT.txt)
* [`configs/TLV-SW-SALES.txt`](configs/TLV-SW-SALES.txt)
* [`configs/TLV-SW-CS.txt`](configs/TLV-SW-CS.txt)
* [`configs/TLV-SW-SRV.txt`](configs/TLV-SW-SRV.txt)
* [`configs/YOK-SW-DIST1.txt`](configs/YOK-SW-DIST1.txt)
* [`configs/YOK-MLS-CORE.txt`](configs/YOK-MLS-CORE.txt)
* [`configs/YOK-SW-MGMT.txt`](configs/YOK-SW-MGMT.txt)
* [`configs/YOK-SW-SOFT.txt`](configs/YOK-SW-SOFT.txt)
* [`configs/YOK-SW-AVIO.txt`](configs/YOK-SW-AVIO.txt)
* [`configs/YOK-SW-SRV.txt`](configs/YOK-SW-SRV.txt)
* [`configs/MR-SW-DIST1.txt`](configs/MR-SW-DIST1.txt)
* [`configs/MR-SW-DIST2.txt`](configs/MR-SW-DIST2.txt)
* [`configs/MR-SW-MGMT.txt`](configs/MR-SW-MGMT.txt)
* [`configs/MR-SW-GROUND.txt`](configs/MR-SW-GROUND.txt)
* [`configs/MR-SW-SAT.txt`](configs/MR-SW-SAT.txt)
* [`configs/MR-SW-SRV.txt`](configs/MR-SW-SRV.txt)
* [`configs/TLV-R-MAIN.txt`](configs/TLV-R-MAIN.txt)
* [`configs/TLV-R-BKP.txt`](configs/TLV-R-BKP.txt)
* [`configs/YOK-R-MAIN.txt`](configs/YOK-R-MAIN.txt)
* [`configs/YOK-R-BKP.txt`](configs/YOK-R-BKP.txt)
* [`configs/MR-R-MAIN.txt`](configs/MR-R-MAIN.txt)
* [`configs/MR-R-BKP.txt`](configs/MR-R-BKP.txt)
* [`configs/TLV-R-EDGE.txt`](configs/TLV-R-EDGE.txt)
* [`configs/YOK-R-EDGE.txt`](configs/YOK-R-EDGE.txt)
* [`configs/MR-R-EDGE.txt`](configs/MR-R-EDGE.txt)
* [`configs/ISP.txt`](configs/ISP.txt)
* [`configs/YOK-ASA.txt`](configs/YOK-ASA.txt)

---

*הוכן עבור אמיר שאהין. המבנה: הפרויקט הטוב ביותר של השנה שעברה; השמות והדרישות: הצעת ה-SpaceX של אמיר. נבנה ונבדק ב-Cisco Packet Tracer 9.0.*
