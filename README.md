# LogStream-50k
LogStream 50K – Real-Time Log Inspector

About

LogStream 50K is a browser-based log monitoring application that loads 50,000 initial log entries and displays new logs in real time.

Live Demo

https://madhu-web-1319hee.github.io/LogStream-50K/

GitHub Repository

https://github.com/Madhu-web-1319hee/LogStream-50K

Features

- Loads 50,000 initial log entries.
- Generates 25 new logs every second.
- Virtual scrolling to limit rendered DOM nodes to 60 or fewer.
- Pause and Resume live log streaming.
- Filter logs by INFO, WARN, ERROR and DEBUG levels.
- Search logs using keywords.
- Previous Match and Next Match navigation controls.

Technologies Used

- HTML5
- CSS3
- JavaScript
- DOM API
- requestAnimationFrame
- GitHub Pages

How to Use

1. Open the live demo.
2. Wait for the initial logs to load.
3. Use the level dropdown to filter logs.
4. Enter a keyword in the search box.
5. Use Pause and Resume to control streaming.
6. Use Jump to Latest to view the newest logs.

Performance

The application uses virtual scrolling to render only a limited number of log rows instead of creating DOM elements for all 50,000 entries.

Known Limitations

The Next Match and Previous Match controls currently update the match counter, but automatic scrolling to the selected matching log is not working reliably.

Developer

Madhu
