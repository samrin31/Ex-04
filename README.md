# Ex04 SIMPLE CALCULATOR - REACT PROJECT

## Date: 02/12/2026

## Name : SAMRIN T

## Reg No : 212225100042
 
## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM

## calculator.jsx :
~~~

import React, { useState } from "react";
import "./Calculator.css";

function Calculator() {
  const [display, setDisplay] = useState("");

  const handleClick = (value) => {
    setDisplay(display + value);
  };

  const clearDisplay = () => {
    setDisplay("");
  };

  const calculate = () => {
    try {
      if (!/^[0-9+\-*/.() ]+$/.test(display)) {
        setDisplay("Error");
        return;
      }

      const result = Function('"use strict"; return (' + display + ')')();
      setDisplay(String(result));
    } catch {
      setDisplay("Error");
    }
  };

  return (
    <div className="calculator">
      <h2>Simple Calculator</h2>

      <input
        type="text"
        value={display}
        readOnly
        className="display"
      />

      <div className="buttons">
        <button onClick={clearDisplay} className="clear">C</button>
        <button onClick={() => handleClick("/")}>/</button>
        <button onClick={() => handleClick("*")}>*</button>
        <button onClick={() => handleClick("-")}>-</button>

        <button onClick={() => handleClick("7")}>7</button>
        <button onClick={() => handleClick("8")}>8</button>
        <button onClick={() => handleClick("9")}>9</button>
        <button onClick={() => handleClick("+")}>+</button>

        <button onClick={() => handleClick("4")}>4</button>
        <button onClick={() => handleClick("5")}>5</button>
        <button onClick={() => handleClick("6")}>6</button>
        <button onClick={() => handleClick(".")}>.</button>

        <button onClick={() => handleClick("1")}>1</button>
        <button onClick={() => handleClick("2")}>2</button>
        <button onClick={() => handleClick("3")}>3</button>
        <button onClick={calculate} className="equal">=</button>

        <button onClick={() => handleClick("0")} className="zero">0</button>
      </div>
    </div>
  );
}

export default Calculator;

~~~

## calculator.css :
~~~

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #e8eaf6;
}

.calculator {
  width: 320px;
  margin: 60px auto;
  padding: 20px;
  background: #222;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}

.calculator h2 {
  color: white;
  text-align: center;
}

.display {
  width: 100%;
  height: 55px;
  margin-bottom: 15px;
  padding: 10px;
  font-size: 25px;
  text-align: right;
  border: none;
  border-radius: 8px;
  background: white;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

.buttons button {
  height: 55px;
  font-size: 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background: #eee;
}

.buttons button:hover {
  background: #ccc;
}

.buttons .clear {
  background: #ff5252;
  color: white;
}

.buttons .equal {
  background: #4caf50;
  color: white;
  grid-row: span 2;
  height: auto;
}

.buttons .zero {
  grid-column: span 3;
}

~~~

## App.jsx :
~~~
import React from 'react';
import Calculator from './calculator.jsx';

function App() {
  return (
    <div>
      <Calculator />
    </div>
  );
}

export default App;
~~~


## OUTPUT : 

## OUTPUT IMAGE :
<img width="1600" height="898" alt="WhatsApp Image 2026-12-02 at 2 00 41 PM" src="https://github.com/user-attachments/assets/6427ed7d-48de-4e56-8176-9bfbe3ee5c31" />

## INPUT GIVEN : 
<img width="1600" height="903" alt="WhatsApp Image 2026-12-02 at 2 00 42 PM" src="https://github.com/user-attachments/assets/42fd0c9a-0eef-4432-8a6e-7f6373813727" />

## RESULT IMAGE : 
<img width="1600" height="903" alt="WhatsApp Image 2026-12-02 at 2 00 42 PM" src="https://github.com/user-attachments/assets/28fd91e5-2689-472e-a565-873de71d20f2" />



## RESULT
The program for developing a simple calculator in React.js is executed successfully.
