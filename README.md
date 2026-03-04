<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Arifa</title>
    <style>
        body { margin: 0; background: #0f0c29; background: linear-gradient(to bottom, #24243e, #302b63, #0f0c29); color: #fff; font-family: 'Segoe UI', sans-serif; overflow-x: hidden; text-align: center; display: flex; align-items: center; justify-content: center; min-height: 100vh; }
        .content { padding: 20px; max-width: 600px; z-index: 10; animation: fadeIn 2s ease-in; }
        .wish-text { background: rgba(255, 255, 255, 0.1); padding: 30px; border-radius: 25px; backdrop-filter: blur(15px); border: 1px solid rgba(255, 255, 255, 0.2); line-height: 1.8; box-shadow: 0 15px 35px rgba(0,0,0,0.5); }
        p { font-size: 1.15rem; margin-bottom: 20px; }
        .heart { font-size: 60px; color: #ff758c; animation: beat 1.2s infinite; margin-bottom: 15px; }
        @keyframes beat { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.15); } }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
        .star { position: absolute; background: white; border-radius: 50%; opacity: 0.5; animation: twinkle var(--duration) infinite; }
        @keyframes twinkle { 0%, 100% { opacity: 0.2; } 50% { opacity: 1; } }
    </style>
</head>
<body>
    <div class="content">
        <div class="heart">❤️</div>
        <div class="wish-text">
            <p>"Arifa, did you know? The mosquitoes held a meeting today—they decided not to bite you because it's your birthday! They’ll just sing 'Happy Birthday' in your ear instead! 🦟🎶"</p>
            
            <p>"Stop being sad. It doesn't suit you at all. You look the most beautiful when you have that smile on your face!"</p>
            
            <p>"Dark clouds may come into our lives, but remember, you are the brightest star in the sky. ✨"</p>
            
            <p>"You have a strength inside you that you don't even realize yet. No matter what happens, never let your smile fade. Just know that I (your friend/well-wisher) am always here by your side, standing right behind you!"</p>
            
            <p style="color: #ff7eb3; font-weight: bold; font-size: 1.3rem;">"May your day be as beautiful and special as you are! ❤️"</p>
        </div>
    </div>

    <script>
        for (let i = 0; i < 150; i++) {
            let star = document.createElement('div');
            star.className = 'star';
            let size = Math.random() * 3 + 'px';
            star.style.width = size;
            star.style.height = size;
            star.style.left = Math.random() * 100 + 'vw';
            star.style.top = Math.random() * 100 + 'vh';
            star.style.setProperty('--duration', (Math.random() * 3 + 2) + 's');
            document.body.appendChild(star);
        }
    </script>
</body>
</html>
