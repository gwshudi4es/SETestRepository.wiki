# 2. Overall description

## 2.1 Product perspective

The program is an independent, self-contained console application. It is not a part of a bigger system.

### 2.1.1 System interfaces

None. The program does not use other systems or services.

### 2.1.2 User interfaces

A text console menu. The user types a line and presses Enter. The screens are: the main menu, the input of the parameters, the result table and the formula information. Messages use the marks [OK] for accepted values and [!] for errors.

### 2.1.3 Hardware interfaces

A keyboard for input and a monitor for text output. No direct access to hardware.

### 2.1.4 Software interfaces

Only the standard C++ library (iostream, sstream, iomanip, cmath, limits, string). No third-party libraries.

### 2.1.5 Communication interfaces

None. The program works offline.

### 2.1.6 Memory constraints

The program keeps only four numbers of the session (a, b, step, n) and the current value of x, so the memory use is negligible.

## 2.2 Design constraints

### 2.2.1 Operations

The user works interactively. The program has three actions: calculate in a range, view the formula, exit.

### 2.2.2 Site adaptation requirements

None. The program does not depend on the place of use. Numbers are entered with a decimal point.

## 2.3 Product functions

The functions of the product for the user: input of the range, step and n with validation; calculation of the piecewise function; table of the results; information about the formula. The functions of the program code and the requirements that they implement are in the table below.

| Function in the code | Description | Requirements |
| --- | --- | --- |
| `main()` | Shows the main menu, reads the choice and starts the chosen action or exits. | FR-1.1 - FR-1.4 |
| `readLine()` | Reads one line from the keyboard. Throws runtime_error if the input is closed. | FR-2.1 |
| `readInt(int&)` | Reads one line and returns true only if it contains exactly one integer. | FR-1.2, FR-2.1 |
| `parseDouble(string, string)` | Converts a line to a real number. Throws invalid_argument with the given message if the line is not exactly one number. | FR-2.1, FR-2.2 |
| `parseInt(string, string)` | Converts a line to an integer. Throws invalid_argument with the given message if the line is not exactly one integer. | FR-1.2, FR-2.1, FR-2.5 |
| `checkRange(double, double)` | Throws invalid_argument if b < a. | FR-2.3 |
| `checkStep(double)` | Throws invalid_argument if step <= 0. | FR-2.4 |
| `checkN(int)` | Throws invalid_argument if n < 5. | FR-2.5 |
| `checkValidParams(double, double, double, int)` | Checks all four parameters together. | FR-2.6 |
| `askRetryOrExit()` | Asks "retry or exit to the main menu" and returns true for Retry, false for Exit. | FR-2.7, FR-4.4 |
| `inputParamA(double&)` | Asks for the range start a and validates it. | FR-2.2 |
| `inputParamB(double, double&)` | Asks for the range end b and checks b >= a. | FR-2.3 |
| `inputParamStep(double&)` | Asks for the step and checks step > 0. | FR-2.4 |
| `inputParamN(int&)` | Asks for the parameter n and checks n >= 5. | FR-2.5 |
| `isFirstBranch(double)` | Returns true if x < -4 (with the tolerance 1e-9), so x = -4 belongs to the second branch. | FR-3.1 |
| `calculateY(double, int)` | Chooses the branch by x and calculates y by the formula of Variant 14. | FR-3.1 - FR-3.3 |
| `calculateRange(double, double, double, int)` | Checks the parameters and calculates the rows for x = a + k * step. Returns the rows as a vector. | FR-3.4 |
| `printResults(rows)` | Prints the result table with the branch of every row and the end message. | FR-4.1 - FR-4.3 |
| `calculateFunction()` | Runs the input of all parameters, calls calculateRange() and printResults(), asks the retry question. | FR-2.6, FR-4.4 |
| `showFormulaInfo()` | Shows the formula text and the constraints and waits for one Enter. | FR-5.1, FR-5.2 |

## 2.4 User characteristics

The user is a student or a teacher who can work with a console: type a number and press Enter. No knowledge of programming is needed, but the user should know the formula and the meaning of the parameters.

## 2.5 Constraints, assumptions and dependencies

- The program is made for one formula, Variant 14.
- The calculation uses the type double. Very big results can overflow (see known issue K-3).
- The program is built with Visual Studio (C++) and runs in a Windows console.
- Reading and saving data from and to files is required by the methodical recommendation, but is planned and not implemented yet (FR-6.1, FR-6.2).