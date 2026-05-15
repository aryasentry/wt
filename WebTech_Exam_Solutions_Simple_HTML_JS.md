# Web Technology Exam Solutions - Simplified HTML and JavaScript

Use this file to replace the `index.html` parts from `WebTech_Exam_Solutions.md`. The XML, CSS, Servlet, JSP, and `web.xml` parts can remain the same unless your teacher asks for changes.

The JavaScript here is intentionally simple: normal functions, simple loops, clear variable names, and fewer advanced shortcuts.

---

## Q1. Multi-Step Student Registration System

### Description

This form is divided into three steps. JavaScript checks the current step before showing the next step. At the end, the form submits to `RegisterServlet`.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Student Registration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Student Registration</h2>

  <form action="RegisterServlet" method="post" onsubmit="return checkCourses()">
    <div id="step1">
      <h3>Step 1: Personal Details</h3>
      <label>Name</label>
      <input type="text" id="name" name="name">

      <label>Email</label>
      <input type="email" id="email" name="email">

      <label>Phone</label>
      <input type="text" id="phone" name="phone">

      <button type="button" onclick="nextStep1()">Next</button>
    </div>

    <div id="step2" style="display:none">
      <h3>Step 2: Academic Details</h3>
      <label>Department</label>
      <input type="text" id="dept" name="dept">

      <label>Year</label>
      <select id="year" name="year">
        <option value="">Select</option>
        <option>1st Year</option>
        <option>2nd Year</option>
        <option>3rd Year</option>
        <option>4th Year</option>
      </select>

      <label>GPA</label>
      <input type="number" id="gpa" name="gpa" min="0" max="10" step="0.1">

      <button type="button" onclick="showStep(1)">Back</button>
      <button type="button" onclick="nextStep2()">Next</button>
    </div>

    <div id="step3" style="display:none">
      <h3>Step 3: Course Preferences</h3>
      <p><input type="checkbox" name="courses" value="Web Technology"> Web Technology</p>
      <p><input type="checkbox" name="courses" value="DBMS"> DBMS</p>
      <p><input type="checkbox" name="courses" value="AI"> Artificial Intelligence</p>
      <p><input type="checkbox" name="courses" value="Computer Networks"> Computer Networks</p>

      <button type="button" onclick="showStep(2)">Back</button>
      <button type="submit">Submit</button>
    </div>
  </form>
</div>

<script>
function showStep(stepNumber) {
  document.getElementById("step1").style.display = "none";
  document.getElementById("step2").style.display = "none";
  document.getElementById("step3").style.display = "none";
  document.getElementById("step" + stepNumber).style.display = "block";
}

function nextStep1() {
  var name = document.getElementById("name").value;
  var email = document.getElementById("email").value;
  var phone = document.getElementById("phone").value;

  if (name == "" || email == "" || phone == "") {
    alert("Please fill all personal details");
    return;
  }

  if (phone.length != 10 || isNaN(phone)) {
    alert("Phone number must contain exactly 10 digits");
    return;
  }

  showStep(2);
}

function nextStep2() {
  var dept = document.getElementById("dept").value;
  var year = document.getElementById("year").value;
  var gpa = document.getElementById("gpa").value;

  if (dept == "" || year == "" || gpa == "") {
    alert("Please fill all academic details");
    return;
  }

  showStep(3);
}

function checkCourses() {
  var courses = document.getElementsByName("courses");
  var selected = false;

  for (var i = 0; i < courses.length; i++) {
    if (courses[i].checked == true) {
      selected = true;
    }
  }

  if (selected == false) {
    alert("Please select at least one course");
    return false;
  }

  return true;
}
</script>
</body>
</html>
```

---

## Q2. Online Food Ordering Interface

### Description

This page shows six food items. JavaScript calculates the total whenever the user changes quantity. Delivery charge is added if the subtotal is below Rs. 500.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Food Order</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Food Order</h2>

  <form action="OrderServlet" method="post" onsubmit="return checkOrder()">
    <p>Burger - Rs.120 <input type="number" id="q0" name="q0" value="0" min="0" oninput="calculate()"></p>
    <p>Pizza - Rs.250 <input type="number" id="q1" name="q1" value="0" min="0" oninput="calculate()"></p>
    <p>Pasta - Rs.180 <input type="number" id="q2" name="q2" value="0" min="0" oninput="calculate()"></p>
    <p>Sandwich - Rs.90 <input type="number" id="q3" name="q3" value="0" min="0" oninput="calculate()"></p>
    <p>Noodles - Rs.150 <input type="number" id="q4" name="q4" value="0" min="0" oninput="calculate()"></p>
    <p>Ice Cream - Rs.80 <input type="number" id="q5" name="q5" value="0" min="0" oninput="calculate()"></p>

    <hr>
    <p>Subtotal: <b id="subtotal">Rs.0</b></p>
    <p>Delivery: <b id="delivery">Rs.0</b></p>
    <p>Grand Total: <b id="grand">Rs.0</b></p>

    <button type="submit">Place Order</button>
  </form>
</div>

<script>
var prices = [120, 250, 180, 90, 150, 80];

function calculate() {
  var subtotal = 0;

  for (var i = 0; i < prices.length; i++) {
    var quantity = document.getElementById("q" + i).value;
    quantity = Number(quantity);
    subtotal = subtotal + (quantity * prices[i]);
  }

  var delivery = 0;
  if (subtotal > 0 && subtotal < 500) {
    delivery = 50;
  }

  var grand = subtotal + delivery;

  document.getElementById("subtotal").innerHTML = "Rs." + subtotal;
  document.getElementById("delivery").innerHTML = "Rs." + delivery;
  document.getElementById("grand").innerHTML = "Rs." + grand;

  return subtotal;
}

function checkOrder() {
  var subtotal = calculate();

  if (subtotal == 0) {
    alert("Please select at least one item");
    return false;
  }

  return true;
}
</script>
</body>
</html>
```

