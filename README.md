<!DOCTYPE html>
<html lang="si">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Suwesi - ඔබේ ඩිජිටල් සෞඛ්‍ය සහකරු</title>
    <style>
        :root {
            --primary-green: #2ecc71;
            --dark-blue: #1a2a6c;
            --soft-white: #f4f7f6;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            background-color: var(--soft-white);
            color: #333;
            line-height: 1.6;
        }

        nav {
            background: white;
            padding: 15px 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo-text {
            font-size: 28px;
            font-weight: bold;
            color: var(--dark-blue);
            letter-spacing: 1px;
        }

        .logo-dot { color: var(--primary-green); }

        .hero {
            text-align: center;
            padding: 40px 20px;
            background: white;
        }

        .hero h1 { 
            color: var(--dark-blue); 
            font-size: 24px; 
            margin-bottom: 10px;
        }

        .chat-container {
            max-width: 450px;
            margin: 0 auto 30px;
            background: white;
            border-radius: 25px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
        }

        .input-label {
            display: block;
            margin-bottom: 10px;
            font-weight: 600;
            color: #555;
            text-align: left;
        }

        textarea {
            width: 100%;
            border: 2px solid #eee;
            border-radius: 15px;
            padding: 15px;
            font-size: 16px;
            box-sizing: border-box;
            margin-bottom: 20px;
            font-family: inherit;
            transition: border-color 0.3s;
        }

        textarea:focus {
            border-color: var(--primary-green);
            outline: none;
        }

        .send-btn {
            background: var(--primary-green);
            color: white;
            border: none;
            width: 100%;
            padding: 16px;
            border-radius: 15px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s, background 0.3s;
        }

        .send-btn:active {
            transform: scale(0.98);
        }

        #response-area {
            margin-top: 25px;
            display: none;
            padding: 15px;
            border-radius: 15px;
            background: #e8f8f0;
            border-left: 5px solid var(--primary-green);
            text-align: left;
            animation: slideIn 0.4s ease-out;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .footer-note {
            font-size: 12px;
            color: #95a5a6;
            text-align: center;
            padding: 20px;
            max-width: 400px;
            margin: 0 auto;
        }

        .emergency {
            color: #e74c3c;
            font-weight: bold;
            margin-top: 10px;
            display: block;
        }
    </style>
</head>
<body>

<nav>
    <div class="logo-text">Suwesi<span class="logo-dot">.</span></div>
</nav>

<div class="hero">
    <h1>සුවැසි ඩිජිටල් සහකරු</h1>
    <p>ඔබේ සෞඛ්‍ය ගැටලු සිංහලෙන් විමසන්න.</p>
</div>

<div class="chat-container">
    <label class="input-label">රෝග ලක්ෂණ ඇතුළත් කරන්න:</label>
    <textarea id="userQuery" rows="4" placeholder="උදා: මට තද හිසරදය සහ ඇඟපත වේදනාව තිබේ..."></textarea>
    
    <button class="send-btn" onclick="getHelp()">සහාය ලබාගන්න</button>

    <div id="response-area">
        <strong style="color: var(--dark-blue);">සුවැසි සහායක පිළිතුර:</strong>
        <p id="replyText" style="margin-top: 8px;"></p>
        <span class="emergency">හදිසි අවස්ථාවකදී වහාම 1990 අමතන්න.</span>
    </div>
</div>

<div class="footer-note">
    <strong>වගකීමෙන් නිදහස් වීම:</strong> මෙය කෘතිම බුද්ධිය (AI) මගින් ක්‍රියාත්මක වන තොරතුරු පද්ධතියකි. මෙය වෛද්‍යවරයෙකුගේ රෝග විනිශ්චයකට සමාන නොවේ. 
    <br><br>
    © 2024 Suwesi Health Solution
</div>

<script>
    function getHelp() {
        const query = document.getElementById('userQuery').value;
        const area = document.getElementById('response-area');
        const reply = document.getElementById('replyText');

        if(query.trim() === "") {
            alert("කරුණාකර රෝග ලක්ෂණ කිහිපයක් ඇතුළත් කරන්න.");
            return;
        }

        // තාවකාලික පිළිතුර - පසුව මෙයට API සම්බන්ධ කළ හැක
        reply.innerText = "ඔබේ දත්ත විශ්ලේෂණය කරමින් පවතී. දැනට පවතින තත්ත්වය අනුව වැඩිපුර දියර වර්ග පානය කර විවේක ගන්න. උණ දින 2කට වඩා පවතී නම් වෛද්‍යවරයෙකු හමුවන්න.";
        
        area.style.display = 'block';
    }
</script>

</body>
</html>
