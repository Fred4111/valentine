<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Pkay's heartily utterances</title>
<style>
    body {
        margin: 0;
        font-family: 'Segoe UI', sans-serif;
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        height: 100vh;
        text-align: center;
        overflow: hidden;
    }

    h1 {
        margin-top: 20px;
        color: #fff;
        text-shadow: 2px 2px 5px rgba(0,0,0,0.2);
    }

    .card {
        background: white;
        padding: 30px;
        border-radius: 20px;
        box-shadow: 0 15px 40px rgba(0,0,0,0.2);
        max-width: 350px;
        animation: float 3s ease-in-out infinite;
    }

    @keyframes float {
        0% { transform: translateY(0px); }
        50% { transform: translateY(-10px); }
        100% { transform: translateY(0px); }
    }

    button {
        padding: 12px 20px;
        margin: 10px;
        border: none;
        border-radius: 25px;
        font-size: 16px;
        cursor: pointer;
        transition: 0.3s;
    }

    .yes { background: #ff4d6d; color: white; }
    .cant-no { background: #ff85a1; color: white; }

    button:hover {
        transform: scale(1.1);
    }

    .result {
        display: none;
        margin-top: 20px;
        animation: fadeIn 1.5s forwards;
    }

    @keyframes fadeIn {
        from { opacity: 0; transform: scale(0.8); }
        to { opacity: 1; transform: scale(1); }
    }

    .bears {
        font-size: 60px;
        animation: hug 1s infinite alternate;
    }

    @keyframes hug {
        from { transform: scale(1); }
        to { transform: scale(1.1); }
    }

    .love-text {
        margin-top: 10px;
        font-weight: bold;
        color: #d6336c;
    }
</style>
</head>
<body>

<h1>Pkay's heartily utterances</h1>

<div class="card" id="questionBox">
    <h2>Will you be my Valentine? 💖</h2>
    <button class="yes" onclick="showLove()">Yes</button>
    <button class="cant-no" onclick="showLove()">I cant say no</button>

    <div class="result" id="loveResult">
        <div class="bears">🧸❤️🧸</div>
        <div class="love-text">
            I love you so much Judith, you are my queen 👑
        </div>
    </div>
</div>

<script>
function showLove() {
    document.getElementById("loveResult").style.display = "block";
}
</script>

</body>
</html>