---

## Q3. XML University Courses

### Description

This page reads `courses.xml`, displays all courses in a table, filters by semester, and searches by title.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Courses</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container" style="width:700px">
  <h2>University Courses</h2>

  <input type="text" id="search" placeholder="Search title" onkeyup="showCourses()">

  <select id="semester" onchange="showCourses()">
    <option value="">All Semesters</option>
    <option>1</option>
    <option>2</option>
    <option>3</option>
    <option>4</option>
    <option>5</option>
    <option>6</option>
  </select>

  <table>
    <thead>
      <tr>
        <th>Code</th>
        <th>Title</th>
        <th>Credits</th>
        <th>Instructor</th>
        <th>Semester</th>
      </tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<script>
var courseList = [];

fetch("courses.xml")
  .then(function(response) {
    return response.text();
  })
  .then(function(data) {
    var parser = new DOMParser();
    var xml = parser.parseFromString(data, "text/xml");
    var courses = xml.getElementsByTagName("course");

    for (var i = 0; i < courses.length; i++) {
      var course = {};
      course.code = courses[i].getElementsByTagName("code")[0].textContent;
      course.title = courses[i].getElementsByTagName("title")[0].textContent;
      course.credits = courses[i].getElementsByTagName("credits")[0].textContent;
      course.instructor = courses[i].getElementsByTagName("instructor")[0].textContent;
      course.semester = courses[i].getElementsByTagName("semester")[0].textContent;
      courseList.push(course);
    }

    showCourses();
  });

function showCourses() {
  var searchText = document.getElementById("search").value.toLowerCase();
  var selectedSemester = document.getElementById("semester").value;
  var rows = "";

  for (var i = 0; i < courseList.length; i++) {
    var c = courseList[i];
    var titleMatch = c.title.toLowerCase().indexOf(searchText) != -1;
    var semesterMatch = selectedSemester == "" || c.semester == selectedSemester;

    if (titleMatch && semesterMatch) {
      rows = rows + "<tr>";
      rows = rows + "<td>" + c.code + "</td>";
      rows = rows + "<td>" + c.title + "</td>";
      rows = rows + "<td>" + c.credits + "</td>";
      rows = rows + "<td>" + c.instructor + "</td>";
      rows = rows + "<td>" + c.semester + "</td>";
      rows = rows + "</tr>";
    }
  }

  document.getElementById("tableBody").innerHTML = rows;
}
</script>
</body>
</html>
```

---

## Q4. Secure Login Page

### Description

This page checks username and password rules before submitting to `LoginServlet`. It also has a simple show/hide password button.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Login</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-box">
  <h2>Login</h2>

  <form action="LoginServlet" method="post" onsubmit="return validateLogin()">
    <label>Username</label>
    <input type="text" id="username" name="username">

    <label>Password</label>
    <input type="password" id="password" name="password">
    <button type="button" onclick="togglePassword()">Show / Hide Password</button>

    <p id="message" style="color:red"></p>

    <button type="submit">Login</button>
  </form>
</div>

<script>
function togglePassword() {
  var passwordBox = document.getElementById("password");

  if (passwordBox.type == "password") {
    passwordBox.type = "text";
  } else {
    passwordBox.type = "password";
  }
}

function validateLogin() {
  var username = document.getElementById("username").value;
  var password = document.getElementById("password").value;
  var message = document.getElementById("message");

  if (username.length < 6) {
    message.innerHTML = "Username must be at least 6 characters";
    return false;
  }

  var hasUpper = /[A-Z]/.test(password);
  var hasLower = /[a-z]/.test(password);
  var hasNumber = /[0-9]/.test(password);

  if (hasUpper == false || hasLower == false || hasNumber == false) {
    message.innerHTML = "Password must contain uppercase, lowercase, and number";
    return false;
  }

  return true;
}
</script>
</body>
</html>
```

---

## Q5. XML Employee Information

### Description

This page reads employee data from XML. It can show all employees, sort by salary, or show employees with experience above 5 years.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Employees</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container" style="width:700px">
  <h2>Employee Information</h2>

  <button onclick="showAll()">Show All</button>
  <button onclick="sortBySalary()">Sort by Salary</button>
  <button onclick="filterExperience()">Experience Above 5</button>

  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Department</th>
        <th>Salary</th>
        <th>Experience</th>
      </tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<script>
var employees = [];

fetch("employees.xml")
  .then(function(response) {
    return response.text();
  })
  .then(function(data) {
    var xml = new DOMParser().parseFromString(data, "text/xml");
    var list = xml.getElementsByTagName("employee");

    for (var i = 0; i < list.length; i++) {
      var emp = {};
      emp.id = list[i].getElementsByTagName("id")[0].textContent;
      emp.name = list[i].getElementsByTagName("name")[0].textContent;
      emp.department = list[i].getElementsByTagName("department")[0].textContent;
      emp.salary = Number(list[i].getElementsByTagName("salary")[0].textContent);
      emp.experience = Number(list[i].getElementsByTagName("experience")[0].textContent);
      employees.push(emp);
    }

    display(employees);
  });

