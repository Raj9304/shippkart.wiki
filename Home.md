<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us - ShipKart</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f3f3f3;
        }
        .header {
            background-color: #102f47;
            color: white;
            padding: 10px 0;
            text-align: center;
            position: relative; /* Ensures that child elements can be positioned within */
        }
        .logo {
            width: 150px;
            position: absolute;
            top: 10px;
            left: 10px; /* Positions the logo to the left */
        }
        .nav {
            background-color: #034f84;
            color: white;
            padding: 0 20px;
            overflow: hidden;
        }
        .nav a {
            float: left;
            color: white;
            text-align: center;
            padding: 14px 16px;
            text-decoration: none;
            font-size: 17px;
        }
        .nav a:hover {
            background-color: #ddd;
            color: black;
        }
        .main {
            padding: 20px;
        }
        .footer {
            background-color: #102f47;
            color: white;
            text-align: center;
            padding: 10px;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
      .recent-parcels-link {
    display: inline-block;
    background-color: #034f84;
    color: white;
    padding: 10px 20px;
    margin: 20px 0;
    border-radius: 5px;
    text-decoration: none;
    transition: transform 0.2s ease-in-out, box-shadow 0.2s ease-in-out;
    font-weight: bold;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
    font-size: 18px;
}

      .admin-access {
    display: inline-block;
    background-color:  #007BFF;
    color: white;
    padding: 8px 16px;
    margin: 15px 0;
    border-radius: 4px;
    text-decoration: none;
    transition: transform 0.3s ease-in-out, box-shadow 0.1s ease-in-out;
    font-weight: bold;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
    font-size: 14px;
}

.recent-parcels-link:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
}

.admin-access:hover {
    transform: translateY(-10px);
    box-shadow: 0 6px 12px rgba(0, 2, 0, 0.4);
}


    </style>
</head>
<body>

<div class="header">
    <img src="logo.png" alt="ShipKart Logo" class="logo" style="max-height: 100px; margin-left: 20px; float: left;"> <!-- Adjust max-height as needed -->
    <h1 style="margin-left: 150px; line-height: 100px;">ShipKart</h1> <!-- Adjust margin and line-height as needed -->
    <p style="margin-left: 150px;">Delivering Your Packages With Speed and Care</p>
</div>


<div class="nav">
    <a href="index.html">Home</a>
    <a href="services.html">Services</a>
    <a href="tracking.html">Tracking</a>
    <a href="contact.html">Contact</a>
</div>

<div class="main">
    <h2>Welcome to ShipKart!</h2>
    <p>We specialize in fast and reliable delivery services. Whether it's across the street or across the country, we ensure your packages are delivered on time, every time.</p>
    
    <h3>Our Services Include:</h3>
    <ul>
        <li>Same-day Delivery</li>
        <li>Overnight Shipping</li>
        <li>International Courier Services</li>
        <li>Package Tracking and Insurance</li>
    </ul>

<div style="text-align: left; margin-top: 45px;">
    <a href="home.html" class="recent-parcels-link">Your Recent Parcels</a>
</div>
<div style="text-align: right; margin-top: 50px;">
    <a href="admin.html" class="admin-access">Admininistrator</a>
</div>
    
    <p>Contact us today to learn how we can help with your delivery needs!</p>
</div>

<div class="footer">
    <p>© 2024 ShipKart Delivery. All Rights Reserved.</p>
</div>

</body>
</html>
