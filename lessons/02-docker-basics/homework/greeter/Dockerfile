# תמונת בסיס של פייתון בגרסה קבועה
FROM python:3.11-slim

# תיקיית העבודה בתוך הקונטיינר
WORKDIR /app

# מעתיקים קודם את רשימת הספריות, בשביל ה-cache
COPY requirements.txt .

# מתקינים את הספריות
RUN pip install --no-cache-dir -r requirements.txt

# מעתיקים את הקוד של השרת
COPY app.py .

# השרת מאזין בפורט 8000
EXPOSE 8000

# הפקודה שמריצה את השרת
CMD ["python", "app.py"]
