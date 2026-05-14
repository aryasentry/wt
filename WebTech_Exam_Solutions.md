# Web Technology End-Semester Exam - Sample Set III CSE B

Complete, neatly arranged answers for all 21 questions. Each question includes a short description, the required files, and working sample code.

## Common CSS Used In Many Questions

Use this as `style.css` wherever a question says "common style" or does not need a special layout.

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: Arial, sans-serif;
  background: #f0f2f5;
  display: flex;
  justify-content: center;
  padding: 30px;
  min-height: 100vh;
}
.container {
  background: #fff;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.15);
  width: 520px;
}
h2 { color: #2c3e50; text-align: center; margin-bottom: 20px; }
h3 { color: #34495e; margin-bottom: 12px; }
label { font-size: 13px; color: #555; display: block; margin-bottom: 3px; }
input, select, textarea {
  width: 100%;
  padding: 8px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}
button {
  padding: 9px 18px;
  background: #2980b9;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin: 3px;
}
button:hover { background: #1f6aa5; }
table { width: 100%; border-collapse: collapse; margin-top: 10px; }
th { background: #2980b9; color: white; padding: 9px; text-align: left; }
td { padding: 9px; border: 1px solid #ddd; }
tr:nth-child(even) { background: #f9f9f9; }
```

## Q1. Multi-Step Student Registration System

### Description

This solution creates a three-step registration form. JavaScript validates each step before moving ahead, stores values in a temporary object, and submits the final data to a Servlet. The Servlet forwards the submitted details to a JSP result page.

### Files

- `style.css`
- `index.html`
- `RegisterServlet.java`
- `result.jsp`
- `web.xml`

### `style.css`

```css
/* Add this below the common CSS */
.steps { display: flex; justify-content: space-between; margin-bottom: 20px; }
.dot {
  width: 32px; height: 32px; border-radius: 50%;
  background: #ccc; color: white;
  display: flex; align-items: center; justify-content: center;
  font-weight: bold;
}
.dot.active { background: #2980b9; }
.form-step { display: none; }
.form-step.active { display: block; }
.btn-row { display: flex; gap: 8px; margin-top: 8px; }
.btn-back { background: #7f8c8d; }
label.inline { display: flex; align-items: center; gap: 8px; }
label.inline input { width: auto; margin: 0; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Student Registration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Student Registration</h2>
  <div class="steps">
    <div class="dot active" id="d1">1</div>
    <div class="dot" id="d2">2</div>
    <div class="dot" id="d3">3</div>
  </div>

  <form action="RegisterServlet" method="post" onsubmit="return finalCheck()">
    <div class="form-step active" id="fs1">
      <h3>Step 1 - Personal Details</h3>
      <label>Name</label><input type="text" id="name" name="name">
      <label>Email</label><input type="email" id="email" name="email">
      <label>Phone</label><input type="text" id="phone" name="phone">
      <button type="button" onclick="goNext(1)">Next</button>
    </div>

    <div class="form-step" id="fs2">
      <h3>Step 2 - Academic Details</h3>
      <label>Department</label><input type="text" id="dept" name="dept">
      <label>Year</label>
      <select id="year" name="year">
        <option value="">Select Year</option>
        <option>1st Year</option><option>2nd Year</option>
        <option>3rd Year</option><option>4th Year</option>
      </select>
      <label>GPA</label><input type="number" id="gpa" name="gpa" min="0" max="10" step="0.1">
      <button type="button" class="btn-back" onclick="showStep(1)">Back</button>
      <button type="button" onclick="goNext(2)">Next</button>
    </div>

    <div class="form-step" id="fs3">
      <h3>Step 3 - Course Preferences</h3>
      <label class="inline"><input type="checkbox" name="courses" value="Web Technology"> Web Technology</label>
      <label class="inline"><input type="checkbox" name="courses" value="DBMS"> DBMS</label>
      <label class="inline"><input type="checkbox" name="courses" value="AI"> Artificial Intelligence</label>
      <label class="inline"><input type="checkbox" name="courses" value="Computer Networks"> Computer Networks</label>
      <button type="button" class="btn-back" onclick="showStep(2)">Back</button>
      <button type="submit">Submit</button>
    </div>
  </form>
</div>

<script>
  var student = {};
  function val(id) { return document.getElementById(id).value.trim(); }

  function goNext(step) {
    if (step === 1) {
      if (!val('name') || !val('email') || !val('phone')) {
        alert('Fill all personal details'); return;
      }
      if (!/^\d{10}$/.test(val('phone'))) {
        alert('Phone must contain exactly 10 digits'); return;
      }
      student.name = val('name');
      student.email = val('email');
      student.phone = val('phone');
    }

    if (step === 2) {
      if (!val('dept') || !val('year') || !val('gpa')) {
        alert('Fill all academic details'); return;
      }
      student.dept = val('dept');
      student.year = val('year');
      student.gpa = val('gpa');
    }
    showStep(step + 1);
  }

  function showStep(n) {
    document.querySelectorAll('.form-step').forEach(function(s) { s.classList.remove('active'); });
    document.querySelectorAll('.dot').forEach(function(d) { d.classList.remove('active'); });
    document.getElementById('fs' + n).classList.add('active');
    document.getElementById('d' + n).classList.add('active');
  }

  function finalCheck() {
    var checked = document.querySelectorAll('input[name="courses"]:checked');
    if (checked.length === 0) { alert('Select at least one course'); return false; }
    student.courses = Array.from(checked).map(function(c) { return c.value; });
    console.log(student);
    return true;
  }
</script>
</body>
</html>
```

### `RegisterServlet.java`

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class RegisterServlet extends HttpServlet {
    protected void doPost(HttpServletRequest req, HttpServletResponse res)
            throws ServletException, IOException {
        req.setAttribute("name", req.getParameter("name"));
        req.setAttribute("email", req.getParameter("email"));
        req.setAttribute("phone", req.getParameter("phone"));
        req.setAttribute("dept", req.getParameter("dept"));
        req.setAttribute("year", req.getParameter("year"));
        req.setAttribute("gpa", req.getParameter("gpa"));

        String[] courses = req.getParameterValues("courses");
        req.setAttribute("courses", courses == null ? "None" : String.join(", ", courses));
        req.getRequestDispatcher("result.jsp").forward(req, res);
    }
}
```

### `result.jsp`

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<!DOCTYPE html>
<html>
<head><title>Registration Result</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Registration Successful</h2>
  <table>
    <tr><th>Field</th><th>Value</th></tr>
    <tr><td>Name</td><td>${name}</td></tr>
    <tr><td>Email</td><td>${email}</td></tr>
    <tr><td>Phone</td><td>${phone}</td></tr>
    <tr><td>Department</td><td>${dept}</td></tr>
    <tr><td>Year</td><td>${year}</td></tr>
    <tr><td>GPA</td><td>${gpa}</td></tr>
    <tr><td>Courses</td><td>${courses}</td></tr>
  </table>
</div>
</body>
</html>
```

### `web.xml`

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">
  <servlet>
    <servlet-name>RegisterServlet</servlet-name>
    <servlet-class>RegisterServlet</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>RegisterServlet</servlet-name>
    <url-pattern>/RegisterServlet</url-pattern>
  </servlet-mapping>
</web-app>
```

## Q2. Online Food Ordering Interface

### Description

This webpage displays six food items with quantity inputs. JavaScript calculates subtotal and delivery charges dynamically. The order is submitted to a Servlet, which prepares an order summary and forwards it to JSP.

### Files

- `style.css`
- `index.html`
- `OrderServlet.java`
- `result.jsp`
- `web.xml`

### `style.css`

```css
/* Add this below the common CSS */
.menu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.item { border: 1px solid #ddd; border-radius: 6px; padding: 12px; }
.item h4 { color: #2c3e50; margin-bottom: 6px; }
.item span { color: #e74c3c; font-weight: bold; }
.item input { width: 70px; margin-top: 6px; }
#summary { background: #eaf4fd; padding: 12px; border-radius: 6px; margin-top: 12px; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Food Order</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h2>Food Order</h2>
  <form action="OrderServlet" method="post" onsubmit="return prepareOrder()">
    <div class="menu-grid" id="menu"></div>
    <div id="summary">
      <p>Subtotal: <b id="sub">Rs.0</b></p>
      <p>Delivery: <b id="del">Rs.0</b></p>
      <p>Grand Total: <b id="grand">Rs.0</b></p>
    </div>
    <button type="submit">Place Order</button>
  </form>
</div>

<script>
  var items = [
    ['Burger', 120], ['Pizza', 250], ['Pasta', 180],
    ['Sandwich', 90], ['Noodles', 150], ['Ice Cream', 80]
  ];

  document.getElementById('menu').innerHTML = items.map(function(item, i) {
    return '<div class="item"><h4>' + item[0] + '</h4><span>Rs.' + item[1] +
      '</span><input type="number" name="q' + i + '" id="q' + i +
      '" value="0" min="0" oninput="calc()"></div>';
  }).join('');

  function calc() {
    var sub = 0;
    items.forEach(function(item, i) {
      sub += item[1] * (parseInt(document.getElementById('q' + i).value) || 0);
    });
    var del = sub > 0 && sub < 500 ? 50 : 0;
    document.getElementById('sub').textContent = 'Rs.' + sub;
    document.getElementById('del').textContent = del === 0 ? 'Free' : 'Rs.' + del;
    document.getElementById('grand').textContent = 'Rs.' + (sub + del);
    return sub;
  }

  function prepareOrder() {
    if (calc() === 0) { alert('Select at least one item'); return false; }
    return true;
  }
</script>
</body>
</html>
```

### `OrderServlet.java`

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class OrderServlet extends HttpServlet {
    String[] names = {"Burger", "Pizza", "Pasta", "Sandwich", "Noodles", "Ice Cream"};
    int[] prices = {120, 250, 180, 90, 150, 80};

    protected void doPost(HttpServletRequest req, HttpServletResponse res)
            throws ServletException, IOException {
        StringBuilder items = new StringBuilder();
        int subtotal = 0;

        for (int i = 0; i < names.length; i++) {
            int qty = Integer.parseInt(req.getParameter("q" + i));
            if (qty > 0) {
                int cost = qty * prices[i];
                subtotal += cost;
                items.append(names[i]).append(" x ").append(qty)
                     .append(" = Rs.").append(cost).append("<br>");
            }
        }

        int delivery = subtotal < 500 ? 50 : 0;
        req.setAttribute("items", items.toString());
        req.setAttribute("subtotal", subtotal);
        req.setAttribute("delivery", delivery);
        req.setAttribute("grand", subtotal + delivery);
        req.getRequestDispatcher("result.jsp").forward(req, res);
    }
}
```

### `result.jsp`

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<!DOCTYPE html>
<html>
<head><title>Order Summary</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Order Summary</h2>
  <p>${items}</p>
  <table>
    <tr><td>Subtotal</td><td>Rs. ${subtotal}</td></tr>
    <tr><td>Delivery Charge</td><td>Rs. ${delivery}</td></tr>
    <tr><th>Grand Total</th><th>Rs. ${grand}</th></tr>
  </table>
</div>
</body>
</html>
```

### `web.xml`

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">
  <servlet><servlet-name>OrderServlet</servlet-name><servlet-class>OrderServlet</servlet-class></servlet>
  <servlet-mapping><servlet-name>OrderServlet</servlet-name><url-pattern>/OrderServlet</url-pattern></servlet-mapping>
</web-app>
```

## Q3. XML University Courses

### Description

This solution stores course details in XML. JavaScript loads the XML file using `fetch`, converts course nodes into objects, displays them in a table, and supports semester filtering and title search.

### Files

- `courses.xml`
- `style.css`
- `index.html`

### `courses.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<courses>
  <course><code>CS101</code><title>Intro to Programming</title><credits>4</credits><instructor>Dr. Sharma</instructor><semester>1</semester></course>
  <course><code>CS201</code><title>Data Structures</title><credits>4</credits><instructor>Dr. Verma</instructor><semester>2</semester></course>
  <course><code>CS301</code><title>Database Systems</title><credits>3</credits><instructor>Dr. Mehta</instructor><semester>3</semester></course>
  <course><code>CS302</code><title>Web Technology</title><credits>3</credits><instructor>Dr. Rao</instructor><semester>3</semester></course>
  <course><code>CS401</code><title>Artificial Intelligence</title><credits>4</credits><instructor>Dr. Kumar</instructor><semester>4</semester></course>
  <course><code>CS402</code><title>Computer Networks</title><credits>3</credits><instructor>Dr. Patel</instructor><semester>4</semester></course>
  <course><code>CS501</code><title>Machine Learning</title><credits>4</credits><instructor>Dr. Singh</instructor><semester>5</semester></course>
  <course><code>CS601</code><title>Cloud Computing</title><credits>3</credits><instructor>Dr. Gupta</instructor><semester>6</semester></course>
</courses>
```

### `style.css`

```css
/* Use common CSS */
.filters { display: flex; gap: 10px; margin-bottom: 15px; }
.filters input, .filters select { margin-bottom: 0; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Courses</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container" style="width:700px">
  <h2>University Courses</h2>
  <div class="filters">
    <input type="text" id="search" placeholder="Search title" oninput="display()">
    <select id="semester" onchange="display()">
      <option value="">All Semesters</option>
      <option>1</option><option>2</option><option>3</option><option>4</option><option>5</option><option>6</option>
    </select>
  </div>
  <table>
    <thead><tr><th>Code</th><th>Title</th><th>Credits</th><th>Instructor</th><th>Semester</th></tr></thead>
    <tbody id="tbody"></tbody>
  </table>
</div>

<script>
  var courses = [];
  fetch('courses.xml')
    .then(function(r) { return r.text(); })
    .then(function(xml) {
      var doc = new DOMParser().parseFromString(xml, 'text/xml');
      doc.querySelectorAll('course').forEach(function(c) {
        courses.push({
          code: c.querySelector('code').textContent,
          title: c.querySelector('title').textContent,
          credits: c.querySelector('credits').textContent,
          instructor: c.querySelector('instructor').textContent,
          semester: c.querySelector('semester').textContent
        });
      });
      display();
    });

  function display() {
    var search = document.getElementById('search').value.toLowerCase();
    var sem = document.getElementById('semester').value;
    var list = courses.filter(function(c) {
      return (!search || c.title.toLowerCase().includes(search)) &&
             (!sem || c.semester === sem);
    });
    document.getElementById('tbody').innerHTML = list.map(function(c) {
      return '<tr><td>' + c.code + '</td><td>' + c.title + '</td><td>' +
        c.credits + '</td><td>' + c.instructor + '</td><td>' + c.semester + '</td></tr>';
    }).join('') || '<tr><td colspan="5">No courses found</td></tr>';
  }
</script>
</body>
</html>
```

## Q4. Secure Login Page With Session

### Description

This login page validates username and password strength in the browser, includes a show/hide password toggle, submits credentials to a Servlet, creates a session for valid login, and displays a JSP dashboard.

### Files

- `style.css`
- `index.html`
- `LoginServlet.java`
- `dashboard.jsp`
- `web.xml`

### `style.css`

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; background: #f0f2f5; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
.login-box { background: white; padding: 40px; border-radius: 10px; width: 380px; box-shadow: 0 4px 20px rgba(0,0,0,0.12); }
h2 { text-align: center; color: #2c3e50; margin-bottom: 25px; }
label { display: block; font-size: 13px; color: #555; margin-bottom: 4px; }
input { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; margin-bottom: 12px; }
.pass-wrap { position: relative; }
.toggle { position: absolute; right: 10px; top: 10px; color: #2980b9; cursor: pointer; font-size: 12px; }
.err { color: #e74c3c; font-size: 12px; display: none; margin-bottom: 8px; }
button { width: 100%; padding: 11px; background: #2980b9; color: white; border: none; border-radius: 4px; cursor: pointer; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Login</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="login-box">
  <h2>Login</h2>
  <form action="LoginServlet" method="post" onsubmit="return validate()">
    <label>Username</label>
    <input type="text" id="uname" name="username">
    <div class="err" id="uErr">Username must be at least 6 characters.</div>

    <label>Password</label>
    <div class="pass-wrap">
      <input type="password" id="pwd" name="password">
      <span class="toggle" onclick="togglePwd()">Show</span>
    </div>
    <div class="err" id="pErr">Password must contain uppercase, lowercase, and number.</div>

    <button type="submit">Login</button>
  </form>
</div>

<script>
  function togglePwd() {
    var pwd = document.getElementById('pwd');
    var t = document.querySelector('.toggle');
    pwd.type = pwd.type === 'password' ? 'text' : 'password';
    t.textContent = pwd.type === 'password' ? 'Show' : 'Hide';
  }

  function validate() {
    var user = document.getElementById('uname').value.trim();
    var pwd = document.getElementById('pwd').value;
    var ok = true;

    document.getElementById('uErr').style.display = user.length >= 6 ? 'none' : 'block';
    document.getElementById('pErr').style.display = /[A-Z]/.test(pwd) && /[a-z]/.test(pwd) && /\d/.test(pwd) ? 'none' : 'block';

    if (user.length < 6) ok = false;
    if (!(/[A-Z]/.test(pwd) && /[a-z]/.test(pwd) && /\d/.test(pwd))) ok = false;
    return ok;
  }
</script>
</body>
</html>
```

### `LoginServlet.java`

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class LoginServlet extends HttpServlet {
    protected void doPost(HttpServletRequest req, HttpServletResponse res)
            throws ServletException, IOException {
        String user = req.getParameter("username");
        String pass = req.getParameter("password");

        if ("admin123".equals(user) && "Pass1".equals(pass)) {
            HttpSession session = req.getSession();
            session.setAttribute("username", user);
            req.getRequestDispatcher("dashboard.jsp").forward(req, res);
        } else {
            res.setContentType("text/html");
            res.getWriter().println("<h3>Invalid credentials. Try admin123 / Pass1</h3>");
        }
    }
}
```

### `dashboard.jsp`

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<%
  String user = (String) session.getAttribute("username");
  if (user == null) { response.sendRedirect("index.html"); return; }
%>
<!DOCTYPE html>
<html>
<head><title>Dashboard</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="login-box">
  <h2>Welcome, <%= user %></h2>
  <p>You are logged in successfully.</p>
</div>
</body>
</html>
```

### `web.xml`

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">
  <servlet><servlet-name>LoginServlet</servlet-name><servlet-class>LoginServlet</servlet-class></servlet>
  <servlet-mapping><servlet-name>LoginServlet</servlet-name><url-pattern>/LoginServlet</url-pattern></servlet-mapping>
</web-app>
```

## Q5. XML Employee Information

### Description

Employee records are stored in XML and loaded with JavaScript. The webpage displays all employees and provides buttons to sort by salary or filter employees with more than five years of experience.

### Files

- `employees.xml`
- `style.css`
- `index.html`

### `employees.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<employees>
  <employee><id>E01</id><name>Arjun Kumar</name><department>IT</department><salary>55000</salary><experience>7</experience></employee>
  <employee><id>E02</id><name>Priya Sharma</name><department>HR</department><salary>42000</salary><experience>3</experience></employee>
  <employee><id>E03</id><name>Rahul Verma</name><department>Finance</department><salary>61000</salary><experience>9</experience></employee>
  <employee><id>E04</id><name>Sneha Patel</name><department>IT</department><salary>48000</salary><experience>4</experience></employee>
  <employee><id>E05</id><name>Kiran Rao</name><department>Marketing</department><salary>37000</salary><experience>2</experience></employee>
  <employee><id>E06</id><name>Deepak Singh</name><department>IT</department><salary>72000</salary><experience>12</experience></employee>
</employees>
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Employees</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container" style="width:700px">
  <h2>Employee Information</h2>
  <button onclick="sortSalary()">Sort by Salary</button>
  <button onclick="filterExp()">Experience &gt; 5</button>
  <button onclick="display(employees)">Show All</button>
  <table>
    <thead><tr><th>ID</th><th>Name</th><th>Department</th><th>Salary</th><th>Experience</th></tr></thead>
    <tbody id="tbody"></tbody>
  </table>
</div>

<script>
  var employees = [];
  fetch('employees.xml').then(function(r){ return r.text(); }).then(function(xml) {
    var doc = new DOMParser().parseFromString(xml, 'text/xml');
    doc.querySelectorAll('employee').forEach(function(e) {
      employees.push({
        id: e.querySelector('id').textContent,
        name: e.querySelector('name').textContent,
        dept: e.querySelector('department').textContent,
        salary: parseInt(e.querySelector('salary').textContent),
        exp: parseInt(e.querySelector('experience').textContent)
      });
    });
    display(employees);
  });

  function display(list) {
    document.getElementById('tbody').innerHTML = list.map(function(e) {
      return '<tr><td>' + e.id + '</td><td>' + e.name + '</td><td>' + e.dept +
        '</td><td>' + e.salary + '</td><td>' + e.exp + '</td></tr>';
    }).join('');
  }
  function sortSalary() { display(employees.slice().sort(function(a,b){ return b.salary - a.salary; })); }
  function filterExp() { display(employees.filter(function(e){ return e.exp > 5; })); }
</script>
</body>
</html>
```

## Q6. XML Movie Records

### Description

Movie records are stored in XML. JavaScript loads and displays them, lets the user filter by genre, and highlights movies with rating greater than or equal to 8.

### Files

- `movies.xml`
- `style.css`
- `index.html`

### `movies.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<movies>
  <movie><title>Inception</title><genre>Sci-Fi</genre><year>2010</year><rating>8.8</rating><language>English</language></movie>
  <movie><title>The Dark Knight</title><genre>Action</genre><year>2008</year><rating>9.0</rating><language>English</language></movie>
  <movie><title>Interstellar</title><genre>Sci-Fi</genre><year>2014</year><rating>8.6</rating><language>English</language></movie>
  <movie><title>3 Idiots</title><genre>Comedy</genre><year>2009</year><rating>8.4</rating><language>Hindi</language></movie>
  <movie><title>Bahubali</title><genre>Action</genre><year>2015</year><rating>7.9</rating><language>Telugu</language></movie>
  <movie><title>Parasite</title><genre>Thriller</genre><year>2019</year><rating>8.5</rating><language>Korean</language></movie>
</movies>
```

### `style.css`

```css
/* Use common CSS */
.highlight { background: #fff4c2 !important; font-weight: bold; color: #8a6d00; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Movies</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container" style="width:700px">
  <h2>Movie Records</h2>
  <select id="genre" onchange="display()">
    <option value="">All Genres</option>
    <option>Action</option><option>Sci-Fi</option><option>Comedy</option><option>Thriller</option>
  </select>
  <table>
    <thead><tr><th>Title</th><th>Genre</th><th>Year</th><th>Rating</th><th>Language</th></tr></thead>
    <tbody id="tbody"></tbody>
  </table>
</div>

<script>
  var movies = [];
  fetch('movies.xml').then(function(r){ return r.text(); }).then(function(xml) {
    var doc = new DOMParser().parseFromString(xml, 'text/xml');
    doc.querySelectorAll('movie').forEach(function(m) {
      movies.push({
        title: m.querySelector('title').textContent,
        genre: m.querySelector('genre').textContent,
        year: m.querySelector('year').textContent,
        rating: parseFloat(m.querySelector('rating').textContent),
        language: m.querySelector('language').textContent
      });
    });
    display();
  });

  function display() {
    var genre = document.getElementById('genre').value;
    var list = genre ? movies.filter(function(m){ return m.genre === genre; }) : movies;
    document.getElementById('tbody').innerHTML = list.map(function(m) {
      var cls = m.rating >= 8 ? ' class="highlight"' : '';
      return '<tr' + cls + '><td>' + m.title + '</td><td>' + m.genre + '</td><td>' +
        m.year + '</td><td>' + m.rating + '</td><td>' + m.language + '</td></tr>';
    }).join('');
  }
</script>
</body>
</html>
```

## Q7. University Admission Eligibility System

### Description

The admission form validates marks between 0 and 100, calculates total and percentage live, and shows a preview. The Servlet checks eligibility using the condition percentage >= 70 and entrance score >= 60, then displays the result in JSP.

### Files

- `style.css`
- `index.html`
- `AdmissionServlet.java`
- `result.jsp`
- `web.xml`

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Admission</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Admission Eligibility</h2>
  <form action="AdmissionServlet" method="post" onsubmit="return validate()">
    <label>Name</label><input type="text" id="name" name="name">
    <label>Physics</label><input type="number" id="phy" name="phy" oninput="preview()">
    <label>Chemistry</label><input type="number" id="chem" name="chem" oninput="preview()">
    <label>Mathematics</label><input type="number" id="math" name="math" oninput="preview()">
    <label>Entrance Score</label><input type="number" id="entrance" name="entrance" oninput="preview()">
    <p id="out"></p>
    <button type="submit">Check Eligibility</button>
  </form>
</div>

<script>
  function num(id) { return parseFloat(document.getElementById(id).value) || 0; }
  function preview() {
    var total = num('phy') + num('chem') + num('math');
    var pct = total / 300 * 100;
    var eligible = pct >= 70 && num('entrance') >= 60;
    document.getElementById('out').innerHTML =
      'Total: <b>' + total + '</b>, Percentage: <b>' + pct.toFixed(2) +
      '%</b>, Preview: <b>' + (eligible ? 'Eligible' : 'Not Eligible') + '</b>';
  }
  function validate() {
    var ids = ['name', 'phy', 'chem', 'math', 'entrance'];
    for (var i = 0; i < ids.length; i++) {
      if (!document.getElementById(ids[i]).value.trim()) {
        alert('Fill all fields'); return false;
      }
    }
    var marks = ['phy', 'chem', 'math', 'entrance'];
    for (var j = 0; j < marks.length; j++) {
      var v = num(marks[j]);
      if (v < 0 || v > 100) { alert('Marks must be between 0 and 100'); return false; }
    }
    return true;
  }
</script>
</body>
</html>
```

### `AdmissionServlet.java`

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class AdmissionServlet extends HttpServlet {
    protected void doPost(HttpServletRequest req, HttpServletResponse res)
            throws ServletException, IOException {
        String name = req.getParameter("name");
        double phy = Double.parseDouble(req.getParameter("phy"));
        double chem = Double.parseDouble(req.getParameter("chem"));
        double math = Double.parseDouble(req.getParameter("math"));
        double entrance = Double.parseDouble(req.getParameter("entrance"));

        double total = phy + chem + math;
        double pct = total / 300 * 100;
        String result = pct >= 70 && entrance >= 60 ? "ELIGIBLE" : "NOT ELIGIBLE";

        req.setAttribute("name", name);
        req.setAttribute("total", total);
        req.setAttribute("pct", String.format("%.2f", pct));
        req.setAttribute("entrance", entrance);
        req.setAttribute("result", result);
        req.getRequestDispatcher("result.jsp").forward(req, res);
    }
}
```

### `result.jsp`

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<!DOCTYPE html>
<html>
<head><title>Admission Result</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Admission Result</h2>
  <table>
    <tr><td>Name</td><td>${name}</td></tr>
    <tr><td>Total</td><td>${total}</td></tr>
    <tr><td>Percentage</td><td>${pct}%</td></tr>
    <tr><td>Entrance Score</td><td>${entrance}</td></tr>
    <tr><th>Result</th><th>${result}</th></tr>
  </table>
</div>
</body>
</html>
```

### `web.xml`

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">
  <servlet><servlet-name>AdmissionServlet</servlet-name><servlet-class>AdmissionServlet</servlet-class></servlet>
  <servlet-mapping><servlet-name>AdmissionServlet</servlet-name><url-pattern>/AdmissionServlet</url-pattern></servlet-mapping>
</web-app>
```

## Q8. XML Product Inventory

### Description

Product data is stored in XML. The webpage displays products in a table, highlights low stock items, and lets users filter products by category.

### Files

- `products.xml`
- `style.css`
- `index.html`

### `products.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<products>
  <product><id>P01</id><name>Laptop</name><category>Electronics</category><price>55000</price><stock>3</stock></product>
  <product><id>P02</id><name>Keyboard</name><category>Electronics</category><price>1200</price><stock>20</stock></product>
  <product><id>P03</id><name>Desk Chair</name><category>Furniture</category><price>8500</price><stock>4</stock></product>
  <product><id>P04</id><name>Notebook</name><category>Stationery</category><price>80</price><stock>100</stock></product>
  <product><id>P05</id><name>Monitor</name><category>Electronics</category><price>14000</price><stock>2</stock></product>
</products>
```

### `style.css`

```css
/* Use common CSS */
.low-stock { background: #fdecea !important; color: #c0392b; font-weight: bold; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Inventory</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container" style="width:700px">
  <h2>Product Inventory</h2>
  <select id="cat" onchange="display()">
    <option value="">All Categories</option>
    <option>Electronics</option><option>Furniture</option><option>Stationery</option>
  </select>
  <table>
    <thead><tr><th>ID</th><th>Name</th><th>Category</th><th>Price</th><th>Stock</th></tr></thead>
    <tbody id="tbody"></tbody>
  </table>
</div>

<script>
  var products = [];
  fetch('products.xml').then(function(r){ return r.text(); }).then(function(xml) {
    var doc = new DOMParser().parseFromString(xml, 'text/xml');
    doc.querySelectorAll('product').forEach(function(p) {
      products.push({
        id: p.querySelector('id').textContent,
        name: p.querySelector('name').textContent,
        category: p.querySelector('category').textContent,
        price: p.querySelector('price').textContent,
        stock: parseInt(p.querySelector('stock').textContent)
      });
    });
    display();
  });

  function display() {
    var cat = document.getElementById('cat').value;
    var list = cat ? products.filter(function(p){ return p.category === cat; }) : products;
    document.getElementById('tbody').innerHTML = list.map(function(p) {
      var cls = p.stock < 5 ? ' class="low-stock"' : '';
      return '<tr' + cls + '><td>' + p.id + '</td><td>' + p.name + '</td><td>' +
        p.category + '</td><td>' + p.price + '</td><td>' + p.stock + '</td></tr>';
    }).join('');
  }
</script>
</body>
</html>
```

## Q9. XML University Events

### Description

Event details are stored in XML. JavaScript loads the events, sorts them by date, displays them in a table, and searches events by department.

### Files

- `events.xml`
- `style.css`
- `index.html`

### `events.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<events>
  <event><name>Tech Symposium</name><department>CSE</department><date>2025-03-15</date><venue>Auditorium A</venue><organizer>Dr. Kumar</organizer></event>
  <event><name>Blood Donation Camp</name><department>NSS</department><date>2025-01-20</date><venue>Ground Floor</venue><organizer>Prof. Rao</organizer></event>
  <event><name>Cultural Fest</name><department>Arts</department><date>2025-04-10</date><venue>Open Air Theatre</venue><organizer>Dr. Mehta</organizer></event>
  <event><name>Robotics Workshop</name><department>ECE</department><date>2025-02-05</date><venue>Lab 3</venue><organizer>Dr. Singh</organizer></event>
</events>
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Events</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container" style="width:720px">
  <h2>University Events</h2>
  <input type="text" id="search" placeholder="Search by department" oninput="display()">
  <table>
    <thead><tr><th>Event</th><th>Department</th><th>Date</th><th>Venue</th><th>Organizer</th></tr></thead>
    <tbody id="tbody"></tbody>
  </table>
</div>

<script>
  var events = [];
  fetch('events.xml').then(function(r){ return r.text(); }).then(function(xml) {
    var doc = new DOMParser().parseFromString(xml, 'text/xml');
    doc.querySelectorAll('event').forEach(function(e) {
      events.push({
        name: e.querySelector('name').textContent,
        dept: e.querySelector('department').textContent,
        date: e.querySelector('date').textContent,
        venue: e.querySelector('venue').textContent,
        organizer: e.querySelector('organizer').textContent
      });
    });
    events.sort(function(a,b){ return new Date(a.date) - new Date(b.date); });
    display();
  });

  function display() {
    var s = document.getElementById('search').value.toLowerCase();
    var list = events.filter(function(e){ return e.dept.toLowerCase().includes(s); });
    document.getElementById('tbody').innerHTML = list.map(function(e) {
      return '<tr><td>' + e.name + '</td><td>' + e.dept + '</td><td>' +
        e.date + '</td><td>' + e.venue + '</td><td>' + e.organizer + '</td></tr>';
    }).join('');
  }
</script>
</body>
</html>
```

## Q10. Currency Converter Webpage

### Description

The user enters an amount and selects source and target currencies. JavaScript validates the amount, and the Servlet converts it using predefined rates before forwarding the result to JSP.

### Files

- `style.css`
- `index.html`
- `CurrencyServlet.java`
- `result.jsp`
- `web.xml`

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Currency Converter</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Currency Converter</h2>
  <form action="CurrencyServlet" method="post" onsubmit="return validate()">
    <label>Amount</label><input type="number" id="amount" name="amount" step="0.01">
    <label>From</label>
    <select name="from"><option>INR</option><option>USD</option><option>EUR</option><option>GBP</option><option>JPY</option></select>
    <label>To</label>
    <select name="to"><option>USD</option><option>INR</option><option>EUR</option><option>GBP</option><option>JPY</option></select>
    <button type="submit">Convert</button>
  </form>
</div>
<script>
  function validate() {
    var a = parseFloat(document.getElementById('amount').value);
    if (!a || a <= 0) { alert('Enter a valid positive amount'); return false; }
    return true;
  }
</script>
</body>
</html>
```

### `CurrencyServlet.java`

```java
import java.io.*;
import java.util.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class CurrencyServlet extends HttpServlet {
    static Map<String, Double> rates = new HashMap<String, Double>();
    static {
        rates.put("INR", 1.0);
        rates.put("USD", 0.012);
        rates.put("EUR", 0.011);
        rates.put("GBP", 0.0095);
        rates.put("JPY", 1.80);
    }

    protected void doPost(HttpServletRequest req, HttpServletResponse res)
            throws ServletException, IOException {
        double amount = Double.parseDouble(req.getParameter("amount"));
        String from = req.getParameter("from");
        String to = req.getParameter("to");
        double inr = amount / rates.get(from);
        double converted = inr * rates.get(to);

        req.setAttribute("amount", String.format("%.2f", amount));
        req.setAttribute("from", from);
        req.setAttribute("to", to);
        req.setAttribute("converted", String.format("%.4f", converted));
        req.getRequestDispatcher("result.jsp").forward(req, res);
    }
}
```

### `result.jsp`

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<!DOCTYPE html>
<html>
<head><title>Conversion Result</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Conversion Result</h2>
  <p>${amount} ${from} = <b>${converted} ${to}</b></p>
</div>
</body>
</html>
```

### `web.xml`

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">
  <servlet><servlet-name>CurrencyServlet</servlet-name><servlet-class>CurrencyServlet</servlet-class></servlet>
  <servlet-mapping><servlet-name>CurrencyServlet</servlet-name><url-pattern>/CurrencyServlet</url-pattern></servlet-mapping>
</web-app>
```

## Q11. Payroll Processing Page

### Description

This page accepts employee salary data, validates it in JavaScript, sends it to a Servlet, calculates gross salary using Basic + HRA + Bonus, and displays the salary breakdown in JSP.

### Files

- `style.css`
- `index.html`
- `PayrollServlet.java`
- `result.jsp`
- `web.xml`

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Payroll</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Payroll Processing</h2>
  <form action="PayrollServlet" method="post" onsubmit="return validate()">
    <label>Employee Name</label><input type="text" id="ename" name="ename">
    <label>Basic Salary</label><input type="number" id="basic" name="basic">
    <label>HRA Percentage</label><input type="number" id="hra" name="hra">
    <label>Bonus Amount</label><input type="number" id="bonus" name="bonus">
    <button type="submit">Calculate Payroll</button>
  </form>
</div>
<script>
  function validate() {
    var fields = ['ename', 'basic', 'hra', 'bonus'];
    for (var i = 0; i < fields.length; i++) {
      if (!document.getElementById(fields[i]).value.trim()) { alert('Fill all fields'); return false; }
    }
    if (parseFloat(document.getElementById('basic').value) <= 0) {
      alert('Basic salary must be positive'); return false;
    }
    return true;
  }
</script>
</body>
</html>
```

### `PayrollServlet.java`

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class PayrollServlet extends HttpServlet {
    protected void doPost(HttpServletRequest req, HttpServletResponse res)
            throws ServletException, IOException {
        String name = req.getParameter("ename");
        double basic = Double.parseDouble(req.getParameter("basic"));
        double hraPct = Double.parseDouble(req.getParameter("hra"));
        double bonus = Double.parseDouble(req.getParameter("bonus"));

        double hra = basic * hraPct / 100;
        double gross = basic + hra + bonus;

        req.setAttribute("name", name);
        req.setAttribute("basic", basic);
        req.setAttribute("hraPct", hraPct);
        req.setAttribute("hra", String.format("%.2f", hra));
        req.setAttribute("bonus", bonus);
        req.setAttribute("gross", String.format("%.2f", gross));
        req.getRequestDispatcher("result.jsp").forward(req, res);
    }
}
```

### `result.jsp`

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<!DOCTYPE html>
<html>
<head><title>Payroll Result</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Payroll - ${name}</h2>
  <table>
    <tr><td>Basic Salary</td><td>Rs. ${basic}</td></tr>
    <tr><td>HRA (${hraPct}%)</td><td>Rs. ${hra}</td></tr>
    <tr><td>Bonus</td><td>Rs. ${bonus}</td></tr>
    <tr><th>Gross Salary</th><th>Rs. ${gross}</th></tr>
  </table>
</div>
</body>
</html>
```

### `web.xml`

```xml
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="3.1">
  <servlet><servlet-name>PayrollServlet</servlet-name><servlet-class>PayrollServlet</servlet-class></servlet>
  <servlet-mapping><servlet-name>PayrollServlet</servlet-name><url-pattern>/PayrollServlet</url-pattern></servlet-mapping>
</web-app>
```

## Q12. Dynamic Shopping Cart System

### Description

This client-side shopping cart displays five products, calculates each product subtotal, updates the grand total live, applies a 10% discount when the total is greater than Rs. 2000, and displays the final payable amount.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
/* Use common CSS */
.product { display: flex; align-items: center; justify-content: space-between; padding: 10px; border: 1px solid #ddd; border-radius: 6px; margin-bottom: 10px; }
.product input { width: 70px; margin-bottom: 0; }
#summary { background: #f8f9fa; padding: 15px; border-radius: 6px; margin-top: 15px; }
.discount { color: #27ae60; font-weight: bold; }
.payable { font-size: 18px; font-weight: bold; color: #2980b9; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Shopping Cart</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Shopping Cart</h2>
  <div id="products"></div>
  <div id="summary">
    <p>Grand Total: <b id="grand">Rs.0</b></p>
    <p class="discount" id="discount"></p>
    <p class="payable">Payable: <span id="payable">Rs.0</span></p>
  </div>
</div>

<script>
  var products = [['Laptop',45000], ['Phone',15000], ['Headphones',2000], ['Keyboard',1200], ['Mouse',800]];
  document.getElementById('products').innerHTML = products.map(function(p, i) {
    return '<div class="product"><span>' + p[0] + ' <small>Rs.' + p[1] + '</small></span>' +
      '<input type="number" id="q' + i + '" value="0" min="0" oninput="calc()">' +
      '<span id="s' + i + '">Rs.0</span></div>';
  }).join('');

  function calc() {
    var total = 0;
    products.forEach(function(p, i) {
      var qty = parseInt(document.getElementById('q' + i).value) || 0;
      var sub = qty * p[1];
      document.getElementById('s' + i).textContent = 'Rs.' + sub;
      total += sub;
    });
    var discount = total > 2000 ? total * 0.10 : 0;
    document.getElementById('grand').textContent = 'Rs.' + total;
    document.getElementById('discount').textContent = discount ? '10% discount: Rs.' + discount.toFixed(0) : '';
    document.getElementById('payable').textContent = 'Rs.' + (total - discount).toFixed(0);
  }
</script>
</body>
</html>
```

## Q13. Task Management Dashboard

### Description

This dashboard lets users add tasks, assign priority, mark tasks as completed, filter by priority, and view live completed/pending counts.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
/* Use common CSS */
.add-row, .filter-row, .counts { display: flex; gap: 8px; margin-bottom: 12px; }
.add-row input, .add-row select { margin-bottom: 0; }
.task { display: flex; align-items: center; gap: 10px; padding: 8px; border: 1px solid #ddd; border-radius: 4px; margin-bottom: 6px; }
.task input { width: auto; margin: 0; }
.task span:first-of-type { flex: 1; }
.done span:first-of-type { text-decoration: line-through; color: #aaa; }
.badge { padding: 2px 8px; border-radius: 10px; color: white; font-size: 11px; }
.low { background: #27ae60; }
.medium { background: #f39c12; }
.high { background: #e74c3c; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Task Manager</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Task Manager</h2>
  <div class="add-row">
    <input type="text" id="taskText" placeholder="Add task">
    <select id="priority"><option value="low">Low</option><option value="medium">Medium</option><option value="high">High</option></select>
    <button onclick="addTask()">Add</button>
  </div>
  <div class="filter-row">
    <button onclick="setFilter('all')">All</button>
    <button onclick="setFilter('low')">Low</button>
    <button onclick="setFilter('medium')">Medium</button>
    <button onclick="setFilter('high')">High</button>
  </div>
  <div class="counts">
    <span>Completed: <b id="completed">0</b></span>
    <span>Pending: <b id="pending">0</b></span>
  </div>
  <div id="list"></div>
</div>

<script>
  var tasks = [];
  var current = 'all';

  function addTask() {
    var text = document.getElementById('taskText').value.trim();
    if (!text) { alert('Enter a task'); return; }
    tasks.push({ text: text, priority: document.getElementById('priority').value, done: false });
    document.getElementById('taskText').value = '';
    render();
  }
  function setFilter(f) { current = f; render(); }
  function toggle(i) { tasks[i].done = !tasks[i].done; render(); }

  function render() {
    var list = current === 'all' ? tasks : tasks.filter(function(t){ return t.priority === current; });
    document.getElementById('list').innerHTML = list.map(function(t) {
      var i = tasks.indexOf(t);
      return '<div class="task ' + (t.done ? 'done' : '') + '">' +
        '<input type="checkbox" onchange="toggle(' + i + ')" ' + (t.done ? 'checked' : '') + '>' +
        '<span>' + t.text + '</span><span class="badge ' + t.priority + '">' + t.priority + '</span></div>';
    }).join('');
    var done = tasks.filter(function(t){ return t.done; }).length;
    document.getElementById('completed').textContent = done;
    document.getElementById('pending').textContent = tasks.length - done;
  }
</script>
</body>
</html>
```

## Q14. Real-Time Character Counter Tool

### Description

The tool counts characters, words, and sentences while the user types. The character counter turns red when the text exceeds 200 characters.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
/* Use common CSS */
textarea { height: 140px; resize: vertical; }
.counts { display: flex; gap: 15px; }
.count-box { background: #f0f2f5; padding: 10px; border-radius: 6px; text-align: center; flex: 1; }
.count-box span { display: block; font-size: 24px; font-weight: bold; color: #2980b9; }
.count-box.over span { color: #e74c3c; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Counter</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Character Counter</h2>
  <textarea id="text" oninput="count()" placeholder="Start typing..."></textarea>
  <div class="counts">
    <div class="count-box" id="charBox"><span id="chars">0</span>Characters</div>
    <div class="count-box"><span id="words">0</span>Words</div>
    <div class="count-box"><span id="sentences">0</span>Sentences</div>
  </div>
</div>
<script>
  function count() {
    var t = document.getElementById('text').value;
    var words = t.trim() === '' ? 0 : t.trim().split(/\s+/).length;
    var sentences = t.trim() === '' ? 0 : (t.match(/[.!?]+/g) || []).length;
    document.getElementById('chars').textContent = t.length;
    document.getElementById('words').textContent = words;
    document.getElementById('sentences').textContent = sentences;
    document.getElementById('charBox').classList.toggle('over', t.length > 200);
  }
</script>
</body>
</html>
```

## Q15. Countdown Event Tracker

### Description

The user enters an event name and event date/time. JavaScript displays a live countdown in days, hours, minutes, and seconds, then shows "Event Started" when the countdown reaches zero.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
/* Use common CSS */
.timer { display: flex; gap: 15px; justify-content: center; margin-top: 20px; }
.unit { background: #2980b9; color: white; padding: 15px; border-radius: 8px; text-align: center; min-width: 70px; }
.unit span { display: block; font-size: 30px; font-weight: bold; }
#msg { text-align: center; margin-top: 15px; font-size: 18px; color: #27ae60; font-weight: bold; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Countdown</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Countdown Event Tracker</h2>
  <label>Event Name</label><input type="text" id="eventName">
  <label>Event Date and Time</label><input type="datetime-local" id="eventDate">
  <button onclick="start()">Start Countdown</button>
  <h3 id="title"></h3>
  <div class="timer" id="timer" style="display:none">
    <div class="unit"><span id="days">0</span>Days</div>
    <div class="unit"><span id="hours">0</span>Hours</div>
    <div class="unit"><span id="minutes">0</span>Minutes</div>
    <div class="unit"><span id="seconds">0</span>Seconds</div>
  </div>
  <div id="msg"></div>
</div>

<script>
  var interval;
  function start() {
    var name = document.getElementById('eventName').value.trim();
    var date = document.getElementById('eventDate').value;
    if (!name || !date) { alert('Enter event name and date'); return; }
    clearInterval(interval);
    document.getElementById('title').textContent = name;
    document.getElementById('timer').style.display = 'flex';
    document.getElementById('msg').textContent = '';
    var target = new Date(date).getTime();

    interval = setInterval(function() {
      var diff = target - Date.now();
      if (diff <= 0) {
        clearInterval(interval);
        document.getElementById('timer').style.display = 'none';
        document.getElementById('msg').textContent = 'Event Started';
        return;
      }
      document.getElementById('days').textContent = Math.floor(diff / 86400000);
      document.getElementById('hours').textContent = Math.floor((diff % 86400000) / 3600000);
      document.getElementById('minutes').textContent = Math.floor((diff % 3600000) / 60000);
      document.getElementById('seconds').textContent = Math.floor((diff % 60000) / 1000);
    }, 1000);
  }
</script>
</body>
</html>
```

## Q16. Number Statistics Table Generator

### Description

The user enters a maximum number `N`. JavaScript dynamically creates a table from 1 to `N`, showing each number's square, cube, and whether it is even or odd. Even rows are highlighted.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
/* Use common CSS */
.even-row { background: #dbeafe !important; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Number Stats</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container">
  <h2>Number Statistics Table</h2>
  <label>Maximum Number</label><input type="number" id="n" min="1">
  <button onclick="generate()">Generate</button>
  <table>
    <thead><tr><th>Number</th><th>Square</th><th>Cube</th><th>Even/Odd</th></tr></thead>
    <tbody id="tbody"></tbody>
  </table>
</div>
<script>
  function generate() {
    var n = parseInt(document.getElementById('n').value);
    if (!n || n < 1) { alert('Enter a positive number'); return; }
    var rows = '';
    for (var i = 1; i <= n; i++) {
      rows += '<tr' + (i % 2 === 0 ? ' class="even-row"' : '') + '><td>' + i +
        '</td><td>' + (i * i) + '</td><td>' + (i * i * i) +
        '</td><td>' + (i % 2 === 0 ? 'Even' : 'Odd') + '</td></tr>';
    }
    document.getElementById('tbody').innerHTML = rows;
  }
</script>
</body>
</html>
```

## Q17. XML Digital Library

### Description

Book records are stored in XML. JavaScript displays all books, filters them by genre, and sorts them by year or rating.

### Files

- `books.xml`
- `style.css`
- `index.html`

### `books.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<library>
  <book><title>Clean Code</title><author>Robert C. Martin</author><genre>Technology</genre><year>2008</year><rating>4.8</rating></book>
  <book><title>The Alchemist</title><author>Paulo Coelho</author><genre>Fiction</genre><year>1988</year><rating>4.7</rating></book>
  <book><title>Sapiens</title><author>Yuval Noah Harari</author><genre>Non-Fiction</genre><year>2011</year><rating>4.6</rating></book>
  <book><title>Design Patterns</title><author>Gang of Four</author><genre>Technology</genre><year>1994</year><rating>4.5</rating></book>
  <book><title>Atomic Habits</title><author>James Clear</author><genre>Self-Help</genre><year>2018</year><rating>4.9</rating></book>
</library>
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Library</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="container" style="width:720px">
  <h2>Digital Library</h2>
  <select id="genre" onchange="display()">
    <option value="">All Genres</option>
    <option>Technology</option><option>Fiction</option><option>Non-Fiction</option><option>Self-Help</option>
  </select>
  <button onclick="sortBy('year')">Sort by Year</button>
  <button onclick="sortBy('rating')">Sort by Rating</button>
  <table>
    <thead><tr><th>Title</th><th>Author</th><th>Genre</th><th>Year</th><th>Rating</th></tr></thead>
    <tbody id="tbody"></tbody>
  </table>
</div>

<script>
  var books = [];
  var sortField = '';
  fetch('books.xml').then(function(r){ return r.text(); }).then(function(xml) {
    var doc = new DOMParser().parseFromString(xml, 'text/xml');
    doc.querySelectorAll('book').forEach(function(b) {
      books.push({
        title: b.querySelector('title').textContent,
        author: b.querySelector('author').textContent,
        genre: b.querySelector('genre').textContent,
        year: parseInt(b.querySelector('year').textContent),
        rating: parseFloat(b.querySelector('rating').textContent)
      });
    });
    display();
  });
  function sortBy(field) { sortField = field; display(); }
  function display() {
    var genre = document.getElementById('genre').value;
    var list = genre ? books.filter(function(b){ return b.genre === genre; }) : books.slice();
    if (sortField) list.sort(function(a,b){ return b[sortField] - a[sortField]; });
    document.getElementById('tbody').innerHTML = list.map(function(b) {
      return '<tr><td>' + b.title + '</td><td>' + b.author + '</td><td>' +
        b.genre + '</td><td>' + b.year + '</td><td>' + b.rating + '</td></tr>';
    }).join('');
  }
</script>
</body>
</html>
```

## Q18. Responsive Blog Layout With Dark Mode

### Description

This layout includes a header, navigation bar, blog content area, sidebar, and footer. CSS Flexbox creates the responsive layout, and JavaScript toggles dark mode with persistent state using `localStorage`.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; background: #f4f4f4; color: #333; transition: background .3s, color .3s; }
body.dark { background: #1a1a2e; color: #eee; }
header { background: #2980b9; color: white; padding: 15px 30px; display: flex; justify-content: space-between; align-items: center; }
header button { padding: 8px 14px; background: white; color: #2980b9; border: none; border-radius: 4px; cursor: pointer; }
nav { background: #1f618d; display: flex; gap: 8px; padding: 10px 30px; }
nav a { color: white; text-decoration: none; padding: 6px 12px; }
.page { display: flex; gap: 20px; max-width: 1100px; margin: auto; padding: 20px 30px; }
.posts { flex: 3; }
.sidebar { flex: 1; }
.post { background: white; border-radius: 8px; padding: 20px; margin-bottom: 15px; box-shadow: 0 2px 6px rgba(0,0,0,.08); }
body.dark .post { background: #16213e; }
.post h2, .sidebar h3 { color: #2980b9; margin-bottom: 8px; }
.post p { line-height: 1.6; color: #555; }
body.dark .post p { color: #bbb; }
.sidebar ul { list-style: none; }
.sidebar li { padding: 8px 0; border-bottom: 1px solid #ddd; }
footer { background: #2c3e50; color: #ddd; text-align: center; padding: 15px; }
@media (max-width: 700px) {
  .page { flex-direction: column; }
  header, nav { flex-wrap: wrap; }
}
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Blog</title><link rel="stylesheet" href="style.css"></head>
<body>
<header>
  <h1>My Blog</h1>
  <button onclick="toggleDark()">Dark Mode</button>
</header>
<nav>
  <a href="#">Home</a><a href="#">Technology</a><a href="#">Science</a><a href="#">Health</a>
</nav>
<div class="page">
  <main class="posts">
    <article class="post"><h2>Introduction to Web Technology</h2><p>HTML, CSS, JavaScript, Servlets, JSP, and XML work together to build interactive web applications.</p></article>
    <article class="post"><h2>Understanding XML</h2><p>XML is useful for storing and exchanging structured data in a readable format.</p></article>
    <article class="post"><h2>CSS Flexbox and Grid</h2><p>Flexbox and Grid help create responsive and clean layouts for modern websites.</p></article>
  </main>
  <aside class="sidebar">
    <h3>Recent Posts</h3>
    <ul><li>Getting Started with Java</li><li>Responsive Design Tips</li><li>HTTP Methods</li><li>Intro to Databases</li></ul>
  </aside>
</div>
<footer>Copyright 2025 My Blog</footer>
<script>
  if (localStorage.getItem('dark') === 'true') document.body.classList.add('dark');
  function toggleDark() {
    document.body.classList.toggle('dark');
    localStorage.setItem('dark', document.body.classList.contains('dark'));
  }
</script>
</body>
</html>
```

## Q19. University Seminar Page With Modal Popup

### Description

This page contains a seminar banner, speaker cards with hover effects, a schedule table, and a registration button. Clicking a speaker opens a modal popup with speaker details.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; background: #f4f6f9; color: #333; }
.banner { background: linear-gradient(135deg, #2471a3, #1abc9c); color: white; text-align: center; padding: 50px 20px; }
.section { max-width: 900px; margin: 30px auto; padding: 0 20px; }
.section h2 { color: #2471a3; margin-bottom: 20px; }
.cards { display: flex; gap: 20px; flex-wrap: wrap; }
.card { background: white; border-radius: 8px; padding: 20px; width: 210px; text-align: center; box-shadow: 0 2px 8px rgba(0,0,0,.1); cursor: pointer; transition: .2s; }
.card:hover { transform: translateY(-5px); box-shadow: 0 6px 20px rgba(0,0,0,.15); }
.avatar { width: 70px; height: 70px; border-radius: 50%; background: #ddd; line-height: 70px; margin: 0 auto 10px; font-size: 28px; }
table { width: 100%; border-collapse: collapse; background: white; box-shadow: 0 2px 8px rgba(0,0,0,.08); }
th { background: #2471a3; color: white; padding: 12px; text-align: left; }
td { padding: 12px; border-bottom: 1px solid #eee; }
.register-btn { display: block; margin: 25px auto; padding: 14px 40px; background: #1abc9c; color: white; border: none; border-radius: 8px; cursor: pointer; }
.overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,.5); justify-content: center; align-items: center; }
.overlay.open { display: flex; }
.modal { background: white; padding: 30px; border-radius: 10px; width: 360px; text-align: center; position: relative; }
.close { position: absolute; top: 10px; right: 14px; background: none; border: none; font-size: 22px; cursor: pointer; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Seminar</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="banner">
  <h1>National Seminar on Emerging Technologies 2025</h1>
  <p>Department of Computer Science and Engineering</p>
</div>

<div class="section">
  <h2>Speakers</h2>
  <div class="cards">
    <div class="card" onclick="openModal('Dr. Ramesh Iyer','AI Researcher','Expert in Artificial Intelligence and Machine Learning.')">
      <div class="avatar">U</div><h4>Dr. Ramesh Iyer</h4><p>AI Researcher</p>
    </div>
    <div class="card" onclick="openModal('Prof. Anita Rao','Cloud Expert','Researcher in Cloud Computing and Distributed Systems.')">
      <div class="avatar">U</div><h4>Prof. Anita Rao</h4><p>Cloud Expert</p>
    </div>
    <div class="card" onclick="openModal('Dr. Kiran Shah','Blockchain Specialist','Specialist in blockchain applications and security.')">
      <div class="avatar">U</div><h4>Dr. Kiran Shah</h4><p>Blockchain</p>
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

<div class="overlay" id="overlay">
  <div class="modal">
    <button class="close" onclick="closeModal()">&times;</button>
    <h3 id="mName"></h3>
    <p><i id="mRole"></i></p>
    <p id="mBio"></p>
  </div>
</div>

<script>
  function openModal(name, role, bio) {
    document.getElementById('mName').textContent = name;
    document.getElementById('mRole').textContent = role;
    document.getElementById('mBio').textContent = bio;
    document.getElementById('overlay').classList.add('open');
  }
  function closeModal() {
    document.getElementById('overlay').classList.remove('open');
  }
</script>
</body>
</html>
```

## Q20. News Portal With Category Filtering

### Description

This news portal includes a navigation bar, featured article, trending section, and multiple article cards. JavaScript filters articles by category without reloading the page.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; background: #f4f6f9; color: #333; }
nav { background: #c0392b; display: flex; align-items: center; padding: 12px 25px; gap: 10px; }
nav h1 { color: white; flex: 1; font-size: 20px; }
nav button { padding: 7px 14px; background: white; color: #c0392b; border: none; border-radius: 4px; cursor: pointer; font-weight: bold; }
nav button.active, nav button:hover { background: #922b21; color: white; }
.featured { background: #2c3e50; color: white; padding: 35px 25px; }
.featured span { background: #c0392b; padding: 3px 10px; border-radius: 3px; font-size: 12px; }
.featured h2 { margin: 10px 0; }
.page { max-width: 1000px; margin: 25px auto; padding: 0 20px; }
.cards { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 16px; }
.card { background: white; border-radius: 8px; padding: 16px; box-shadow: 0 2px 6px rgba(0,0,0,.08); }
.tag { color: white; padding: 2px 8px; border-radius: 3px; font-size: 11px; display: inline-block; margin-bottom: 8px; }
.sports { background: #27ae60; }
.technology { background: #2980b9; }
.politics { background: #8e44ad; }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>News Portal</title><link rel="stylesheet" href="style.css"></head>
<body>
<nav>
  <h1>Daily News</h1>
  <button class="active" onclick="filterNews('all', this)">All</button>
  <button onclick="filterNews('Sports', this)">Sports</button>
  <button onclick="filterNews('Technology', this)">Technology</button>
  <button onclick="filterNews('Politics', this)">Politics</button>
</nav>

<div class="featured">
  <span>Featured</span>
  <h2>AI Revolutionizes Global Economies</h2>
  <p>Artificial Intelligence continues to transform industries and daily life.</p>
</div>

<div class="page">
  <h3>Trending Stories</h3>
  <div class="cards">
    <div class="card" data-cat="Sports"><span class="tag sports">Sports</span><h4>India Wins T20 Match</h4><p>A thrilling finish gives India a memorable win.</p></div>
    <div class="card" data-cat="Technology"><span class="tag technology">Technology</span><h4>New Chip Launched</h4><p>A new processor promises faster and efficient computing.</p></div>
    <div class="card" data-cat="Politics"><span class="tag politics">Politics</span><h4>Climate Summit Begins</h4><p>World leaders meet to discuss climate goals.</p></div>
    <div class="card" data-cat="Sports"><span class="tag sports">Sports</span><h4>Olympics Venue Ready</h4><p>Preparation for the next Olympics is underway.</p></div>
    <div class="card" data-cat="Technology"><span class="tag technology">Technology</span><h4>Quantum Network Tested</h4><p>Researchers successfully test secure quantum communication.</p></div>
    <div class="card" data-cat="Politics"><span class="tag politics">Politics</span><h4>New Policy Announced</h4><p>The government announces a new development policy.</p></div>
  </div>
</div>

<script>
  function filterNews(cat, btn) {
    document.querySelectorAll('nav button').forEach(function(b) { b.classList.remove('active'); });
    btn.classList.add('active');
    document.querySelectorAll('.card').forEach(function(card) {
      card.style.display = cat === 'all' || card.dataset.cat === cat ? 'block' : 'none';
    });
  }
</script>
</body>
</html>
```

## Q21. Two-Column Signup Page With Validation

### Description

The signup page uses a two-column layout with a left banner and a right form. JavaScript checks email format, password strength, confirm password, and a 10-digit phone number, displaying messages dynamically.

### Files

- `style.css`
- `index.html`

### `style.css`

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Arial, sans-serif; min-height: 100vh; display: flex; justify-content: center; align-items: center; background: #f0f2f5; }
.wrapper { display: flex; width: 760px; border-radius: 12px; overflow: hidden; box-shadow: 0 4px 25px rgba(0,0,0,.15); }
.banner { flex: 1; background: linear-gradient(135deg, #2980b9, #1abc9c); color: white; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 40px; }
.form-side { flex: 1; background: white; padding: 40px; }
.form-side h2 { color: #2c3e50; margin-bottom: 20px; }
label { display: block; font-size: 13px; color: #555; margin-bottom: 3px; }
input { width: 100%; padding: 9px; border: 1px solid #ccc; border-radius: 4px; margin-bottom: 4px; }
input.error { border-color: #e74c3c; }
input.valid { border-color: #27ae60; }
.msg { min-height: 16px; font-size: 12px; margin-bottom: 10px; }
.err { color: #e74c3c; }
.ok { color: #27ae60; }
.strength { display: flex; gap: 4px; margin-bottom: 8px; }
.bar { flex: 1; height: 4px; background: #eee; border-radius: 2px; }
.bar.on { background: #27ae60; }
button { width: 100%; padding: 11px; background: #2980b9; color: white; border: none; border-radius: 4px; cursor: pointer; }
@media (max-width: 760px) { .wrapper { width: 95%; flex-direction: column; } }
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Signup</title><link rel="stylesheet" href="style.css"></head>
<body>
<div class="wrapper">
  <div class="banner">
    <h2>Welcome</h2>
    <p>Create your account and join our student platform.</p>
  </div>

  <div class="form-side">
    <h2>Create Account</h2>
    <form onsubmit="return submitForm()">
      <label>Name</label><input type="text" id="name" oninput="checkName()"><div class="msg" id="nameMsg"></div>
      <label>Email</label><input type="email" id="email" oninput="checkEmail()"><div class="msg" id="emailMsg"></div>
      <label>Password</label><input type="password" id="pwd" oninput="checkPwd()">
      <div class="strength"><div class="bar" id="b1"></div><div class="bar" id="b2"></div><div class="bar" id="b3"></div></div>
      <div class="msg" id="pwdMsg"></div>
      <label>Confirm Password</label><input type="password" id="cpwd" oninput="checkCPwd()"><div class="msg" id="cpwdMsg"></div>
      <label>Phone Number</label><input type="text" id="phone" oninput="checkPhone()"><div class="msg" id="phoneMsg"></div>
      <button type="submit">Sign Up</button>
    </form>
  </div>
</div>

<script>
  function status(id, msgId, ok, msg) {
    document.getElementById(id).className = ok ? 'valid' : 'error';
    document.getElementById(msgId).className = 'msg ' + (ok ? 'ok' : 'err');
    document.getElementById(msgId).textContent = msg;
    return ok;
  }
  function checkName() {
    var v = document.getElementById('name').value.trim();
    return status('name', 'nameMsg', v.length >= 2, v.length >= 2 ? 'Looks good' : 'Name too short');
  }
  function checkEmail() {
    var v = document.getElementById('email').value.trim();
    var ok = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v);
    return status('email', 'emailMsg', ok, ok ? 'Valid email' : 'Invalid email');
  }
  function checkPwd() {
    var v = document.getElementById('pwd').value;
    var score = 0;
    if (v.length >= 8) score++;
    if (/[A-Z]/.test(v)) score++;
    if (/\d/.test(v)) score++;
    for (var i = 1; i <= 3; i++) document.getElementById('b' + i).className = i <= score ? 'bar on' : 'bar';
    return status('pwd', 'pwdMsg', score === 3, score === 3 ? 'Strong password' : 'Use 8 chars, uppercase, and number');
  }
  function checkCPwd() {
    var ok = document.getElementById('pwd').value === document.getElementById('cpwd').value && document.getElementById('cpwd').value !== '';
    return status('cpwd', 'cpwdMsg', ok, ok ? 'Passwords match' : 'Passwords do not match');
  }
  function checkPhone() {
    var ok = /^\d{10}$/.test(document.getElementById('phone').value.trim());
    return status('phone', 'phoneMsg', ok, ok ? 'Valid phone number' : 'Phone must be exactly 10 digits');
  }
  function submitForm() {
    var ok = checkName() & checkEmail() & checkPwd() & checkCPwd() & checkPhone();
    alert(ok ? 'Account created successfully' : 'Please fix the errors');
    return false;
  }
</script>
</body>
</html>
```
