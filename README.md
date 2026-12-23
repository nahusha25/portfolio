# Nahusha R: portfolio

My portfolio site, live at **[nahushar.online](https://nahushar.online)**. I'm a full-stack and ERPNext developer in Bangalore.

[![The portfolio's opening screen, with a room-service order moving from a phone to the kitchen and the hotel bill](assets/preview.png)](https://nahushar.online)

## Try the demos

Each project has something you can play with in the browser. They are simplified, use sample data and follow the rules of the real apps.

| Demo | What to try |
|---|---|
| [Order to Room 101](https://nahushar.online/#demo) | Send an order, then send the delivery twice. The guest is charged once. |
| [Double-book a table](https://nahushar.online/#restrosphere) | Send 20 guests after the last table. Only one gets it. |
| [A field worker's day](https://nahushar.online/#workforce) | Check in on the map, pull cable, approve the work and bill it. |
| [Timetable without a clash](https://nahushar.online/#education) | Drag a class onto the week, or generate all of it. |
| [Correct an old price](https://nahushar.online/#fifo) | Move the price and see which stock costs change. |

## The projects

- [RestroSphere](https://github.com/nahusha25/RestroSphere): restaurant bookings, QR orders, kitchen display and stock
- [Izensphere Stay & Dine](https://github.com/nahusha25/RestroSphere/tree/hotel-version-16): room service that ends up on the hotel bill
- [Workforce Management](https://github.com/nahusha25/Workforce-Management): attendance, work logs, payroll and GST invoices for field teams
- [Education Portal](https://github.com/nahusha25/EduSphere): timetables, attendance, exams and fees
- [FIFO Repost Engine](https://github.com/nahusha25/fifo-repost-engine): corrects stock costs after an old price changes

## How it's built

One `index.html` with plain HTML, CSS and JavaScript. There is no framework and no build step. The demos can be used with a keyboard, and the animations are switched off for visitors who ask for reduced motion.

The typeface is Anek Latin, from Google Fonts. The site is hosted on GitHub Pages.

## Run it locally

Open `index.html` in a browser, or start the small server that comes with it:

```powershell
.\serve.ps1 -Port 8000
```

Then open `http://localhost:8000`.

## Contact

[nahusha07@gmail.com](mailto:nahusha07@gmail.com) | [LinkedIn](https://www.linkedin.com/in/nahushar) | [Resume](https://nahushar.online/assets/Nahusha_resume.pdf)
