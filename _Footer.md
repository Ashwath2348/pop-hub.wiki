<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pop Hub Wiki</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f9f9f9;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }
        header {
            background: #ff4757;
            color: white;
            text-align: center;
            padding: 15px;
            font-size: 24px;
        }
        nav {
            display: flex;
            justify-content: center;
            background: #333;
            padding: 10px;
        }
        nav a {
            color: white;
            padding: 10px 15px;
            text-decoration: none;
        }
        nav a:hover {
            background: #ff6b81;
        }
        .search-bar {
            text-align: center;
            margin: 20px;
        }
        input {
            width: 80%;
            padding: 10px;
            font-size: 16px;
        }
        .container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            padding: 20px;
            flex: 1;
        }
        .card {
            background: white;
            width: 300px;
            margin: 15px;
            padding: 15px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            border-radius: 8px;
        }
        .card img {
            width: 100%;
            border-radius: 8px;
        }
        .card h3 {
            margin: 10px 0;
        }
        /* Footer Styles */
        footer {
            background: #222;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: auto;
        }
        .footer-links a {
            color: #ff6b81;
            margin: 0 10px;
            text-decoration: none;
        }
        .footer-links a:hover {
            text-decoration: underline;
        }
        .social-icons {
            margin-top: 10px;
        }
        .social-icons a {
            display: inline-block;
            margin: 0 8px;
            color: white;
            font-size: 20px;
        }
    </style>
</head>
<body>

    <header>🎤 Pop Hub Wiki 🎬</header>

    <nav>
        <a href="#">Movies</a>
        <a href="#">Music</a>
        <a href="#">Celebrities</a>
        <a href="#">Trends</a>
    </nav>

    <div class="search-bar">
        <input type="text" id="search" placeholder="Search pop culture...">
    </div>

    <div class="container" id="content">
        <div class="card">
            <img src="https://via.placeholder.com/300" alt="Movie">
            <h3>Latest Movie Release</h3>
            <p>Check out the hottest new blockbuster!</p>
        </div>
        <div class="card">
            <img src="https://via.placeholder.com/300" alt="Music">
            <h3>Top Trending Song</h3>
            <p>Listen to the latest chart-topping hit!</p>
        </div>
        <div class="card">
            <img src=
