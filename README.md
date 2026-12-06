# ChartJS

Ett populärt JS-bibliotek som skapar responsiva grafiska visualiseringar av data.
ChartJS kräver... 

1. länk till ChartJS via t.ex. CDN
2. ett *canvas* element i HTML
3. ett javascript Chart-objekt som refererar till *canvas*-elementet + dess data och konfiguration

HTML
```html
<head>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>

<body>
<canvas id="myChart"></canvas>
...
</body>
```

JavaScript
```javascript
const myChartConfig = { type: '', data: {}, options: {} };

new Chart(ctx, myChartConfig);
```

Det intressanta, dvs utfornmingen av grafen, *myChartConfig*, ligger i konfigurationen.
Grafkonfigurationen är ett objekt som tar in minst 3 värden (```type```, ```data``` och ```options```) enligt följande...

```javascript
const myChartConfig = {
        type: myType,
        data: { 
            labels: myLabels, 
            datasets: [{ data: myValues }] },
        options: myOptions,
        plugins: []
      };

```

Ett fungerande minimerat exempel - Se mappen LAB01

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  </head>
  <body>
    <div style="width: 500px; height: 200px">
      <canvas id="myChart"></canvas>
    </div>

    <script>
      // Skapa javascriptobjektet 'ctx' av canvas elementet
      const ctx = document.getElementById("myChart");

      // Här är exempeldata och minimal konfiguration
      const myType = "bar";
      const myLabels = ["Apelsin", "Banan", "Citron"];
      const myValues = [23, 18, 17];

      // Här sätts hela data+konfigurationen ihop
      const myChartConfig = {
        type: myType,
        data: {
          labels: myLabels,
          datasets: [{ data: myValues }]
        },
        options: {}
      };

      // Här blir data och konfiguration invärde till objektet Chart
      new Chart(ctx, myChartConfig);
    </script>
  </body>
</html>
```

Fler inställningar går att göra. Anledningen att ovanstående minimala konfiguration ändå blir till en graf är att många av ChartJS *default settings* är aktiverade, t.ex. att det blir blå staplar med mörkblå *borders*. 

Fler konfigurationer - se mappen LAB02

```javascript
const myColors = ["#ff000080", "#0000ff80", "#3cb37180"];
const myBorderColor = [ '#ff0000ff', '#0000ffff', '#3cb371ff' ];
const myOptions = { scales: { y: { beginAtZero: true } }, plugins: { legend: {display: false}} };

datasets: [{ data: myValues, backgroundColor: myColors, borderColor: myBorderColor, borderWidth: 2 }],
```

## Type

| Type | Typ | Notering |
|-----|-----|-----|
| Bar | Stapel |
| Bubble | Bubbel | { x, y, r }, {... |
| Doughnut | Munk |  |
| Pie | Vektor |  |
| Line | Linje |  |
| Polar | Rosdiagram |  |
| Radar | "Spindelnät" |  |
| Scatter | Punktdiagram | { x, y }, {... |

## Data

Data i datasets kan vara...

```Array[]```
```javascript
datasets: [{
  data: [20, 10]
}],
```

```Array av Array'er[[..]]```
```javascript
datasets: [{
  data: [[10, 20], [15, null], [20, 10]]
}],
```

```Objekt[{..}]```
```javascript
datasets: [{
  data: [{x: 10, y: 20}, {x: 15, y: null}, {x: 20, y: 10}]
}],
```

## Options

Inställningar i *options* skriver över ChartJS *defaultvärden*. Exempelvis kan följande sättas...

```javascript
responsive: true | false
animation: true | false
Scales: { y: { beginAtZero: true | false }
```
