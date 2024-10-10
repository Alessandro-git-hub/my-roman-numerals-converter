# Welcome to My Roman Numerals Converter
***

## Task
The task is to implement a function that converts normal decimal numbers (up to 3000) into Roman numerals. Roman numerals use the following symbols: I, V, X, L, C, D, and M. The challenge lies in correctly mapping each decimal number to its Roman numeral equivalent, taking into account the subtractive notation used in Roman numerals (e.g., IV for 4, IX for 9).

## Description
The Roman numeral system is based on combining letters that represent values. For example:

I = 1
V = 5
X = 10
L = 50
C = 100
D = 500
M = 1000
This program solves the problem by iterating through a predefined list of Roman numeral values and building the Roman numeral string step by step. The program keeps subtracting the largest possible value from the input number until the number becomes zero, appending the corresponding Roman numeral to the result each time.

## Installation
This project doesn’t have any specific dependencies, but if it grows, it’s a good practice to include installation steps.

## Usage
You can use the Roman Numerals Converter by running the following command in your terminal:

ruby my_roman_numerals_converter.rb <number>

### The Core Team
Alessandro Poggio

<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