function display(list) {
  var rows = "";

  for (var i = 0; i < list.length; i++) {
    rows = rows + "<tr>";
    rows = rows + "<td>" + list[i].id + "</td>";
    rows = rows + "<td>" + list[i].name + "</td>";
    rows = rows + "<td>" + list[i].department + "</td>";
    rows = rows + "<td>" + list[i].salary + "</td>";
    rows = rows + "<td>" + list[i].experience + "</td>";
    rows = rows + "</tr>";
  }

  document.getElementById("tableBody").innerHTML = rows;
}

function showAll() {
  display(employees);
}

function sortBySalary() {
  var sorted = employees.slice();

  sorted.sort(function(a, b) {
    return b.salary - a.salary;
  });

  display(sorted);
}

function filterExperience() {
  var filtered = [];

  for (var i = 0; i < employees.length; i++) {
    if (employees[i].experience > 5) {
      filtered.push(employees[i]);
    }
  }

  display(filtered);
}
</script>
</body>
</html>
```

---

## Q6. XML Movie Records

### Description

This page reads movie records from XML, filters by genre, and highlights highly rated movies.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Movies</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container" style="width:700px">
  <h2>Movie Records</h2>

  <select id="genre" onchange="showMovies()">
    <option value="">All Genres</option>
    <option>Action</option>
    <option>Sci-Fi</option>
    <option>Comedy</option>
    <option>Thriller</option>
    <option>Drama</option>
  </select>

  <table>
    <thead>
      <tr>
        <th>Title</th>
        <th>Genre</th>
        <th>Year</th>
        <th>Rating</th>
        <th>Language</th>
      </tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<script>
var movies = [];

fetch("movies.xml")
  .then(function(response) {
    return response.text();
  })
  .then(function(data) {
    var xml = new DOMParser().parseFromString(data, "text/xml");
    var list = xml.getElementsByTagName("movie");

    for (var i = 0; i < list.length; i++) {
      var movie = {};
      movie.title = list[i].getElementsByTagName("title")[0].textContent;
      movie.genre = list[i].getElementsByTagName("genre")[0].textContent;
      movie.year = list[i].getElementsByTagName("year")[0].textContent;
      movie.rating = Number(list[i].getElementsByTagName("rating")[0].textContent);
      movie.language = list[i].getElementsByTagName("language")[0].textContent;
      movies.push(movie);
    }

    showMovies();
  });

function showMovies() {
  var selectedGenre = document.getElementById("genre").value;
  var rows = "";

  for (var i = 0; i < movies.length; i++) {
    if (selectedGenre == "" || movies[i].genre == selectedGenre) {
      if (movies[i].rating >= 8) {
        rows = rows + "<tr class='highlight'>";
      } else {
        rows = rows + "<tr>";
      }

      rows = rows + "<td>" + movies[i].title + "</td>";
      rows = rows + "<td>" + movies[i].genre + "</td>";
      rows = rows + "<td>" + movies[i].year + "</td>";
      rows = rows + "<td>" + movies[i].rating + "</td>";
      rows = rows + "<td>" + movies[i].language + "</td>";
      rows = rows + "</tr>";
    }
  }

  document.getElementById("tableBody").innerHTML = rows;
}
</script>
</body>
</html>
```

---

## Q7. University Admission Eligibility System

### Description

The page validates marks, calculates total and percentage, and shows a simple eligibility preview before submitting to `AdmissionServlet`.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Admission Eligibility</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Admission Eligibility</h2>

  <form action="AdmissionServlet" method="post" onsubmit="return validateForm()">
    <label>Name</label>
    <input type="text" id="name" name="name">

    <label>Physics</label>
    <input type="number" id="phy" name="phy" oninput="calculatePreview()">

    <label>Chemistry</label>
    <input type="number" id="chem" name="chem" oninput="calculatePreview()">

    <label>Mathematics</label>
    <input type="number" id="math" name="math" oninput="calculatePreview()">

    <label>Entrance Score</label>
    <input type="number" id="entrance" name="entrance" oninput="calculatePreview()">

    <p id="preview"></p>

    <button type="submit">Check Eligibility</button>
  </form>
</div>

<script>
function getNumber(id) {
  var value = document.getElementById(id).value;

  if (value == "") {
    return 0;
  }

  return Number(value);
}

function calculatePreview() {
  var phy = getNumber("phy");
  var chem = getNumber("chem");
  var math = getNumber("math");
  var entrance = getNumber("entrance");

  var total = phy + chem + math;
  var percentage = total / 300 * 100;
  var result = "Not Eligible";

  if (percentage >= 70 && entrance >= 60) {
    result = "Eligible";
  }

  document.getElementById("preview").innerHTML =
    "Total: " + total + "<br>" +
    "Percentage: " + percentage.toFixed(2) + "%<br>" +
    "Preview: " + result;
}

function checkMark(id) {
  var value = Number(document.getElementById(id).value);

  if (value < 0 || value > 100) {
    return false;
  }

  return true;
}

