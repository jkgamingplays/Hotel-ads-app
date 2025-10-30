<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hotel Rating App</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f0f0f0;
            margin: 0;
            padding: 0;
        }
        header {
            background: #0077cc;
            color: white;
            padding: 20px;
            text-align: center;
        }
        section {
            margin: 20px;
            padding: 20px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        button {
            background: #28a745;
            color: white;
            border: none;
            padding: 10px 15px;
            margin: 5px 0;
            border-radius: 5px;
            cursor: pointer;
        }
        input[type="email"] {
            padding: 8px;
            width: 200px;
            margin-right: 10px;
            border-radius: 5px;
            border: 1px solid #ccc;
        }
        .error {
            color: red;
        }
    </style>
</head>
<body>
    <header>
        <h1>💥 Hotel Rating App 💥</h1>
    </header>

    <!-- Section 1: Hotel Ratings -->
    <section id="hotel-rating">
        <h2>🏨 Rate Hotels & Earn!</h2>
        <p>Search for hotels and rate them 5 stars to earn commission.</p>
        <button id="searchHotelBtn">🔍 Search Hotel</button>
        <button id="rateHotelBtn">⭐ Rate 5 Stars</button>
        <p id="commissionEarned">Commission Earned: £0.00</p>
    </section>

    <!-- Section 2: Customer Service & Finance -->
    <section id="customer-service">
        <h2>📞 Customer Service & Finance</h2>
        <p>Ask questions about deposits, withdrawals, or reset your work account.</p>
        <button id="askQuestionBtn">💬 Ask a Question</button>
        <button id="resetAccountBtn">🔄 Reset Account</button>
    </section>

    <!-- Section 3: Withdrawals -->
    <section id="withdrawals">
        <h2>💰 Withdrawals</h2>
        <p>Frozen Balance: £0.00</p>
        <p class="error" id="withdrawError">If an error has occurred, it will show here.</p>
        <input type="email" id="paypalEmail" placeholder="Enter PayPal Email">
        <button id="withdrawBtn">💸 Withdraw</button>
    </section>

</body>
</html>
