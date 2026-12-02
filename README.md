# Islamic Tools Hub

My first try at building with an API: a small site of Islamic tools in one place, with prayer times for any city, a tasbeeh counter, a random hadith and a quiz.

Not deployed; it runs locally.

![Islamic Tools Hub home page: hanging lanterns and a crescent moon behind the title "Islamic Tools Hub, all your Islamic tools in one place" and four buttons: Prayer Times, Tasbeeh Counter, Random Hadith and Islamic Quiz](docs/home.jpg)

## Built with

- **Frontend:** React (Create React App) and Tailwind CSS, in `frontend/`.
- **Backend:** Flask, in `flask-backend/`, with routes for prayer times, hadith and the quiz.
- **APIs:** prayer times from the [AlAdhan API](https://aladhan.com/prayer-times-api) by country and city; hadith from the [Sunnah.com API](https://sunnah.com/developers).

## Run it

```sh
# backend
cd flask-backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python prayer_times_app.py

# frontend, in a second terminal
cd frontend
npm install
npm start
```

## What I learnt

It was very low level and didn't look good at all, but it taught me the very basics: what an API key is, how it works and how to use one. It made me want to do more work like it.