function validateForm() {
  if (document.getElementById("name").value == "") {
    alert("Enter name");
    return false;
  }

  if (document.getElementById("phy").value == "" ||
      document.getElementById("chem").value == "" ||
      document.getElementById("math").value == "" ||
      document.getElementById("entrance").value == "") {
    alert("Enter all marks");
    return false;
  }

  if (!checkMark("phy") || !checkMark("chem") || !checkMark("math") || !checkMark("entrance")) {
    alert("Marks must be between 0 and 100");
    return false;
  }

  return true;
}
</script>
</body>
</html>
```

---

## Q8. XML Product Inventory

### Description

This page reads product data from XML, displays it in a table, filters by category, and highlights low-stock products.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Product Inventory</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container" style="width:700px">
  <h2>Product Inventory</h2>

  <select id="category" onchange="showProducts()">
    <option value="">All Categories</option>
    <option>Electronics</option>
    <option>Furniture</option>
    <option>Stationery</option>
  </select>

  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Category</th>
        <th>Price</th>
        <th>Stock</th>
      </tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<script>
var products = [];

fetch("products.xml")
  .then(function(response) {
    return response.text();
  })
  .then(function(data) {
    var xml = new DOMParser().parseFromString(data, "text/xml");
    var list = xml.getElementsByTagName("product");

    for (var i = 0; i < list.length; i++) {
      var product = {};
      product.id = list[i].getElementsByTagName("id")[0].textContent;
      product.name = list[i].getElementsByTagName("name")[0].textContent;
      product.category = list[i].getElementsByTagName("category")[0].textContent;
      product.price = list[i].getElementsByTagName("price")[0].textContent;
      product.stock = Number(list[i].getElementsByTagName("stock")[0].textContent);
      products.push(product);
    }

    showProducts();
  });

function showProducts() {
  var selectedCategory = document.getElementById("category").value;
  var rows = "";

  for (var i = 0; i < products.length; i++) {
    if (selectedCategory == "" || products[i].category == selectedCategory) {
      if (products[i].stock < 5) {
        rows = rows + "<tr class='low-stock'>";
      } else {
        rows = rows + "<tr>";
      }

      rows = rows + "<td>" + products[i].id + "</td>";
      rows = rows + "<td>" + products[i].name + "</td>";
      rows = rows + "<td>" + products[i].category + "</td>";
      rows = rows + "<td>" + products[i].price + "</td>";
      rows = rows + "<td>" + products[i].stock + "</td>";
      rows = rows + "</tr>";
    }
  }

  document.getElementById("tableBody").innerHTML = rows;
}
</script>
</body>
</html>
```

---

## Q9. XML University Events

### Description

This page loads event details from XML, sorts them by date, and lets users search by department.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>University Events</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container" style="width:720px">
  <h2>University Events</h2>

  <input type="text" id="search" placeholder="Search department" onkeyup="showEvents()">

  <table>
    <thead>
      <tr>
        <th>Event</th>
        <th>Department</th>
        <th>Date</th>
        <th>Venue</th>
        <th>Organizer</th>
      </tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<script>
var events = [];

fetch("events.xml")
  .then(function(response) {
    return response.text();
  })
  .then(function(data) {
    var xml = new DOMParser().parseFromString(data, "text/xml");
    var list = xml.getElementsByTagName("event");

    for (var i = 0; i < list.length; i++) {
      var event = {};
      event.name = list[i].getElementsByTagName("name")[0].textContent;
      event.department = list[i].getElementsByTagName("department")[0].textContent;
      event.date = list[i].getElementsByTagName("date")[0].textContent;
      event.venue = list[i].getElementsByTagName("venue")[0].textContent;
      event.organizer = list[i].getElementsByTagName("organizer")[0].textContent;
      events.push(event);
    }

    events.sort(function(a, b) {
      return new Date(a.date) - new Date(b.date);
    });

    showEvents();
  });

function showEvents() {
  var searchText = document.getElementById("search").value.toLowerCase();
  var rows = "";

  for (var i = 0; i < events.length; i++) {
    var department = events[i].department.toLowerCase();

    if (department.indexOf(searchText) != -1) {
      rows = rows + "<tr>";
      rows = rows + "<td>" + events[i].name + "</td>";
      rows = rows + "<td>" + events[i].department + "</td>";
      rows = rows + "<td>" + events[i].date + "</td>";
      rows = rows + "<td>" + events[i].venue + "</td>";
      rows = rows + "<td>" + events[i].organizer + "</td>";
      rows = rows + "</tr>";
    }
  }

  document.getElementById("tableBody").innerHTML = rows;
}
</script>
</body>
</html>
```

---

## Q10. Currency Converter Webpage

### Description

This form simply validates the amount and sends it to `CurrencyServlet`.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Currency Converter</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Currency Converter</h2>

  <form action="CurrencyServlet" method="post" onsubmit="return validateAmount()">
    <label>Amount</label>
    <input type="number" id="amount" name="amount" step="0.01">

    <label>From Currency</label>
    <select name="from">
      <option>INR</option>
      <option>USD</option>
      <option>EUR</option>
      <option>GBP</option>
      <option>JPY</option>
    </select>

    <label>To Currency</label>
    <select name="to">
      <option>USD</option>
      <option>INR</option>
      <option>EUR</option>
      <option>GBP</option>
      <option>JPY</option>
    </select>

    <button type="submit">Convert</button>
  </form>
</div>

<script>
function validateAmount() {
  var amount = Number(document.getElementById("amount").value);

  if (amount <= 0) {
    alert("Enter a valid positive amount");
    return false;
  }

  return true;
}
</script>
</body>
</html>
```

