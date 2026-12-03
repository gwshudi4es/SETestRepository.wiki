<html>
<body>
<!--StartFragment--><html><head></head><body><h1>2. Overall description</h1>
<h2>2.1 Product perspective</h2>
<p>The program is an independent, self-contained console application. It is not a part of a bigger system.</p>
<h3>2.1.1 System interfaces</h3>
<p>None. The program does not use other systems or services.</p>
<h3>2.1.2 User interfaces</h3>
<p>A text console menu. The user types a line and presses Enter. The screens are: the main menu, the input of the parameters, the result table and the formula information. Messages use the marks [OK] for accepted values and [!] for errors.</p>
<h3>2.1.3 Hardware interfaces</h3>
<p>A keyboard for input and a monitor for text output. No direct access to hardware.</p>
<h3>2.1.4 Software interfaces</h3>
<p>Only the standard C++ library (iostream, sstream, iomanip, cmath, limits, string). No third-party libraries.</p>
<h3>2.1.5 Communication interfaces</h3>
<p>None. The program works offline.</p>
<h3>2.1.6 Memory constraints</h3>
<p>The program keeps only four numbers of the session (a, b, step, n) and the current value of x, so the memory use is negligible.</p>
<h2>2.2 Design constraints</h2>
<h3>2.2.1 Operations</h3>
<p>The user works interactively. The program has three actions: calculate in a range, view the formula, exit.</p>
<h3>2.2.2 Site adaptation requirements</h3>
<p>None. The program does not depend on the place of use. Numbers are entered with a decimal point.</p>
<h2>2.3 Product functions</h2>
<p>The functions of the product for the user: input of the range, step and n with validation; calculation of the piecewise function; table of the results; information about the formula. The functions of the program code and the requirements that they implement are in the table below.</p>

Function in the code | Description | Requirements
-- | -- | --
main() | Shows the main menu, reads the choice and starts the chosen action or exits. | FR-1.1 - FR-1.4
readInt(int&) | Reads one line and returns true only if it contains exactly one integer. | FR-1.2, FR-2.1
readDouble(double&) | Reads one line and returns true only if it contains exactly one real number. | FR-2.1
clearInputBuffer() | Clears the input stream state and removes the rest of the current line. | FR-5.2
askRetryOrExit() | Asks "retry or exit to the main menu" and returns true for Retry, false for Exit. | FR-2.7, FR-4.4
inputParamA(double&) | Asks for the range start a and validates it. | FR-2.2
inputParamB(double, double&) | Asks for the range end b and checks b >= a. | FR-2.3
inputParamStep(double&) | Asks for the step and checks step > 0. | FR-2.4
inputParamN(int&) | Asks for the parameter n and checks n >= 5. | FR-2.5
calculateY(double, int) | Chooses the branch by x and calculates y by the formula of Variant 14. | FR-3.1 - FR-3.3
calculateFunction() | Runs the input of all parameters, the loop over x, prints the result table and the retry question. | FR-2.6, FR-3.4, FR-4.1 - FR-4.4
showFormulaInfo() | Shows the formula text and the constraints and waits for Enter. | FR-5.1, FR-5.2


<h2>2.4 User characteristics</h2>
<p>The user is a student or a teacher who can work with a console: type a number and press Enter. No knowledge of programming is needed, but the user should know the formula and the meaning of the parameters.</p>
<h2>2.5 Constraints, assumptions and dependencies</h2>
<ul>
<li>The program is made for one formula, Variant 14.</li>
<li>The calculation uses the type double. Very big results can overflow (see known issue K-3).</li>
<li>The program is built with Visual Studio (C++) and runs in a Windows console.</li>
<li>Reading and saving data from and to files is required by the methodical recommendation, but is planned and not implemented yet (FR-6.1, FR-6.2).</li>
</ul></body></html><!--EndFragment-->
</body>
</html>