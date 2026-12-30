# Touch — HTB Machine

**OS:** Linux  
**Difficulty:** Medium  
**IP:** 10.10.11.51  

---

## פורטים פתוחים

```
22   SSH    OpenSSH
80   HTTP   Kiosk Web App
8080 HTTP   Internal API
```

---

## שלב 1 — Enumeration

```bash
nmap -sC -sV -Pn 10.10.11.51
```

גילוי אפליקציית Kiosk (ממשק מוגבל) על פורט 80.

---

## שלב 2 — Kiosk Escape

האפליקציה רצה במצב Kiosk — מסך מלא בלי גישה לשולחן העבודה.  
חיפשנו דרך לפתוח דיאלוג שמוביל ל-shell:

- **Print dialog** → File picker → Navigate to filesystem
- שימוש ב-URI handler כדי לפתוח terminal/browser מחוץ ל-kiosk

טכניקה: כל UI element שפותח dialog, browser או file picker מחוץ לאפליקציה = shell access.

---

## שלב 3 — User Flag

לאחר Kiosk escape קיבלנו גישה כ-user רגיל:

```bash
cat ~/user.txt
```

---

## שלב 4 — PrivEsc via ONNX Model

גילוי שרת ONNX Runtime רץ כ-root.  
ניצול CVE ב-ONNX Runtime לטעינת מודל זדוני שמריץ קוד כ-root.

```bash
# יצירת ONNX model זדוני עם embedded reverse shell
# העלאה לשרת ONNX
# קבלת reverse shell כ-root
cat /root/root.txt
```

---

## Flags

```
user.txt: [obtained]
root.txt: [obtained]
```

---

## מה למדנו

- **Kiosk Escape** — כל dialog/file picker שפותח ממשק חיצוני = breakout. נפוץ ב-HTB ובמבחני pentest אמיתיים
- **ONNX Runtime Exploitation** — שרתי ML שרצים כ-root פגיעים לטעינת מודלים זדוניים
- **Service Enumeration** — תמיד לסרוק פורטים פנימיים (8080) שלא נראים מבחוץ
