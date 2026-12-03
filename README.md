# Ex.No:06 JavaScript Calculator
## Date: 24-11-2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
....
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Simple Calculator</title>
    <style>

body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ffe4ec, #fff1f5, #ffd6e7);
}

.calc {
    width: 320px;
    padding: 25px;
    border-radius: 25px;
    background: #fff0f5;
    box-shadow: 0 15px 35px rgba(219, 112, 147, 0.25);
    border: 1px solid #ffd6e7;
}


h1 {
    text-align: center;
    color: #8b445c;
    font-size: 24px;
    margin-bottom: 20px;
}


#cal {
    width: 100%;
    height: 65px;
    box-sizing: border-box;
    border: 1px solid #f3c5d5;
    border-radius: 15px;
    background: #fffafc;
    color: #5c3043;
    font-size: 28px;
    text-align: right;
    padding: 15px;
    margin-bottom: 18px;
    box-shadow: inset 0 2px 5px rgba(219, 112, 147, 0.1);
}


.row {
    display: flex;
    gap: 10px;
    margin-bottom: 10px;
}


.row input[type="button"] 
{
    flex: 1;
    height: 60px;
    border: 1px solid #f3c5d5;
    border-radius: 15px;
    background: #fff9fb;
    color: #704253;
    font-size: 22px;
    font-weight: bold;
    box-shadow: 0 4px 6px rgba(219, 112, 147, 0.15)
}

.row input[type="button"] 
{
    background: #ffe4ec;
    transform: translateY(-2px);
}
.row input[value="+"],
.row input[value="-"],
.row input[value="*"],
.row input[value="/"]
{
    background: #f8a8c4;
    color: #54283b;
    border: none;
}

.row input[value="+"],
.row input[value="-"],
.row input[value="*"],
.row input[value="/"]
{
    background: #f48fb1;
}

.row input[value="="]
{
    background: #ec78a5;
    color: white;
    border: none;
}

.row input[value="="]:hover
 {
    background: #e45d91;
}

.row input[value="c"] 
{
    background: #f5bfd2;
    color: #6b354a;
}

.row input[value="c"] 
{
    background: #f3a6c2;
}

</style>
</head>
<body>
    <div class="calc">
        <h1> SIMPLE CALCULATOR </h1>
        <input type="text" id="cal">
        <div class="row">
            <input type="button" value="1" onclick="cal.value+='1'">
            <input type="button" value="2" onclick="cal.value+='2'">
            <input type="button" value="3" onclick="cal.value+='3'">
            <input type="button" value="+" onclick="cal.value+='+'">
        </div>
        <div class="row">
            <input type="button" value="4" onclick="cal.value+='4'">
            <input type="button" value="5" onclick="cal.value+='5'">
            <input type="button" value="6" onclick="cal.value+='6'">
            <input type="button" value="-" onclick="cal.value+='-'">
        </div>
        <div class="row">
            <input type="button" value="7" onclick="cal.value+='7'">
            <input type="button" value="8" onclick="cal.value+='8'">
            <input type="button" value="9" onclick="cal.value+='9'">
            <input type="button" value="*" onclick="cal.value+='*'">
        </div>
        <div class="row">
            <input type="button" value="0" onclick="cal.value+='0'">
            <input type="button" value="=" onclick="cal.value = eval(cal.value)">
            <input type="button" value="C" onclick="cal.value=''">
            <input type="button" value="/" onclick="cal.value+='/'">
        </div>
    </div>
</body>
</html>
....

## OUTPUT
![alt text](<Screenshot (21).png>)
![alt text](<Screenshot (23).png>)
![alt text](<Screenshot (24).png>)

## RESULT
Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
