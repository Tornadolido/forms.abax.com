# forms.abax.com

#subdomain takeover by Tornado

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Security Awareness Lab</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f2f4f8;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
        }

        .login-box {
            background: white;
            padding: 30px;
            width: 320px;
            border-radius: 12px;
            box-shadow: 0 5px 20px #0002;
            text-align: center;
        }

        input {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            box-sizing: border-box;
            border: 1px solid #ccc;
            border-radius: 6px;
        }

        button {
            width: 100%;
            padding: 12px;
            background: #2563eb;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }

        .notice {
            color: #777;
            font-size: 12px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

<div class="login-box">
    <h2>Security Awareness Lab</h2>
    <p>Simulated login exercise</p>

    <form id="loginForm">
        <input type="text"
               placeholder="Test username"
               required>

        <input type="password"
               placeholder="Dummy password"
               required>

        <button type="submit">Simulate Login</button>
    </form>

    <p id="message"></p>

    <div class="notice">
        Authorized training simulation only.
        No credentials are transmitted or stored.
    </div>
</div>

<script>
document.getElementById("loginForm")
.addEventListener("submit", function(event) {
    event.preventDefault();

    document.getElementById("message").innerHTML =
        "Training simulation complete!<br>" +
        "Never enter credentials on suspicious websites.";

    this.reset();
});
</script>

</body>
</html>
