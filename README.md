# New Calculator BMI

## Overview
This project is a Windows Forms C# application that calculates BMI (Body Mass Index) for both adults and children. It also includes a pounds-to-kilograms and inches-to-meters converter.

## Features
- Adult BMI calculation with category display
- Children BMI calculation with age and gender consideration
- Pounds to kilograms converter
- Inches to meters converter
- Input validation and error messages
- User-friendly interface

## Classes
- **Customer**: Stores customer first and last name
- **BMICalculator**: Calculates adult BMI
- **ChildrenBMICalculator**: Inherits from `BMICalculator` and calculates BMI for children

## How to Run
1. Open the project in Visual Studio.
2. Build the solution.
3. Run the application.
4. Enter values for height, weight, and optionally age/gender for children.
5. Click the corresponding buttons to calculate BMI or convert units.

## Notes
- Ensure all inputs are valid numbers.
- Children BMI categories differ from adults.
