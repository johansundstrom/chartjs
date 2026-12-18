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
      const myColors = ["#ff000033", "#0000ff33", "#3cb37133"];
      const myBorderColor = [ '#ff000080', '#0000ff80', '#3cb37180' ];
      const myBorderWidth = 2;
      const borderRadius = 10;
      const myOptions = { scales: { y: { beginAtZero: true } }, plugins: { legend: {display: false}} };

      const myChartConfig = {
        type: myType,
        data: {
          labels: myLabels,
          datasets: [{ data: myValues, backgroundColor: myColors, borderColor: myBorderColor, borderWidth: myBorderWidth, borderRadius: borderRadius }],
        },
        options: myOptions,
        plugins: [],
      };

      new Chart(ctx, myChartConfig);
    </script>
  </body>
</html>
```