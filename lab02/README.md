# LAB02

Utökat exempel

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
      const ctx = document.getElementById("myChart");

      const myType = "bar";
      const myLabels = ["Apelsin", "Banan", "Citron"];
      const myValues = [23, 18, 17];
      const myColors = ["#ff000080", "#0000ff80", "#3cb37180"];
      const myBorderColor = [ '#ff0000cc', '#0000ffcc', '#3cb371cc' ];
      const myOptions = { scales: { y: { beginAtZero: true } }, plugins: { legend: {display: false}} };

      const myChartConfig = {
        type: myType,
        data: {
          labels: myLabels,
          datasets: [{ data: myValues, backgroundColor: myColors, borderColor: myBorderColor, borderWidth: 2 }],
        },
        options: myOptions,
        plugins: [],
      };

      new Chart(ctx, myChartConfig);
    </script>
  </body>
</html>
```