---

## Q11. Payroll Processing Page

### Description

This form validates salary inputs and sends them to `PayrollServlet`. The Servlet handles the gross salary calculation.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Payroll</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Payroll Processing</h2>

  <form action="PayrollServlet" method="post" onsubmit="return validatePayroll()">
    <label>Employee Name</label>
    <input type="text" id="ename" name="ename">

    <label>Basic Salary</label>
    <input type="number" id="basic" name="basic">

    <label>HRA Percentage</label>
    <input type="number" id="hra" name="hra">

    <label>Bonus Amount</label>
    <input type="number" id="bonus" name="bonus">

    <button type="submit">Calculate Payroll</button>
  </form>
</div>

<script>
function validatePayroll() {
  var ename = document.getElementById("ename").value;
  var basic = Number(document.getElementById("basic").value);
  var hra = document.getElementById("hra").value;
  var bonus = document.getElementById("bonus").value;

  if (ename == "" || basic == "" || hra == "" || bonus == "") {
    alert("Please fill all fields");
    return false;
  }

  if (basic <= 0) {
    alert("Basic salary must be positive");
    return false;
  }

  return true;
}
</script>
</body>
</html>
```

---

## Q12. Dynamic Shopping Cart System

### Description

This page calculates product subtotals, grand total, discount, and final payable amount using simple JavaScript.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Shopping Cart</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Shopping Cart</h2>

  <p>Laptop - Rs.45000 <input type="number" id="q0" value="0" min="0" oninput="calculateCart()"> <span id="s0">Rs.0</span></p>
  <p>Phone - Rs.15000 <input type="number" id="q1" value="0" min="0" oninput="calculateCart()"> <span id="s1">Rs.0</span></p>
  <p>Headphones - Rs.2000 <input type="number" id="q2" value="0" min="0" oninput="calculateCart()"> <span id="s2">Rs.0</span></p>
  <p>Keyboard - Rs.1200 <input type="number" id="q3" value="0" min="0" oninput="calculateCart()"> <span id="s3">Rs.0</span></p>
  <p>Mouse - Rs.800 <input type="number" id="q4" value="0" min="0" oninput="calculateCart()"> <span id="s4">Rs.0</span></p>

  <hr>
  <p>Grand Total: <b id="grand">Rs.0</b></p>
  <p>Discount: <b id="discount">Rs.0</b></p>
  <p>Payable: <b id="payable">Rs.0</b></p>
</div>

<script>
var prices = [45000, 15000, 2000, 1200, 800];

function calculateCart() {
  var total = 0;

  for (var i = 0; i < prices.length; i++) {
    var quantity = Number(document.getElementById("q" + i).value);
    var subtotal = quantity * prices[i];
    total = total + subtotal;
    document.getElementById("s" + i).innerHTML = "Rs." + subtotal;
  }

  var discount = 0;
  if (total > 2000) {
    discount = total * 10 / 100;
  }

  var payable = total - discount;

  document.getElementById("grand").innerHTML = "Rs." + total;
  document.getElementById("discount").innerHTML = "Rs." + discount;
  document.getElementById("payable").innerHTML = "Rs." + payable;
}
</script>
</body>
</html>
```

---

## Q13. Task Management Dashboard

### Description

This dashboard lets the user add tasks, mark them complete, filter by priority, and view completed and pending counts.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Task Manager</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Task Manager</h2>

  <input type="text" id="taskText" placeholder="Enter task">
  <select id="priority">
    <option value="low">Low</option>
    <option value="medium">Medium</option>
    <option value="high">High</option>
  </select>
  <button onclick="addTask()">Add Task</button>

  <br><br>
  <button onclick="setFilter('all')">All</button>
  <button onclick="setFilter('low')">Low</button>
  <button onclick="setFilter('medium')">Medium</button>
  <button onclick="setFilter('high')">High</button>

  <p>Completed: <b id="completed">0</b></p>
  <p>Pending: <b id="pending">0</b></p>

  <div id="taskList"></div>
</div>

<script>
var tasks = [];
var currentFilter = "all";

function addTask() {
  var text = document.getElementById("taskText").value;
  var priority = document.getElementById("priority").value;

  if (text == "") {
    alert("Enter a task");
    return;
  }

  var task = {};
  task.text = text;
  task.priority = priority;
  task.done = false;

  tasks.push(task);
  document.getElementById("taskText").value = "";
  showTasks();
}

function markDone(index) {
  tasks[index].done = !tasks[index].done;
  showTasks();
}

function setFilter(priority) {
  currentFilter = priority;
  showTasks();
}

