# Ex.No:06 JavaScript Calculator
## Date:08.12.2026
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
    <html>
        <head>
            <title></title>
            <style>
                .calc{
                    height: 650px;
                    width: 400px;
                    border:solid;
                    border-color: black;
                    border-radius: 10px;
                    background-color:aqua;
                    margin: auto;
                    
        

            }
            .row{
                height: 80px;
                width:80px;
                background-color:darkgray;
                color:black;
                text-align: center;
                padding: 10px;
                margin: 5px;
                text-align:center;
                border: solid black;
                font-size: larger;
                border-width: 5px;
                border-radius: 20px;

            }
            input[type="text"] {
                height: 70px;
                width:350px;
                text-align: right;
                margin: 25px;
                font-size:30;
                border: solid black;
            }
            body{
                text-align: center;
                justify-content: center;
                
            }
            input[value="c"]{
                background-color: red;
                color:white;
                font-weight: bold;
                font-size: large;
            }
            input[value="="]{
                background-color:green;
                color:white;
                font-weight: bold;
                font-size: large;
            }
            h1{
                font-size: 30px;
                font-weight: bolder;
                font-style:oblique;
                color: rgb(30, 7, 56);
            }
            
        </style>
        <body>
            <div class="calc">
                <h1>SIMPLE CALCULATOR</h1>
                <input type="text" id="calc"><br>
                <input type="button" value="1" onclick="calc.value+='1'" class="row">
                <input type="button" value="2" onclick="calc.value+='2'" class="row">
                <input type="button" value="3" onclick="calc.value+='3'" class="row">
                <input type="button" value="+" onclick="calc.value+='+'" class="row"><br>
                <input type="button" value="4" onclick="calc.value+='4'" class="row">
                <input type="button" value="5" onclick="calc.value+='5'" class="row">
                <input type="button" value="6" onclick="calc.value+='6'" class="row">
                <input type="button" value="-" onclick="calc.value+='-'" class="row"><br>
                <input type="button" value="7" onclick="calc.value+='7'" class="row">
                <input type="button" value="8" onclick="calc.value+='8'" class="row">
                <input type="button" value="9" onclick="calc.value+='9'" class="row">
                <input type="button" value="*" onclick="calc.value+='*'" class="row"><br>
                <input type="button" value="0" onclick="calc.value+='0'" class="row">
                <input type="button" value="=" onclick="calc.value=eval(calc.value)" class="row">
                <input type="button" value="c" onclick="calc.value=''" class="row">
                <input type="button" value="/" onclick="calc.value+='/'" class="row">

                
            </div>
            
            
        </body>
        </head>

</html>


## OUTPUT
<img width="1881" height="1043" alt="Screenshot 2026-12-08 131356" src="https://github.com/user-attachments/assets/e82def1b-cb89-41f2-acbb-939dfa1d688c" />
<img width="1892" height="1062" alt="Screenshot 2026-12-08 131428" src="https://github.com/user-attachments/assets/5a2c65ae-9b5b-4b10-a391-d4ce94e859fc" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


