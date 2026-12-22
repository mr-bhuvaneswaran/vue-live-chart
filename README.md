# Live line chart

![Vue 2](https://img.shields.io/badge/Vue_2-4FC08D?logo=vuedotjs&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)

A line chart that starts with 5,000 points and gains 20 more every five seconds, to see how far Chart.js can go before it feels slow.

**[Open the live site](https://mr-bhuvaneswaran.github.io/vue-live-chart/)**

- `src/App.vue` makes the points and adds the new ones.
- `src/components/LineChart.js` wraps Chart.js and updates the chart instead of drawing it again from nothing.
- You can zoom along the time axis.

The numbers are random.

## Run it

Built in 2020 with Vue 2. Chart.js comes from a CDN, so you need to be online. If the build stops with an OpenSSL error, use Node.js 14 or 16.

```bash
npm install
npm run serve
```
