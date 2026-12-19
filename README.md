# Ex.06 Design of a Standard Calculator
## Date: 19/12/2026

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
```
index.html

<!DOCTYPE html>
<html>
<head>
    <title>My Calculator</title>
    <link rel="stylesheet" href="styles.css">
</head>

<body>

    <div class="main">
        <h1>JAVASCRIPT CALCULATOR</h1>
        <h1>SARAVANA KUMAR S</h1>
        <h1>26011394</h1>

        <div class="container">

            <h1>CALCULATOR</h1>

            <input type="text" id="display" readonly>

            <div class="parent">

                <div class="child">
                    <button onclick="clearDisplay()">AC</button>
                    <button onclick="deleteLast()">DEL</button>
                    <button onclick="appendValue('%')">%</button>
                    <button onclick="appendValue('/')">/</button>
                </div>

                <div class="child">
                    <button onclick="appendValue('7')">7</button>
                    <button onclick="appendValue('8')">8</button>
                    <button onclick="appendValue('9')">9</button>
                    <button onclick="appendValue('*')">*</button>
                </div>

                <div class="child">
                    <button onclick="appendValue('4')">4</button>
                    <button onclick="appendValue('5')">5</button>
                    <button onclick="appendValue('6')">6</button>
                    <button onclick="appendValue('-')">-</button>
                </div>

                <div class="child">
                    <button onclick="appendValue('1')">1</button>
                    <button onclick="appendValue('2')">2</button>
                    <button onclick="appendValue('3')">3</button>
                    <button onclick="appendValue('+')">+</button>
                </div>

                <div class="child">
                    <button onclick="appendValue('0')">0</button>
                    <button onclick="appendValue('.')">.</button>
                    <button onclick="calculate()">=</button>
                    <button onclick="clearDisplay()">C</button>
                </div>

            </div>

        </div>

    </div>

    <script src="script.js"></script>

</body>
</html>

styles.css

body
{
    background-color: #EAF8FF;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    font-family: Arial, sans-serif;
}

/* Name and Reference */

.main
{
    text-align: center;
}

h1
{
    color: rgba(4, 4, 4, 0.2);
    font-size: 18px;
    font-weight: bold;
    letter-spacing: 1.5px;
    text-shadow: 1px 1px 2px #8BAFC4;
}

/* Calculator Box */

.container
{
    border: 6px solid #38BDF8;
    width: 290px;
    padding: 25px;
    background: linear-gradient(45deg, #071B3A, #123F73);
    border-radius: 20px;
    box-shadow: 0px 0px 20px #38BDF8;
}

/* Calculator Heading */

h1
{
    color: #FFF44F;
    text-align: center;
    font-size: 25px;
}

/* Display Screen */

input
{
    width: 90%;
    padding: 12px;
    font-size: 22px;
    border: 3px solid #FFF44F;
    border-radius: 8px;
    background-color: #EAF8FF;
    color: #071B3A;
    text-align: right;
}

/* Button Layout */

.parent
{
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-top: 15px;
}

.child
{
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

/* Calculator Buttons */

button
{
    border-radius: 8px;
    border: 3px solid #38BDF8;
    background: #FFF44F;
    color: #071B3A;
    width: 100%;
    height: 50px;
    font-size: 20px;
    font-weight: bold;
    box-shadow: 4px 4px 8px grey;
    cursor: pointer;
}

/* Hover Effect */

button:hover
{
    background-color: #38BDF8;
    color: white;
}

script.js

let display = document.getElementById("display");

function appendValue(value)
{
    display.value = display.value + value;
}

function clearDisplay()
{
    display.value = "";
}

function deleteLast()
{
    display.value = display.value.slice(0, -1);
}

function calculate()
{
    try
    {
        if (!/^[0-9+\-*/%.() ]+$/.test(display.value))
        {
            throw new Error("Invalid");
        }

        let result = Function(
            '"use strict"; return (' + display.value + ')'
        )();

        if (!Number.isFinite(result))
        {
            throw new Error("Invalid");
        }

        display.value = result;
    }
    catch
    {
        display.value = "Error";
    }
}

script.js

let display = document.getElementById("display");

function appendValue(value)
{
    display.value = display.value + value;
}

function clearDisplay()
{
    display.value = "";
}

function deleteLast()
{
    display.value = display.value.slice(0, -1);
}

function calculate()
{
    try
    {
        if (!/^[0-9+\-*/%.() ]+$/.test(display.value))
        {
            throw new Error("Invalid");
        }

        let result = Function(
            '"use strict"; return (' + display.value + ')'
        )();

        if (!Number.isFinite(result))
        {
            throw new Error("Invalid");
        }

        display.value = result;
    }
    catch
    {
        display.value = "Error";
    }
}


```

## OUTPUT:
![alt text](<CalculatorApp/Screenshot 2026-12-19 223546.png>)
![alt text](<CalculatorApp/Screenshot 2026-12-19 223859.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
