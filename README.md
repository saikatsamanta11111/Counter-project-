# Counter-project-
<!DOCTYPE html>
<html>
<head>
  <title>Counter</title>
  <style>
    body { font-family: Arial; text-align: center; padding-top: 50px; }
    button { padding: 10px 20px; font-size: 16px; }
    h1 { font-size: 50px; }
  </style>
</head>
<body>
  <h1 id="counter">0</h1>
  <button onclick="decrease()">-</button>
  <button onclick="reset()">Reset</button>
  <button onclick="increase()">+</button>

  <script>
    let count = 0;
    const counter = document.getElementById('counter');

    function increase() {
      count++;
      counter.textContent = count;
    }

    function decrease() {
      count--;
      counter.textContent = count;
    }

    function reset() {
      count = 0;
      counter.textContent = count;
    }
  </script>
</body>
</html>