function showTasks() {
  var html = "";
  var completed = 0;
  var pending = 0;

  for (var i = 0; i < tasks.length; i++) {
    if (tasks[i].done == true) {
      completed++;
    } else {
      pending++;
    }

    if (currentFilter == "all" || tasks[i].priority == currentFilter) {
      html = html + "<p>";
      html = html + "<input type='checkbox' onclick='markDone(" + i + ")'";
      if (tasks[i].done == true) {
        html = html + " checked";
      }
      html = html + "> ";
      html = html + tasks[i].text + " - " + tasks[i].priority;
      html = html + "</p>";
    }
  }

  document.getElementById("taskList").innerHTML = html;
  document.getElementById("completed").innerHTML = completed;
  document.getElementById("pending").innerHTML = pending;
}
</script>
</body>
</html>
```

---

## Q14. Real-Time Character Counter Tool

### Description

This tool counts characters, words, and sentences. If characters are more than 200, the character count becomes red.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Character Counter</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Character Counter</h2>

  <textarea id="text" onkeyup="countText()" placeholder="Type here"></textarea>

  <p>Characters: <b id="characters">0</b></p>
  <p>Words: <b id="words">0</b></p>
  <p>Sentences: <b id="sentences">0</b></p>
</div>

<script>
function countText() {
  var text = document.getElementById("text").value;

  var characterCount = text.length;
  var wordCount = 0;
  var sentenceCount = 0;

  if (text.trim() != "") {
    wordCount = text.trim().split(" ").length;
  }

  for (var i = 0; i < text.length; i++) {
    if (text[i] == "." || text[i] == "!" || text[i] == "?") {
      sentenceCount++;
    }
  }

  document.getElementById("characters").innerHTML = characterCount;
  document.getElementById("words").innerHTML = wordCount;
  document.getElementById("sentences").innerHTML = sentenceCount;

  if (characterCount > 200) {
    document.getElementById("characters").style.color = "red";
  } else {
    document.getElementById("characters").style.color = "black";
  }
}
</script>
</body>
</html>
```

---

## Q15. Countdown Event Tracker

### Description

This page starts a countdown for the entered event date and displays days, hours, minutes, and seconds.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Countdown</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Countdown Event Tracker</h2>

  <label>Event Name</label>
  <input type="text" id="eventName">

  <label>Event Date and Time</label>
  <input type="datetime-local" id="eventDate">

  <button onclick="startCountdown()">Start</button>

  <h3 id="title"></h3>
  <p id="timer"></p>
</div>

<script>
var timer;

function startCountdown() {
  var name = document.getElementById("eventName").value;
  var date = document.getElementById("eventDate").value;

  if (name == "" || date == "") {
    alert("Enter event name and date");
    return;
  }

  document.getElementById("title").innerHTML = name;

  clearInterval(timer);

  timer = setInterval(function() {
    var target = new Date(date).getTime();
    var now = new Date().getTime();
    var difference = target - now;

    if (difference <= 0) {
      clearInterval(timer);
      document.getElementById("timer").innerHTML = "Event Started";
      return;
    }

    var days = Math.floor(difference / (1000 * 60 * 60 * 24));
    var hours = Math.floor((difference / (1000 * 60 * 60)) % 24);
    var minutes = Math.floor((difference / (1000 * 60)) % 60);
    var seconds = Math.floor((difference / 1000) % 60);

    document.getElementById("timer").innerHTML =
      days + " days, " + hours + " hours, " +
      minutes + " minutes, " + seconds + " seconds";
  }, 1000);
}
</script>
</body>
</html>
```

---

## Q16. Number Statistics Table Generator

### Description

This page creates a table from 1 to `N`. It displays number, square, cube, and even/odd status.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Number Statistics</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Number Statistics Table</h2>

  <label>Enter Maximum Number</label>
  <input type="number" id="number">
  <button onclick="createTable()">Generate</button>

  <table>
    <thead>
      <tr>
        <th>Number</th>
        <th>Square</th>
        <th>Cube</th>
        <th>Even/Odd</th>
      </tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<script>
function createTable() {
  var n = Number(document.getElementById("number").value);
  var rows = "";

  if (n <= 0) {
    alert("Enter a positive number");
    return;
  }

  for (var i = 1; i <= n; i++) {
    if (i % 2 == 0) {
      rows = rows + "<tr class='even-row'>";
    } else {
      rows = rows + "<tr>";
    }

    rows = rows + "<td>" + i + "</td>";
    rows = rows + "<td>" + (i * i) + "</td>";
    rows = rows + "<td>" + (i * i * i) + "</td>";

    if (i % 2 == 0) {
      rows = rows + "<td>Even</td>";
    } else {
      rows = rows + "<td>Odd</td>";
    }

    rows = rows + "</tr>";
  }

  document.getElementById("tableBody").innerHTML = rows;
}
</script>
</body>
</html>
```

---

## Q17. XML Digital Library

### Description

This page reads books from XML, filters by genre, and sorts by year or rating.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Digital Library</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container" style="width:720px">
  <h2>Digital Library</h2>

  <select id="genre" onchange="showBooks()">
    <option value="">All Genres</option>
    <option>Technology</option>
    <option>Fiction</option>
    <option>Non-Fiction</option>
    <option>Self-Help</option>
  </select>

  <button onclick="sortYear()">Sort by Year</button>
  <button onclick="sortRating()">Sort by Rating</button>

  <table>
    <thead>
      <tr>
        <th>Title</th>
        <th>Author</th>
        <th>Genre</th>
        <th>Year</th>
        <th>Rating</th>
      </tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<script>
var books = [];

fetch("books.xml")
  .then(function(response) {
    return response.text();
  })
  .then(function(data) {
    var xml = new DOMParser().parseFromString(data, "text/xml");
    var list = xml.getElementsByTagName("book");

    for (var i = 0; i < list.length; i++) {
      var book = {};
      book.title = list[i].getElementsByTagName("title")[0].textContent;
      book.author = list[i].getElementsByTagName("author")[0].textContent;
      book.genre = list[i].getElementsByTagName("genre")[0].textContent;
      book.year = Number(list[i].getElementsByTagName("year")[0].textContent);
      book.rating = Number(list[i].getElementsByTagName("rating")[0].textContent);
      books.push(book);
    }

    showBooks();
  });

