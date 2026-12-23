
<!DOCTYPE html>
<html>
<head>
    <title>My Tech Blog</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
        }

        /* Header */
        header {
            background-color: #2589df;
            color: white;
            text-align: center;
            padding: 35px;
            height: 120px;
            font-size: 24px;
        }

        /* Navigation */
        nav {
            display: flex;
            background-color: #1765b9;
            height: 65px;
        }

        nav a {
            color: white;
            text-decoration: none;
            text-align: center;
            padding: 20px;
            flex: 1;
            border: 1px solid white;
        }

        /* Main Content */
        .container {
            display: flex;
            height: 495px;
        }

        .content {
            width: 70%;
            padding: 25px 20px;
            border: 1px solid black;
        }

        .sidebar {
            width: 30%;
            background-color: #e1f1fc;
            padding: 25px;
            text-align: center;
            border: 1px solid black;
        }

        /* Footer */
        footer {
            background-color: #2589df;
            color: white;
            text-align: center;
            height: 118px;
            padding: 15px;
        }
    </style>
</head>

<body>

    <header>
        My Tech Blog
    </header>

    <nav>
        <a href="#">Home</a>
        <a href="#">Articles</a>
        <a href="#">Tutorials</a>
        <a href="#">Contact</a>
    </nav>

    <div class="container">

        <div class="content">
            Latest Article: Understanding the CSS Box Model
        </div>

        <div class="sidebar">
            Recent Posts: Floats, Media Queries
        </div>

    </div>

    <footer>
        Copyright © 2026 www.mysite.com
    </footer>

</body>
</html>
