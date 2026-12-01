# Siyam-bank-
I am hosting my ebook on github to encourage to contribute to it.

<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SIYAM BANK</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

body {
  background: #f3f7f4;
  color: #18352b;
}

header {
  background: #075b43;
  color: white;
  padding: 22px;
  text-align: center;
}

.logo {
  font-size: 30px;
  font-weight: bold;
  letter-spacing: 2px;
}

header p {
  margin-top: 8px;
}

nav {
  background: white;
  padding: 15px;
  text-align: center;
  box-shadow: 0 2px 8px #ddd;
}

nav a {
  color: #075b43;
  text-decoration: none;
  margin: 10px;
  font-weight: bold;
}

.container {
  max-width: 950px;
  margin: 35px auto;
  padding: 15px;
}

.welcome {
  background: #075b43;
  color: white;
  padding: 35px 20px;
  border-radius: 15px;
  text-align: center;
}

.welcome h1 {
  font-size: 28px;
  margin-bottom: 12px;
}

.welcome p {
  line-height: 1.7;
}

.login-area {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
  margin-top: 25px;
}

.card {
  background: white;
  padding: 25px;
  border-radius: 13px;
  box-shadow: 0 3px 12px #dce5df;
}

.card h2 {
  color: #075b43;
  margin-bottom: 18px;
}

input {
  width: 100%;
  padding: 13px;
  margin: 9px 0;
  border: 1px solid #ccd8d0;
  border-radius: 7px;
  font-size: 15px;
}

button {
  width: 100%;
  padding: 13px;
  margin-top: 12px;
  background: #075b43;
  color: white;
  border: none;
  border-radius: 7px;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background: #0b7657;
}

.notice {
  margin-top: 25px;
  background: #fff8e5;
  padding: 16px;
  border-radius: 9px;
  line-height: 1.6;
  color: #684b0b;
}

footer {
  background: #075b43;
  color: white;
  text-align: center;
  padding: 20px;
  margin-top: 35px;
}
</style>
</head>

<body>

<header>
  <div class="logo">SIYAM BANK</div>
  <p>Personal Account Management Portal</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#member">Member Login</a>
  <a href="#admin">Admin Login</a>
</nav>

<div class="container" id="home">

  <section class="welcome">
    <h1>Welcome to SIYAM BANK</h1>
    <p>
      আপনার ব্যক্তিগত হিসাব ব্যবস্থাপনার
      একটি সহজ অনলাইন প্ল্যাটফর্ম।
    </p>
  </section>

  <section class="login-area">

    <div class="card" id="member">
      <h2>Member Login</h2>
      <input type="text" placeholder="Account Number">
      <input type="password" placeholder="Your Password">
      <button onclick="demoMessage()">
        Member Login
      </button>
    </div>

    <div class="card" id="admin">
      <h2>Admin Login</h2>
      <input type="text" placeholder="Admin Username">
      <input type="password" placeholder="Admin Password">
      <input type="password" placeholder="Admin PIN">
      <button onclick="demoMessage()">
        Admin Login
      </button>
    </div>

  </section>

  <div class="notice">
    <strong>Demo Website:</strong>
    এটি বর্তমানে শুধু ডিজাইন নমুনা।
    এখানে বাস্তব লগইন, ব্যালেন্স বা
    লেনদেনের ডেটাবেস যুক্ত নেই।
  </div>

</div>

<footer>
  <p>© 2026 SIYAM BANK</p>
  <p>Personal Account Management System</p>
</footer>

<script>
function demoMessage() {
  alert(
    "এটি Demo Website। বাস্তব Login এখনো চালু হয়নি।"
  );
}
</script>

</body>
</html>
