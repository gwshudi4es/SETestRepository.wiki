<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Traceability</h1>
<p>The table connects every functional requirement with the iteration, the issue of the GitHub project and the function of the code. The column Tests is filled in Iteration 5 (Lab 5), when unit tests are written.</p>

Requirement | Iteration (Lab) | Issue | Function in the code | Status | Tests
-- | -- | -- | -- | -- | --
FR-1.1 Display of the main menu | Lab 2 | #13 | main() | Implemented | Lab 5
FR-1.2 Reading of the menu choice | Lab 2 | #13 | readInt(), main() | Implemented | Lab 5
FR-1.3 Handling of an invalid menu choice | Lab 2 | #13 | main() | Implemented | Lab 5
FR-1.4 Exit from the program | Lab 2 | #13 | main() | Implemented | Lab 5
FR-2.1 Reading of numbers line by line | Lab 2 | #11 | readDouble(), readInt() | Implemented | Lab 5
FR-2.2 Input of the range start a | Lab 1, Lab 2 | #6, #11 | inputParamA() | Implemented | Lab 5
FR-2.3 Input of the range end b | Lab 1, Lab 2 | #6, #11 | inputParamB() | Implemented | Lab 5
FR-2.4 Input of the step | Lab 1, Lab 2 | #6, #11 | inputParamStep() | Implemented | Lab 5
FR-2.5 Input of the parameter n | Lab 1, Lab 2 | #6, #11 | inputParamN() | Implemented | Lab 5
FR-2.6 Order of the input and validation of every parameter | Lab 1, Lab 2 | #6, #11 | calculateFunction() | Implemented | Lab 5
FR-2.7 Retry or exit after an invalid input | Lab 1, Lab 2 | #6, #11 | askRetryOrExit() | Implemented | Lab 5
FR-3.1 Selection of the branch of the formula | Lab 1, Lab 2 | #6, #7, #10 | calculateY(), calculateFunction() | Implemented. Defect K-1 (see section 3.7) | Lab 5
FR-3.2 Calculation of the first expression (x < -4) | Lab 1, Lab 2 | #6, #10 | calculateY() | Implemented | Lab 5
FR-3.3 Calculation of the second expression (x >= -4) | Lab 1, Lab 2 | #6, #10 | calculateY() | Implemented | Lab 5
FR-3.4 Tabulation of the function over the range | Lab 1, Lab 2 | #7, #12 | calculateFunction() | Implemented. Defect K-1 (see section 3.7) | Lab 5
FR-4.1 Format of the result table | Lab 2 | #12, #13 | calculateFunction() | Implemented | Lab 5
FR-4.2 Branch label in every row | Lab 2 | #12 | calculateFunction() | Implemented | Lab 5
FR-4.3 Message about the end of the calculation | Lab 2 | #12 | calculateFunction() | Implemented | Lab 5
FR-4.4 Retry or exit after the calculation | Lab 2 | #13 | calculateFunction(), askRetryOrExit() | Implemented | Lab 5
FR-5.1 Display of the formula information | Lab 2 | #13, #18 | showFormulaInfo() | Implemented | Lab 5
FR-5.2 Return from the formula information | Lab 2 | #13 | showFormulaInfo(), clearInputBuffer() | Implemented. Defect K-2 (see section 3.7) | Lab 5
FR-6.1 Input of the data from a file | Lab 1 | - | Not implemented | Planned (not implemented yet) | Lab 5
FR-6.2 Saving of the results to a file | Lab 1 | - | Not implemented | Planned (not implemented yet) | Lab 5

</body></html><!--EndFragment-->
</body>
</html>