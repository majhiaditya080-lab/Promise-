# Promise-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Promise Day: Heart Hunter</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background: #fff0f3;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            text-align: center;
        }
        #game-container {
            height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        h1 { color: #ff4d6d; margin-top: 20px; }
        #heart {
            position: absolute;
            font-size: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            user-select: none;
        }
        #message-box {
            background: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            max-width: 80%;
            display: none;
            border: 2px solid #ff4d6d;
            animation: pop 0.3s ease-out;
        }
        @keyframes pop {
            0% { transform: scale(0.8); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
        .btn {
            background: #ff4d6d;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 20px;
            margin-top: 15px;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <div id="game-container">
        <h1>Find My Heart! 💖</h1>
        <p id="instruction">Catch the moving heart to unlock a promise...</p>
        
        <div id="heart">❤️</div>

        <div id="message-box">
            <h2 id="promise-title">A Promise for You:</h2>
            <p id="promise-text"></p>
            <button class="btn" onclick="resetGame()">Find Another</button>
        </div>
    </div>

    <script>
        const heart = document.getElementById('heart');
        const messageBox = document.getElementById('message-box');
        const promiseText = document.getElementById('promise-text');
        const instruction = document.getElementById('instruction');

        const promises = [
            "I promise to be your biggest fan and your toughest protector.",
            "I promise to never let go of your hand, especially when things get hard.",
            "I promise to find the beauty in you every single day.",
            "I promise to keep our life full of laughter and late-night snacks.",
            "I promise that my heart will always find its way back to yours."
        ];

        function moveHeart() {
            const x = Math.random() * (window.innerWidth - 100);
            const y = Math.random() * (window.innerHeight - 100);
            heart.style.left = x + 'px';
            heart.style.top = y + 'px';
        }

        // Move heart every second until caught
        let mover = setInterval(moveHeart, 1000);

        heart.addEventListener('click', () => {
            clearInterval(mover);
            heart.style.display = 'none';
            instruction.style.display = 'none';
            
            const randomPromise = promises[Math.floor(Math.random() * promises.length)];
            promiseText.innerText = randomPromise;
            messageBox.style.display = 'block';
        });

        function resetGame() {
            messageBox.style.display = 'none';
            heart.style.display = 'block';
            instruction.style.display = 'block';
            mover = setInterval(moveHeart, 1000);
        }

        moveHeart();
    </script>
</body>
</html>
