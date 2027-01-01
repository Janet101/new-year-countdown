# New Year Countdown

A New Year countdown with fireworks at midnight. It is one HTML file with no dependencies. This edition is for the US West Coast: 2026 to 2027 on Pacific Time, over the Golden Gate Bridge.

**[Open the live page](https://janet101.github.io/new-year-countdown/)** or [preview the fireworks](https://janet101.github.io/new-year-countdown/?test=10).

![Fireworks over the Golden Gate Bridge at midnight](screenshot.jpg)

## Run it

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 2027 --bind 127.0.0.1
```

Then go to http://localhost:2027.

## What it does

- Counts down to midnight on January 1, 2027, Pacific Time, whatever time zone your computer is in.
- Shows the last 10 seconds as large numbers, then starts the fireworks.
- Launches a firework wherever you click in the sky.
- Plays countdown beeps and firework sounds after you click **Sound on**.
- Previews the ending with **Preview the last 10 seconds**, or by adding `?test=10` to the address.

## Use it for another year

In `index.html`, change the date in `REAL`, then replace the `2026` and `2027` text on the page.

## 中文说明

美西时间 2026 到 2027 的跨年倒计时，零点在金门大桥上空放烟花。用浏览器打开 `index.html` 即可，不需要安装任何东西。

## License

[MIT](LICENSE)