function showBooks() {
  var selectedGenre = document.getElementById("genre").value;
  var rows = "";

  for (var i = 0; i < books.length; i++) {
    if (selectedGenre == "" || books[i].genre == selectedGenre) {
      rows = rows + "<tr>";
      rows = rows + "<td>" + books[i].title + "</td>";
      rows = rows + "<td>" + books[i].author + "</td>";
      rows = rows + "<td>" + books[i].genre + "</td>";
      rows = rows + "<td>" + books[i].year + "</td>";
      rows = rows + "<td>" + books[i].rating + "</td>";
      rows = rows + "</tr>";
    }
  }

  document.getElementById("tableBody").innerHTML = rows;
}

function sortYear() {
  books.sort(function(a, b) {
    return b.year - a.year;
  });
  showBooks();
}

function sortRating() {
  books.sort(function(a, b) {
    return b.rating - a.rating;
  });
  showBooks();
}
</script>
</body>
</html>
```

---

## Q18. Responsive Blog Layout With Dark Mode

### Description

This blog page has header, navigation, blog posts, sidebar, footer, and a dark mode button. The dark mode choice is saved in `localStorage`.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Blog</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<header>
  <h1>My Blog</h1>
  <button onclick="toggleDarkMode()">Dark Mode</button>
</header>

<nav>
  <a href="#">Home</a>
  <a href="#">Technology</a>
  <a href="#">Science</a>
  <a href="#">Health</a>
</nav>

<div class="page">
  <main class="posts">
    <article class="post">
      <h2>Introduction to Web Technology</h2>
      <p>HTML, CSS, JavaScript, Servlets, JSP, and XML are important parts of web development.</p>
    </article>

    <article class="post">
      <h2>Understanding XML</h2>
      <p>XML stores data in a structured and readable format.</p>
    </article>

    <article class="post">
      <h2>CSS Flexbox and Grid</h2>
      <p>Flexbox and Grid help create responsive layouts.</p>
    </article>
  </main>

  <aside class="sidebar">
    <h3>Recent Posts</h3>
    <ul>
      <li>Getting Started with Java</li>
      <li>Responsive Design Tips</li>
      <li>HTTP Methods</li>
      <li>Intro to Databases</li>
    </ul>
  </aside>
</div>

<footer>
  <p>Copyright 2025 My Blog</p>
</footer>

<script>
window.onload = function() {
  var savedMode = localStorage.getItem("darkMode");

  if (savedMode == "yes") {
    document.body.classList.add("dark");
  }
};

function toggleDarkMode() {
  document.body.classList.toggle("dark");

  if (document.body.classList.contains("dark")) {
    localStorage.setItem("darkMode", "yes");
  } else {
    localStorage.setItem("darkMode", "no");
  }
}
</script>
</body>
</html>
```

---

## Q19. University Seminar Page With Modal Popup

### Description

This page displays seminar information. Clicking a speaker card opens a simple popup with speaker details.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>University Seminar</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="banner">
  <h1>National Seminar on Emerging Technologies 2025</h1>
  <p>Department of Computer Science and Engineering</p>
</div>

<div class="section">
  <h2>Speakers</h2>

  <div class="cards">
    <div class="card" onclick="showSpeaker('Dr. Ramesh Iyer', 'AI Researcher', 'Expert in Artificial Intelligence and Machine Learning.')">
      <h4>Dr. Ramesh Iyer</h4>
      <p>AI Researcher</p>
    </div>

    <div class="card" onclick="showSpeaker('Prof. Anita Rao', 'Cloud Expert', 'Researcher in Cloud Computing and Distributed Systems.')">
      <h4>Prof. Anita Rao</h4>
      <p>Cloud Expert</p>
    </div>

    <div class="card" onclick="showSpeaker('Dr. Kiran Shah', 'Blockchain Specialist', 'Specialist in blockchain applications and security.')">
      <h4>Dr. Kiran Shah</h4>
      <p>Blockchain Specialist</p>
    </div>
  </div>
</div>

<div class="section">
  <h2>Schedule</h2>
  <table>
    <tr><th>Time</th><th>Session</th><th>Speaker</th></tr>
    <tr><td>09:00 AM</td><td>Inauguration</td><td>Principal</td></tr>
    <tr><td>10:00 AM</td><td>AI in Healthcare</td><td>Dr. Ramesh Iyer</td></tr>
    <tr><td>11:30 AM</td><td>Cloud Architecture</td><td>Prof. Anita Rao</td></tr>
    <tr><td>02:00 PM</td><td>Blockchain Basics</td><td>Dr. Kiran Shah</td></tr>
  </table>
</div>

<button class="register-btn" onclick="alert('Registration Successful')">Register Now</button>

<div id="popup" class="modal-overlay">
  <div class="modal">
    <button onclick="closePopup()">Close</button>
    <h3 id="speakerName"></h3>
    <p id="speakerRole"></p>
    <p id="speakerBio"></p>
  </div>
</div>

<script>
function showSpeaker(name, role, bio) {
  document.getElementById("speakerName").innerHTML = name;
  document.getElementById("speakerRole").innerHTML = role;
  document.getElementById("speakerBio").innerHTML = bio;
  document.getElementById("popup").style.display = "flex";
}

