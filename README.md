# Task-4-web

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Full Project Implementation</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f6f9;
    color: #222;
}

header {
    background: #123c50;
    color: white;
    text-align: center;
    padding: 25px;
}

nav {
    background: #087e8b;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
    font-weight: bold;
}

.container {
    width: 90%;
    max-width: 1000px;
    margin: 25px auto;
}

.card {
    background: white;
    padding: 25px;
    margin-bottom: 25px;
    border-radius: 10px;
    box-shadow: 0 3px 10px #ccc;
}

h2 {
    color: #087e8b;
}

input, select {
    padding: 12px;
    margin: 5px 0;
    border: 1px solid #aaa;
    border-radius: 5px;
    max-width: 100%;
}

button {
    background: #087e8b;
    color: white;
    border: none;
    padding: 12px 18px;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #064f58;
}

ul {
    padding-left: 20px;
}

li {
    margin: 12px 0;
}

.product {
    background: #edf3f5;
    padding: 15px;
    margin: 10px 0;
    border-radius: 8px;
}

footer {
    background: #123c50;
    color: white;
    text-align: center;
    padding: 18px;
}

@media(max-width: 600px) {
    .container {
        width: 95%;
    }

    nav a {
        display: inline-block;
        margin: 8px;
    }

    .card {
        padding: 15px;
    }

    input, select {
        width: 100%;
    }
}
</style>
</head>

<body>

<header>
    <h1>My Personal Website</h1>
    <p>Welcome to My Web Development Project</p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#todo">To-Do List</a>
    <a href="#products">Products</a>
</nav>

<div class="container">

    <!-- PROJECT 1: PORTFOLIO -->

    <section class="card" id="about">
        <h2>1. Personal Portfolio Website</h2>

        <h3>Hello, I am a Web Developer</h3>

        <p>
            Welcome to my personal portfolio website.
            I am learning HTML, CSS and JavaScript.
        </p>

        <h3>About Me</h3>
        <p>
            I am interested in web development
            and creating modern websites.
        </p>

        <h3>My Skills</h3>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>

        <h3>My Projects</h3>
        <p>Personal Website, To-Do List and Product Page.</p>

        <h3>Contact Me</h3>
        <p>Email: example@gmail.com</p>
    </section>


    <!-- PROJECT 2: TODO LIST -->

    <section class="card" id="todo">
        <h2>2. To-Do List App with Local Storage</h2>

        <input type="text" id="taskInput"
        placeholder="Enter your task">

        <button onclick="addTask()">Add Task</button>

        <ul id="taskList"></ul>
    </section>


    <!-- PROJECT 3: PRODUCT LISTING -->

    <section class="card" id="products">
        <h2>3. Product Listing Page</h2>

        <input type="text" id="search"
        placeholder="Search product..."
        oninput="showProducts()">

        <br>

        <select id="category" onchange="showProducts()">
            <option value="All">All Categories</option>
            <option value="Electronics">Electronics</option>
            <option value="Clothing">Clothing</option>
        </select>

        <select id="sort" onchange="showProducts()">
            <option value="default">Sort By</option>
            <option value="low">Price: Low to High</option>
            <option value="high">Price: High to Low</option>
        </select>

        <div id="productList"></div>
    </section>

</div>

<footer>
    <p>My Web Development Project | 2026</p>
</footer>


<script>

// PROJECT 2: TODO LIST

let tasks = JSON.parse(localStorage.getItem("tasks")) || [];

function displayTasks() {
    let list = document.getElementById("taskList");
    list.innerHTML = "";

    tasks.forEach((task, index) => {
        let li = document.createElement("li");
        li.textContent = task + " ";

        let btn = document.createElement("button");
        btn.textContent = "Delete";

        btn.onclick = function() {
            tasks.splice(index, 1);
            saveTasks();
        };

        li.appendChild(btn);
        list.appendChild(li);
    });
}

function addTask() {
    let input = document.getElementById("taskInput");
    let task = input.value.trim();

    if (task === "") {
        alert("Please enter a task!");
        return;
    }

    tasks.push(task);
    input.value = "";

    saveTasks();
}

function saveTasks() {
    localStorage.setItem("tasks", JSON.stringify(tasks));
    displayTasks();
}

displayTasks();


// PROJECT 3: PRODUCT LISTING

let products = [
    {name: "Laptop", category: "Electronics", price: 45000},
    {name: "Mobile", category: "Electronics", price: 15000},
    {name: "Headphones", category: "Electronics", price: 1200},
    {name: "T-Shirt", category: "Clothing", price: 500},
    {name: "Jeans", category: "Clothing", price: 1200},
    {name: "Jacket", category: "Clothing", price: 2000}
];

function showProducts() {

    let search = document.getElementById("search")
        .value.toLowerCase();

    let category = document.getElementById("category").value;

    let sort = document.getElementById("sort").value;

    let filtered = products.filter(product => {

        let matchName = product.name.toLowerCase()
            .includes(search);

        let matchCategory = category === "All" ||
            product.category === category;

        return matchName && matchCategory;
    });

    if (sort === "low") {
        filtered.sort((a, b) => a.price - b.price);
    }

    if (sort === "high") {
        filtered.sort((a, b) => b.price - a.price);
    }

    let output = document.getElementById("productList");
    output.innerHTML = "";

    if (filtered.length === 0) {
        output.innerHTML = "<p>No products found.</p>";
        return;
    }

    filtered.forEach(product => {

        output.innerHTML += `
            <div class="product">
                <h3>${product.name}</h3>
                <p>Category: ${product.category}</p>
                <p>Price: ₹${product.price}</p>
            </div>
        `;
    });
}

showProducts();

</script>

</body>
</html>
