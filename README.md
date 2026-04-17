<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Заработок онлайн</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: linear-gradient(135deg, #0f0f0f, #1c1c1c);
    color: white;
    text-align: center;
}
.container {
    padding: 50px 20px;
}
h1 {
    font-size: 34px;
}
.btn {
    display: inline-block;
    margin-top: 25px;
    padding: 15px 35px;
    background: #00ff88;
    color: black;
    text-decoration: none;
    font-weight: bold;
    border-radius: 12px;
    transition: 0.3s;
}
.btn:hover {
    background: #00cc6a;
}
.card {
    background: #1a1a1a;
    margin: 20px auto;
    padding: 25px;
    border-radius: 15px;
    max-width: 400px;
}
.review {
    text-align: left;
    margin-top: 15px;
    padding: 15px;
    background: #111;
    border-radius: 10px;
}
.name {
    color: #00ff88;
    font-weight: bold;
}
.online {
    color: #00ff88;
    margin-top: 10px;
}
.timer {
    font-size: 28px;
    color: #ff4444;
    margin-top: 15px;
    font-weight: bold;
}
</style>

</head>

<body>

<div class="container">
    <h1>Залетел на 500 ₽ — вынес 27 000 ₽</h1>
    <p>Рабочая схема. Повторяют даже новички.</p>
    <p class="online">● Сейчас онлайн: 127 человек</p>

    <div class="timer" id="timer">15:00</div>
    <p>⏳ Осталось времени до закрытия схемы</p>

    <a href="https://lkfg.cc/e05c61" class="btn">🔥 ЗАЙТИ И ПОВТОРИТЬ</a>
</div>

<div class="card">
    <h2>💸 Выплата</h2>
    <p>Баланс: 500 ₽ → 27 000 ₽</p>
    <p>Статус: Выплачено ✅</p>
</div>

<div class="card">
    <h2>💬 Отзывы</h2>

    <div class="review">
        <div class="name">Артём</div>
        <div>Поднял 12к за вечер, вообще не ожидал.</div>
    </div>

    <div class="review">
        <div class="name">Дима</div>
        <div>С первого раза +8к, реально выводят.</div>
    </div>

    <div class="review">
        <div class="name">Макс</div>
        <div>Работает, главное не тупить и делать по шагам.</div>
    </div>

</div>

<div class="card">
    <h2>📌 Как это сделать</h2>
    <p>1. Зарегистрируйся</p>
    <p>2. Пополни от 500 ₽</p>
    <p>3. Повтори действия</p>
</div>

<div class="container">
    <p>⚠️ Пока схема работает — можно забирать</p>
    <a href="https://lkfg.cc/e05c61" class="btn">ЗАЙТИ СЕЙЧАС</a>
</div>

<script>
let time = 900; // 15 минут

function updateTimer() {
    let minutes = Math.floor(time / 60);
    let seconds = time % 60;

    if (seconds < 10) seconds = "0" + seconds;

    document.getElementById("timer").innerHTML = minutes + ":" + seconds;

    if (time > 0) {
        time--;
    } else {
        time = 900; // перезапуск таймера
    }
}

setInterval(updateTimer, 1000);
</script>

</body>
</html>
