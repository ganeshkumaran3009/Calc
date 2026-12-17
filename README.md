# Ex.06 Design of a Standard Calculator
## Date: 11 Nov 2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
## index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            background-color: white;
            text-align: center;
            padding-top: 30px;
        }

        h1 {
            font-size: 40px;
        }

        input {
            width: 280px;
            padding: 8px;
            font-size: 20px;
            margin: 12px;
        }

        button {
            font-size: 20px;
            padding: 10px 15px;
            margin: 5px;
            cursor: pointer;
        }

        h2 {
            font-size: 28px;
        }
    </style>
</head>

<body>

    <h1>Simple Calculator</h1>

    <input type="number" id="num1"
           placeholder="Enter first number">

    <br>

    <input type="number" id="num2"
           placeholder="Enter second number">

    <br><br>

    <button onclick="calculate('+')">+</button>
    <button onclick="calculate('-')">-</button>
    <button onclick="calculate('')"></button>
    <button onclick="calculate('/')">/</button>

    <h2>Result: <span id="result"></span></h2>

    <script>
        function calculate(op) {
            let a = parseFloat(
                document.getElementById("num1").value
            );

            let b = parseFloat(
                document.getElementById("num2").value
            );

            let result;

            if (isNaN(a) || isNaN(b)) {
                result = "Enter valid numbers";
            }
            else if (op === '+') {
                result = a + b;
            }
            else if (op === '-') {
                result = a - b;
            }
            else if (op === '*') {
                result = a * b;
            }
            else if (op === '/') {
                result = b === 0
                    ? "Cannot divide by zero"
                    : a / b;
            }

            document.getElementById("result")
                .innerText = result;
        }
    </script>

</body>
</html>s
```
## OUTPUT:
![alt text](image.png)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