function closePopup() {
  document.getElementById("popup").style.display = "none";
}
</script>
</body>
</html>
```

---

## Q20. News Portal With Category Filtering

### Description

This page has article cards. JavaScript shows or hides cards depending on the selected category.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>News Portal</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<nav>
  <h1>Daily News</h1>
  <button onclick="filterNews('all')">All</button>
  <button onclick="filterNews('Sports')">Sports</button>
  <button onclick="filterNews('Technology')">Technology</button>
  <button onclick="filterNews('Politics')">Politics</button>
</nav>

<div class="featured">
  <span>Featured</span>
  <h2>AI Revolutionizes Global Economies</h2>
  <p>Artificial Intelligence continues to transform industries and daily life.</p>
</div>

<div class="page">
  <h3>Trending Stories</h3>

  <div class="cards">
    <div class="card" data-category="Sports">
      <h4>India Wins T20 Match</h4>
      <p>A thrilling finish gives India a memorable win.</p>
    </div>

    <div class="card" data-category="Technology">
      <h4>New Chip Launched</h4>
      <p>A new processor promises faster computing.</p>
    </div>

    <div class="card" data-category="Politics">
      <h4>Climate Summit Begins</h4>
      <p>World leaders meet to discuss climate goals.</p>
    </div>

    <div class="card" data-category="Sports">
      <h4>Olympics Venue Ready</h4>
      <p>Preparation for the Olympics is underway.</p>
    </div>
  </div>
</div>

<script>
function filterNews(category) {
  var cards = document.getElementsByClassName("card");

  for (var i = 0; i < cards.length; i++) {
    var cardCategory = cards[i].getAttribute("data-category");

    if (category == "all" || cardCategory == category) {
      cards[i].style.display = "block";
    } else {
      cards[i].style.display = "none";
    }
  }
}
</script>
</body>
</html>
```

---

## Q21. Two-Column Signup Page With Validation

### Description

This signup form checks name, email, password strength, confirm password, and phone number. Messages are displayed below each field.

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>Signup</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="wrapper">
  <div class="banner">
    <h2>Welcome</h2>
    <p>Create your account and join our student platform.</p>
  </div>

  <div class="form-side">
    <h2>Create Account</h2>

    <form onsubmit="return submitForm()">
      <label>Name</label>
      <input type="text" id="name" onkeyup="checkName()">
      <p id="nameMsg"></p>

      <label>Email</label>
      <input type="email" id="email" onkeyup="checkEmail()">
      <p id="emailMsg"></p>

      <label>Password</label>
      <input type="password" id="password" onkeyup="checkPassword()">
      <p id="passwordMsg"></p>

      <label>Confirm Password</label>
      <input type="password" id="confirmPassword" onkeyup="checkConfirmPassword()">
      <p id="confirmMsg"></p>

      <label>Phone Number</label>
      <input type="text" id="phone" onkeyup="checkPhone()">
      <p id="phoneMsg"></p>

      <button type="submit">Sign Up</button>
    </form>
  </div>
</div>

<script>
function showMessage(id, message, color) {
  document.getElementById(id).innerHTML = message;
  document.getElementById(id).style.color = color;
}

function checkName() {
  var name = document.getElementById("name").value;

  if (name.length < 2) {
    showMessage("nameMsg", "Name is too short", "red");
    return false;
  }

  showMessage("nameMsg", "Valid name", "green");
  return true;
}

function checkEmail() {
  var email = document.getElementById("email").value;
  var pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

  if (pattern.test(email) == false) {
    showMessage("emailMsg", "Invalid email", "red");
    return false;
  }

  showMessage("emailMsg", "Valid email", "green");
  return true;
}

function checkPassword() {
  var password = document.getElementById("password").value;
  var strength = 0;

  if (password.length >= 8) {
    strength++;
  }
  if (/[A-Z]/.test(password)) {
    strength++;
  }
  if (/[0-9]/.test(password)) {
    strength++;
  }

  if (strength == 0 || strength == 1) {
    showMessage("passwordMsg", "Weak password", "red");
    return false;
  }

  if (strength == 2) {
    showMessage("passwordMsg", "Medium password", "orange");
    return false;
  }

  showMessage("passwordMsg", "Strong password", "green");
  return true;
}

function checkConfirmPassword() {
  var password = document.getElementById("password").value;
  var confirmPassword = document.getElementById("confirmPassword").value;

  if (password != confirmPassword || confirmPassword == "") {
    showMessage("confirmMsg", "Passwords do not match", "red");
    return false;
  }

  showMessage("confirmMsg", "Passwords match", "green");
  return true;
}

function checkPhone() {
  var phone = document.getElementById("phone").value;

  if (phone.length != 10 || isNaN(phone)) {
    showMessage("phoneMsg", "Phone must contain exactly 10 digits", "red");
    return false;
  }

  showMessage("phoneMsg", "Valid phone number", "green");
  return true;
}

function submitForm() {
  var ok1 = checkName();
  var ok2 = checkEmail();
  var ok3 = checkPassword();
  var ok4 = checkConfirmPassword();
  var ok5 = checkPhone();

  if (ok1 && ok2 && ok3 && ok4 && ok5) {
    alert("Account created successfully");
  } else {
    alert("Please fix the errors");
  }

  return false;
}
</script>
</body>
</html>
```
