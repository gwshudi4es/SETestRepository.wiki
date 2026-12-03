<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. Purpose</h1>
<p>The purpose of this document is to describe what the program <strong>Function Tabulation Program (Variant 14)</strong> shall do. The document is for the developer, the tester and the teacher who checks the work. It was written in Iteration 4 of the project (Lab 4), after the domain was modelled (Lab 1) and the first version of the program was coded (Lab 2).</p>
<h2>1.1 Definitions</h2>

Term | Meaning
-- | --
SRS | Software Requirements Specification, this document
FR | Functional requirement: what the program does
NFR | Non-functional requirement: how well the program does it (speed, reliability, portability)
Piecewise function | A function that is calculated by different expressions for different values of x
Branch | One of the two expressions of the formula: the first branch for x < -4, the second branch for x >= -4
Range [a, b] | The interval of x values, from the start a to the end b
Step | The increment of x between two rows of the table
n | The integer parameter of the formula, the upper limit of the sums and products
Row | One line of the result table: the step number, x, y and the branch
Issue / Epic / SubTask | A task in GitHub. An epic is a big task of an iteration, a subtask is one step of an epic


<h2>1.2 System overview</h2>
<p>The program asks the user for four parameters: the range start <strong>a</strong>, the range end <strong>b</strong>, the <strong>step</strong> and the integer <strong>n</strong>. For every x from a to b with the given step it calculates y by the formula of Variant 14 and prints the table with the columns Step, x, y and Branch. The program has a console menu with three options: calculate the function, view the formula and the constraints, and exit.</p>
<p>Formula of Variant 14:</p>
<p>$$
y=\begin{cases}
\displaystyle\prod_{j=-1}^{3}(j+2)\,x+3\sum_{i=3}^{n}\left(12i+\frac{1}{x}\right), &amp; x&lt;-4\\[2ex]
\displaystyle\sum_{i=0}^{n+1}\prod_{j=1}^{n-3}\left(i+j+\frac{i}{j}\right)^{2}, &amp; x\ge -4
\end{cases}
$$</p>
<p>Text form used in the program:</p>
<ul>
<li>If x &lt; -4: y = Prod(j=-1..3, (j+2)*x) + 3 * Sum(i=3..n, 12i + 1/x)</li>
<li>If x &gt;= -4: y = Sum(i=0..n+1, Prod(j=1..n-3, (i + j + i/j)^2))</li>
</ul>
<p>Input constraints: a and b are real numbers with b &gt;= a; step &gt; 0; n is an integer with n &gt;= 5.</p>
<h2>1.3 References</h2>
<ol>
<li>Methodical recommendation to Software Engineering laboratory practice, NTU "KhPI", Department of Software Engineering and Management Information Technologies, Kharkiv, 2026.</li>
<li>Reports of laboratory works 1-3 (domain modelling, coding, planning of system activities).</li>
<li>Source code and project tracking: https://github.com/gwshudi4es/SETestRepository</li>
</ol></body></html><!--EndFragment-->
</body>
</html>