<DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compoatible" content="IE=edge">
        <meta name="viewport" content="width-device-width, inttial-scole=1.0">
        <title>Catch The Zelya! A Ukrainian Game</title> 
        <link rel="stylesheet" href="css/style.css"> 
        <link rel="icon" type="image/png" href="GdTnOu9WgAAr6Wt.jpeg">
        <link rel="script" href="js/script.js">
    </head>
    <body>
        <h1>Catch the Zelensky! A Ukrainian Game</h1>
        <h2 style="color: blue;">Support Mykolaiv, Ukraine!</h2>
        <p>Click on the image to score points. Don't miss!</p>
        <p1>Support Ukraine by donating through the payment methods below:</p1>
        <p2> Made in Mykolaiv, with love to Ukraine!</p2>
        <div class="game-container">
      <p>Score: <span id="score">0</span></p>
    <img src="GdTnOu9WgAAr6Wt.jpeg" alt="Zelensky" id="target" onclick="scorePoint()">
     <save score>Save Score</save>
        <payment><a href="https://donatello.to/AndreyGerat">Donate via Donatello</a></payment> 
        <button save score>Save Score</button>
        </div>
    </body>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #f0f0f0;
        }
        .game-container {
            position: relative;
            width: 300px;
            height: 300px;
            margin: 20px auto;
            border: 2px solid #000;
            background-color: #fff;
        }
        #target {
            position: absolute;
            width: 100px;
            height: 100px;
            cursor: pointer;
        }
        #score {
            font-weight: bold;
        }
      
        donatello {
            display: block;
            margin-top: 20px;
            font-size: 18px;
        }  
        donatello a {
            text-decoration: none;
            color: #fff;
            background-color: #007bff;
            padding: 10px 20px;
            border-radius: 5px;
        } 
        payment {
            display: block;
            margin-top: 20px;
            font-size: 18px;
        }
        payment a {
            text-decoration: none;
            color: #fff;
            background-color: #007bff;
            padding: 10px 20px;
            border-radius: 5px;
        }
        donatello a:hover {
            background-color: #0056b3;
        }
        :savescore {
            margin-top: 20px;
        }
        :savescore a {
            text-decoration: none;
            color: #fff;
            background-color: #28a745;
            padding: 10px 20px;
            border-radius: 5px;
        }
        :savescore a:hover {
            background-color: #1e7e34;
            padding: 10px 20px;
            border-radius: 5px;
            border-end-end-radius: calc();
            font-size: large; 
            font-weight: bold;
            text-decoration: underline;
            text-decoration-color: yellow;
            text-decoration-thickness: 4px;
            text-underline-offset: 6px;
            text-transform: uppercase;
            letter-spacing: 2px;
            word-spacing: 4px;
            line-height: 1.5;
            text-align: center;
            text-indent: 20px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            transition: all 0.3s ease;
            cursor: pointer;
            display: inline-block;
            margin: 10px;
            padding: 10px 20px;
            font-size: 16px;
            font-weight: bold;
            text-align: center;
            text-decoration: none;
            border-radius: 5px;
            background-color: #28a745;
            color: white;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            transition: all 0.3s ease;
            cursor: pointer;
            display: inline-block;
            margin: 10px;
            padding: 10px 20px;
            font-size: 16px;
            font-weight: bold;
            text-align: center;
            text-decoration: none;
            border-radius: 5px;
            background-color: #28a745;
            color: white;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            transition: all 0.3s ease;
            cursor: pointer;
            display: inline-block;
            margin: 10px;
            padding: 10px 20px;
            font-size: 16px;
            font-weight: bold;
            text-align: center;
            text-decoration: none;
            border-radius: 5px;
            background-color: #28a745;
            color: white;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            transition: all 0.3s ease;
            cursor: pointer;
        }
        button {
            margin-top: 20px;
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
            border: none;
            border-radius: 5px;
            background-color: #28a745;
            color: white;
        }
        button:hover {
            background-color: #1e7e34;
        }
    </style>
    <script>
        let score = 0;
        const target = document.getElementById('target');
        const scoreDisplay = document.getElementById('score'); 
        function scorePoint() {
            score++;
            scoreDisplay.textContent = score;
            moveTarget();
        }
        function moveTarget() {
            const gameContainer = document.querySelector('.game-container');
            const maxX = gameContainer.clientWidth - target.clientWidth;
            const maxY = gameContainer.clientHeight - target.clientHeight;
            const randomX = Math.floor(Math.random() * maxX);
            const randomY = Math.floor(Math.random() * maxY);
            target.style.left = `${randomX}px`;
            target.style.top = `${randomY}px`;
        }   
        moveTarget();
        function saveScore() {
            const playerName = prompt("Enter your name to save your score:");
            if (playerName) {
                const scoreData = {
                    name: playerName,
                    score: score
                };
                localStorage.setItem('zelenskyGameScore', JSON.stringify(scoreData));
                alert(`Score saved! ${playerName}: ${score}`);
            }
        }
        document.querySelector('button').addEventListener('click', saveScore);
    </script>
</html> 
