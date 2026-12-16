[index.html](https://github.com/user-attachments/files/36442369/index.html)
# portfolio-1
Портфолио Геннадия Шатуло: три демосайта для малого бизнеса — барбершоп «Александра», груминг «Лапки» и автосервис «Мотор». Адаптивная вёрстка и демонстрационные формы заявок.
[index.html](https://github.com/user-attachments/files/36442376/index.html)[index.html](https://github.com/user-attachments/files/36442382/index.html)<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Мотор · Автосервис</title>
  <link rel="stylesheet" href="../style.css">
</head>
<body class="motor">
<a class="skip" href="#main">К содержанию</a>
<header class="wrap top"><a class="brand" href="../index.html">Мотор</a><nav aria-label="Навигация"><a href="#services">Услуги</a><a href="#request">Заявка</a></nav></header>
<main class="wrap" id="main">
  <section class="hero">
    <div class="hero-copy">
      <div class="eyebrow">Автосервис · Алматы</div>
      <h1>Понятный ремонт. Спокойная дорога.</h1>
      <p>Опишите симптомы. На диагностике выясним причину и согласуем работы перед ремонтом.</p>
      <a class="button" href="#request">Оставить заявку <span aria-hidden="true">↗</span></a>
    </div>
    <picture class="hero-image"><img src="hero.jpg" alt="Механик у автомобиля с открытым капотом" width="1200" height="900" fetchpriority="high"></picture>
  </section>
  <section class="section" id="services">
    <h2>Услуги</h2>
    <div class="grid"><article class='card'><h3>Диагностика</h3><p>Разберёмся с ошибками, посторонними звуками и изменениями в работе машины.</p></article><article class='card'><h3>Ремонт ходовой</h3><p>Проверим подвеску и определим, какие детали нуждаются в замене.</p></article><article class='card'><h3>Замена масла</h3><p>Подберём масло и фильтр по параметрам автомобиля.</p></article></div>
  </section>
  <section class="request" id="request">
    <div><h2>Заявка на услугу</h2><p id="demo-note">Для демонстрации используй вымышленные данные. Форма показывает результат на экране.</p></div>
    <form aria-describedby="demo-note">
      <label>Услуга<select name="service" required><option value="">Выберите услугу</option><option>Диагностика</option><option>Ремонт ходовой</option><option>Замена масла</option></select></label>
      <label>Марка, модель и что случилось<textarea name="details" rows="3" maxlength="240" required></textarea></label>
      <button class="button" type="submit">Проверить заявку <span aria-hidden="true">↗</span></button>
      <output role="status" aria-live="polite"></output>
    </form>
  </section>
</main>
<footer class="wrap footer"><span>Мотор · Демонстрационный сайт</span><a href="../index.html">Все работы</a></footer>

<script>
  const form = document.querySelector('form');
  form.addEventListener('submit', (event) => {
    event.preventDefault();
    const service = new FormData(form).get('service');
    form.querySelector('output').textContent = 'Услуга выбрана: ' + service + '. В демоверсии данные не отправляются.';
  });
  form.addEventListener('input', () => {
    form.querySelector('output').textContent = '';
  });
</script>

</body>
</html>
