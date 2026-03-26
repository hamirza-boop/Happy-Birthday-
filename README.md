<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday! 🎉</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }
        
        /* Animated Background Stars/Balloons */
        .bg-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }
        
        .balloon {
            position: absolute;
            width: 50px;
            height: 70px;
            background: radial-gradient(circle at 30% 30%, #ff6b6b, #ee5a24);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            animation: float 6s ease-in-out infinite;
        }
        
        .balloon::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 2px;
            height: 20px;
            background: #333;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(5deg); }
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            position: relative;
            z-index: 10;
            text-align: center;
        }
        
        h1 {
            font-size: 4rem;
            color: #fff;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.3);
            margin-bottom: 20px;
            animation: bounce 2s infinite;
        }
        
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
            40% { transform: translateY(-10px); }
            60% { transform: translateY(-5px); }
        }
        
        .cake {
            font-size: 6rem;
            margin: 30px 0;
            animation: wiggle 3s infinite;
        }
        
        @keyframes wiggle {
            0%, 100% { transform: rotate(0deg); }
            25% { transform: rotate(5deg); }
            75% { transform: rotate(-5deg); }
        }
        
        .message {
            background: rgba(255,255,255,0.95);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            margin: 40px 0;
            font-size: 1.5rem;
            color: #333;
            line-height: 1.6;
        }
        
        .countdown {
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            padding: 30px;
            border-radius: 15px;
            margin: 30px 0;
            box-shadow: 0 10px 30px rgba(255,215,0,0.4);
        }
        
        .countdown h2 {
            font-size: 2rem;
            color: #b8860b;
            margin-bottom: 20px;
        }
        
        .time {
            font-size: 3rem;
            font-weight: 700;
            color: #8b4513;
        }
        
        .guestbook {
            margin-top: 40px;
        }
        
        .guestbook input {
            width: 70%;
            padding: 15px;
            font-size: 1.2rem;
            border: 3px solid #ff9a9e;
            border-radius: 10px;
            margin-right: 10px;
        }
        
        .guestbook button {
            padding: 15px 30px;
            font-size: 1.2rem;
            background: #ff6b6b;
            color: white;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .guestbook button:hover {
            background: #ee5a24;
            transform: scale(1.05);
        }
        
        .messages {
            margin-top: 20px;
            max-height: 200px;
            overflow-y: auto;
        }
        
        .message-item {
            background: #f8f9fa;
            padding: 15px;
            margin: 10px 0;
            border-radius: 10px;
            border-left: 5px solid #ff6b6b;
        }
        
        @media (max-width: 768px) {
            h1 { font-size: 2.5rem; }
            .cake { font-size: 4rem; }
            .guestbook input { width: 60%; margin-bottom: 10px; }
        }
    </style>
</head>
<body>
    <div class="bg-animation" id="balloons"></div>
    
    <div class="container">
        <h1>Happy Birthday, [Hamirza]! 🎂✨</h1>
        <div class="cake">🎂🥳🎈</div>
        
        <div class="message">
            <p>Today you turn <strong>[17]</strong>! 🎉</p>
            <p>Celebrating your special day on <strong>[21 July]</strong>! Make it unforgettable! 🌟</p>
            <p>Wishing you joy, success, and endless cake! 🥂</p>
        </div>
        
        <div class="countdown">
            <h2>🎊 Party Time Countdown 🎊</h2>
            <div class="time" id="countdown">Click "Start Party!" to begin!</div>
        </div>
        
        <div class="guestbook">
            <h3>Leave a Birthday Message! 💌</h3>
            <input type="text" id="messageInput" placeholder="Type your message here...">
            <button onclick="addMessage()">Send 🎁</button>
            <div class="messages" id="messages"></div>
        </div>
    </div>

    <script>
        // Create floating balloons
        function createBalloons() {
            const container = document.getElementById('balloons');
            for (let i = 0; i < 20; i++) {
                const balloon = document.createElement('div');
                balloon.className = 'balloon';
                balloon.style.left = Math.random() * 100 + '%';
                balloon.style.animationDelay = Math.random() * 6 + 's';
                balloon.style.background = `hsl(${Math.random() * 60 + 300}, 70%, 60%)`;
                container.appendChild(balloon);
            }
        }
        createBalloons();

        // Countdown timer (customize end date)
        let partyTime = new Date();
        partyTime.setHours(23, 59, 59); // Ends at 11:59 PM today

        function updateCountdown() {
            const now = new Date().getTime();
            const distance = partyTime - now;
            
            if (distance < 0) {
                document.getElementById('countdown').innerHTML = 'PARTY TIME! 🎉🥳';
                return;
            }
            
            const hours = Math.floor(distance / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);
            
            document.getElementById('countdown').innerHTML = 
                `${hours}h ${minutes}m ${seconds}s`;
        }
        setInterval(updateCountdown, 1000);

        // Guestbook
        function addMessage() {
            const input = document.getElementById('messageInput');
            const message = input.value.trim();
            if (message) {
                const messagesDiv = document.getElementById('messages');
                const messageItem = document.createElement('div');
                messageItem.className = 'message-item';
                messageItem.innerHTML = `<strong>${new Date().toLocaleTimeString()}</strong><br>${message}`;
                messagesDiv.appendChild(messageItem);
                input.value = '';
                messagesDiv.scrollTop = messagesDiv.scrollHeight;
            }
        }

        // Enter key support
        document.getElementById('messageInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') addMessage();
        });

        // Confetti effect on load
        function confetti() {
            for (let i = 0; i < 100; i++) {
                const conf = document.createElement('div');
                conf.innerText = '🎉';
                conf.style.position = 'fixed';
                conf.style.left = Math.random() * 100 + 'vw';
                conf.style.top = '-10px';
                conf.style.fontSize = '20px';
                conf.style.pointerEvents = 'none';
                conf.style.zIndex = '100';
                conf.style.animation = `fall ${Math.random() * 3 + 2}s linear forwards`;
                document.body.appendChild(conf);
                
                setTimeout(() => conf.remove(), 5000);
            }
        }
        
        // Add fall animation
        const style = document.createElement('style');
        style.textContent = `
            @keyframes fall {
                to {
                    transform: translateY(100vh) rotate(360deg);
                    opacity: 0;
                }
            }
        `;
        document.head.appendChild(style);

        // Trigger confetti after 1 second
        setTimeout(confetti, 1000);
    </script>
</body>
</html>
