# תשובות שיעור 2

1. `docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter`

2. `docker run -d -p 9000:8000 --name greeter greeter:v1`

3. מוסיפים משתנה סביבה: `-e GREETING=Shalom`
   הפקודה המלאה: `docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1`

4. `{"message": "Shalom, Rivka!"}`

5. השלבים FROM, WORKDIR, COPY requirements.txt ו-RUN pip install יסומנו CACHED, כי לא השתנה בהם כלום.
   השלב COPY app.py וכל מה שאחריו ירוצו מחדש, כי הקובץ השתנה. ברגע ששלב משתנה, כל השלבים שאחריו נבנים מחדש.
