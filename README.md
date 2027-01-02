# Nahusha R: portfolio

My portfolio site, live at **[nahushar.online](https://nahushar.online)**. I'm a full-stack and ERPNext developer in Bangalore.

[![A building cut open at night, where each room is a project. Clicking the restaurant walks into it, and Back walks out again](assets/walk-in.gif)](https://nahushar.online)

## Try the demos

Each project has something you can play with in the browser. They are simplified, use sample data and follow the rules of the real apps.

| Demo | What to try |
|---|---|
| [Order to Room 101](https://nahushar.online/#demo) | Send an order, then send the delivery twice. The guest is charged once. |
| [Double-book a table](https://nahushar.online/#restrosphere) | Send 20 guests after the last table. Only one gets it. |
| [A field worker's day](https://nahushar.online/#workforce) | Check in on the map, pull cable, approve the work and bill it. |
| [Timetable without a clash](https://nahushar.online/#education) | Drag a class onto the week, or generate all of it. |

## The projects

- [RestroSphere](https://github.com/nahusha25/RestroSphere): restaurant bookings, QR orders, kitchen display and stock
- [Stay & Dine](https://github.com/nahusha25/RestroSphere/tree/hotel-version-16): room service that ends up on the hotel bill
- [Workforce Management](https://github.com/nahusha25/Workforce-Management): attendance, work logs, payroll and GST invoices for field teams
- [Education Portal](https://github.com/nahusha25/EduSphere): timetables, attendance, exams and fees

## How it's built

One `index.html` with plain HTML, CSS and JavaScript. There is no framework and no build step. When you open a room, a script copies its drawing, grows it to fill the screen and lifts a curved sheet away to show the project. Back plays it in reverse.

The demos can be used with a keyboard, and the animations are switched off for visitors who ask for reduced motion.

The typeface is Anek Latin, from Google Fonts. The site is hosted on GitHub Pages.

## Run it locally

Open `index.html` in a browser, or start the small server that comes with it:

```powershell
.\serve.ps1 -Port 8000
```

Then open `http://localhost:8000`.

## Use the code

You're welcome to. The code has an [MIT licence](LICENSE). It doesn't cover my photos, screenshots, video, resume or writing, so please swap those for your own.

## Contact

[nahusha07@gmail.com](mailto:nahusha07@gmail.com) | [LinkedIn](https://www.linkedin.com/in/nahushar) | [Resume](https://nahushar.online/assets/Nahusha_resume.pdf)
