## Ex06 BMI Calculator
## Date: 09-12-2026
## AIM

To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS

STEP 1: Initialize React Project
Create a new React app using create-react-app.
Install React Router using:
npm install react-router-dom
STEP 2: Set Up Routing
Create routing structure with react-router-dom:

Home route (/) – Intro or Navigation
BMI Calculator route (/bmi)
Result route (/result)
STEP 3: Design the BMI Form Page
Create a form to accept Height (in cm or m) and Weight (in kg).
On form submit, navigate to the result page with entered values via URL query params or context/state.
STEP 4: Handle Input Validation
Check if height and weight are valid numbers.
Optionally, show error messages for invalid inputs.
STEP 5: Perform BMI Calculation
In the result component:
Extract height and weight from the route (URL or passed state).
Apply the BMI formula:
image​

Convert height from cm to m if needed.
STEP 6: Display Result
Show calculated BMI.
Show category based on BMI range:
Underweight, Normal, Overweight, Obese, etc.
STEP 7: Navigation Options
Provide a button to go back to the BMI form to calculate again.
STEP 8: Enhancements
Add styling using CSS or Tailwind.

## PROGRAM
App.jsx
```jsx

import React, { useState } from "react";
import "./App.css";

function App() {
  const [weight, setWeight] = useState("");
  const [height, setHeight] = useState("");
  const [bmi, setBmi] = useState(null);
  const [category, setCategory] = useState("");

  const calculateBMI = () => {
    if (weight <= 0 || height <= 0 || !weight || !height) {
      alert("Please enter valid weight and height");
      return;
    }

    const heightInMeters = height / 100;
    const result = weight / (heightInMeters * heightInMeters);

    setBmi(result.toFixed(2));

    if (result < 18.5) {
      setCategory("Underweight");
    } else if (result < 25) {
      setCategory("Normal Weight");
    } else if (result < 30) {
      setCategory("Overweight");
    } else {
      setCategory("Obese");
    }
  };

  return (
    <div className="container">
      <h1>BMI Calculator</h1>

      <div className="calculator">
        <label>Weight (kg)</label>
        <input
          type="number"
          placeholder="Enter your weight"
          value={weight}
          onChange={(e) => setWeight(e.target.value)}
        />

        <label>Height (cm)</label>
        <input
          type="number"
          placeholder="Enter your height"
          value={height}
          onChange={(e) => setHeight(e.target.value)}
        />

        <button onClick={calculateBMI}>
          Calculate BMI
        </button>

        {bmi !== null && (
          <div className="result">
            <h2>Your BMI: {bmi}</h2>
            <h3>Category: {category}</h3>
          </div>
        )}
      </div>
    </div>
  );
}

export default App;
```
App.css
```css

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #e3f2fd;
}

.container {
  text-align: center;
  padding: 40px;
}

h1 {
  color: #1565c0;
}

.calculator {
  background: white;
  width: 350px;
  margin: 30px auto;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

label {
  display: block;
  text-align: left;
  margin-top: 15px;
  font-weight: bold;
}

input {
  width: 95%;
  padding: 10px;
  margin-top: 8px;
  border: 1px solid #aaa;
  border-radius: 5px;
}

button {
  width: 100%;
  padding: 12px;
  margin-top: 20px;
  background: #1565c0;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: #0d47a1;
}

.result {
  margin-top: 20px;
  color: #2e7d32;
}
```
## OUTPUT

![alt text](image.jpeg)
## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.