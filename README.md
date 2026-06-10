<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Data Attributes задания</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<!-- ЗАДАНИЕ 1 -->
<section>
  <h2>Задание 1 — смена цвета (data-color)</h2>

  <ul>
    <li data-color="red">Элемент 1</li>
    <li data-color="blue">Элемент 2</li>
    <li data-color="green">Элемент 3</li>
  </ul>
</section>

<!-- ЗАДАНИЕ 2 -->
<section>
  <h2>Задание 2 — фильтрация товаров</h2>

  <label for="categorySelect">Выберите категорию:</label>

  <select id="categorySelect">
    <option value="all">Все товары</option>
    <option value="electronics">Электроника</option>
    <option value="clothing">Одежда</option>
  </select>

  <div class="product" data-category="electronics">Телевизор</div>
  <div class="product" data-category="clothing">Куртка</div>
  <div class="product" data-category="electronics">Смартфон</div>
  <div class="product" data-category="clothing">Штаны</div>
</section>

<!-- ЗАДАНИЕ 3 -->
<section>
  <h2>Задание 3 — показать детали</h2>

  <div class="item">
    Название товара 1
    <button class="details-btn" data-details="Дополнительные характеристики товара 1">
      Показать информацию
    </button>
    <p class="details hidden"></p>
  </div>

  <div class="item">
    Название товара 2
    <button class="details-btn" data-details="Дополнительные характеристики товара 2">
      Показать информацию
    </button>
    <p class="details hidden"></p>
  </div>

</section>

<script src="script.js"></script>

</body>
</html>






body {
  font-family: Arial, sans-serif;
  padding: 20px;
}

section {
  margin-bottom: 40px;
  padding: 15px;
  border: 1px solid #ccc;
  border-radius: 10px;
}

li {
  cursor: pointer;
  margin-bottom: 5px;
}

.product {
  padding: 8px;
  margin: 5px 0;
  background: #f2f2f2;
  border-radius: 5px;
}

.item {
  margin-top: 10px;
  padding: 10px;
  border: 1px solid #ddd;
}

button {
  margin-top: 5px;
  cursor: pointer;
}

.hidden {
  display: none;
}







// ==========================
// ЗАДАНИЕ 1: data-color
// ==========================

const items = document.querySelectorAll("li");

items.forEach(item => {
  item.addEventListener("click", () => {
    const color = item.dataset.color;
    item.style.color = color;
  });
});


// ==========================
// ЗАДАНИЕ 2: фильтрация
// ==========================

const select = document.getElementById("categorySelect");
const products = document.querySelectorAll(".product");

select.addEventListener("change", () => {
  const value = select.value;

  products.forEach(product => {
    const category = product.dataset.category;

    if (value === "all" || value === category) {
      product.style.display = "block";
    } else {
      product.style.display = "none";
    }
  });
});


// ==========================
// ЗАДАНИЕ 3: показать детали
// ==========================

const buttons = document.querySelectorAll(".details-btn");

buttons.forEach(btn => {
  btn.addEventListener("click", () => {
    const detailsText = btn.dataset.details;
    const parent = btn.parentElement;
    const paragraph = parent.querySelector(".details");

    if (paragraph.classList.contains("hidden")) {
      paragraph.textContent = detailsText;
      paragraph.classList.remove("hidden");
      btn.textContent = "Скрыть информацию";
    } else {
      paragraph.classList.add("hidden");
      btn.textContent = "Показать информацию";
    }
  });
});
