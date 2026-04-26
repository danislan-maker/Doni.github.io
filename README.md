# Doni.github.io
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Ты меня любишь?</title>

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
    body {
        text-align: center;
        font-family: Arial, sans-serif;
        background-color: #ffe6f0;
        padding-top: 80px;
        overflow: hidden;
    }

    h1 {
        font-size: 28px;
    }

    button {
        font-size: 22px;
        padding: 15px 25px;
        border: none;
        border-radius: 12px;
        cursor: pointer;
        position: absolute;
        transition: 0.2s;
    }

    #yes {
        background-color: lightgreen;
        left: 25%;
        top: 55%;
        transform: translate(-50%, -50%);
    }

    #no {
        background-color: lightcoral;
        left: 75%;
        top: 55%;
        transform: translate(-50%, -50%);
    }

    #result {
        font-size: 30px;
        margin-top: 40px;
        color: red;
        font-weight: bold;
    }
</style>
</head>

<body>

<div id="container">
    <h1 id="question">Ты меня любишь? ❤️</h1>

    <button id="yes">Да</button>
    <button id="no">Нет</button>
</div>

<div id="result"></div>

<script>
let yesButton = document.getElementById("yes");
let noButton = document.getElementById("no");
let container = document.getElementById("container");

function moveButton() {
    // Убегает кнопка "Нет"
    let maxX = window.innerWidth - noButton.offsetWidth;
    let maxY = window.innerHeight - noButton.offsetHeight;

    let x = Math.random() * maxX;
    let y = Math.random() * maxY;

    noButton.style.left = x + "px";
    noButton.style.top = y + "px";

    // Увеличивается кнопка "Да"
    let currentSize =
        parseFloat(window.getComputedStyle(yesButton).fontSize);

    yesButton.style.fontSize =
        (currentSize + 4) + "px";
}

noButton.addEventListener("touchstart", moveButton);
noButton.addEventListener("mouseover", moveButton);
noButton.addEventListener("click", moveButton);

yesButton.addEventListener("click", function() {
    container.style.display = "none";

    document.getElementById("result").innerText =
        "Жанм го. Я тоже тебя люблю❤️";
});
</script>

</body>
</html>
