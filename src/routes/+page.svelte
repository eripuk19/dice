<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Shake the Dice</title>
  <style>
    body {
      font-family: sans-serif;
      text-align: center;
      padding-top: 50px;
      background: #f0f0f0;
    }
    h1 {
      font-size: 2em;
      color: #333;
    }
    #dice {
      width: 150px;
      height: 150px;
      margin: 20px auto;
      background-size: contain;
    }
    #number {
      font-size: 2em;
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <h1>Shake to Roll the Dice</h1>
  <img id="dice" src="https://upload.wikimedia.org/wikipedia/commons/1/1b/Dice-1-b.svg" alt="Dice">
  

  <script>
    let lastShake = 0;

    function rollDice() {
      const roll = Math.floor(Math.random() * 6) + 1;
      document.getElementById('number').textContent = 'Roll: ' + roll;
      document.getElementById('dice').src = `https://upload.wikimedia.org/wikipedia/commons/${getDiceSVG(roll)}`;
      console.log("Dice rolled:", roll);
    }

    function getDiceSVG(num) {
      const paths = {
        1: "1/1b/Dice-1-b.svg",
        2: "5/5f/Dice-2-b.svg",
        3: "b/b1/Dice-3-b.svg",
        4: "f/fd/Dice-4-b.svg",
        5: "0/08/Dice-5-b.svg",
        6: "2/26/Dice-6-b.svg"
      };
      return paths[num];
    }

    window.addEventListener("devicemotion", (event) => {
      const acc = event.accelerationIncludingGravity;

      const totalAcc = Math.sqrt(
        acc.x * acc.x + acc.y * acc.y + acc.z * acc.z
      );

      const now = Date.now();

      if (totalAcc > 15) {
        if (now - lastShake > 1000) {
          console.log("Shake detected!");
          rollDice();
          lastShake = now;
        }
      }
    });
  </script>
</body>
</html>
