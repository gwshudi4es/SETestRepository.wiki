# Traceability

## Priority scale

Every functional requirement has a priority. The priority shows how important the requirement is for the program and in which order the requirements must be implemented and tested. The scale has three levels.

| Rank | Priority | Meaning | Rule for choosing |
| --- | --- | --- | --- |
| 1 | High | Essential. Without it the program does not work or gives a wrong result. | Must be implemented in the first version of the program and tested first. |
| 2 | Medium | Important. The program works without it, but it becomes less safe or less convenient. | Implemented after all High requirements. A defect is fixed in the same iteration. |
| 3 | Low | Desirable. A small convenience or a planned extension. | Implemented when High and Medium requirements are done. Can be moved to a next iteration. |

Number of requirements on every level:

| Priority | Requirements | Count |
| --- | --- | --- |
| High | FR-1.1, FR-1.2, FR-1.4, FR-2.1 - FR-2.7, FR-3.1 - FR-3.4, FR-4.1 | 15 |
| Medium | FR-1.3, FR-4.2, FR-4.4, FR-5.1 | 4 |
| Low | FR-4.3, FR-5.2, FR-6.1, FR-6.2 | 4 |
| Total | | 23 |

## Requirements, priorities and functions

The table connects every functional requirement with its priority, the iteration, the issue of the GitHub project and the function of the code. The column Tests shows the unit test class of the project Unit_Test (Iteration 5, Lab 5) or the manual console check.

| Requirement | Priority | Iteration (Lab) | Issue | Function in the code | Status | Tests |
| --- | --- | --- | --- | --- | --- | --- |
| FR-1.1 Display of the main menu | High | Lab 2 | #13 | main() | Implemented | Manual console check |
| FR-1.2 Reading of the menu choice | High | Lab 2 | #13 | readInt(), parseInt(), main() | Implemented | ParseIntTests |
| FR-1.3 Handling of an invalid menu choice | Medium | Lab 2 | #13 | main() | Implemented | Manual console check |
| FR-1.4 Exit from the program | High | Lab 2 | #13 | main() | Implemented | Manual console check |
| FR-2.1 Reading of numbers line by line | High | Lab 2 | #11 | readLine(), parseDouble(), parseInt() | Implemented | ParseDoubleTests, ParseIntTests |
| FR-2.2 Input of the range start a | High | Lab 1, Lab 2 | #6, #11 | inputParamA(), parseDouble() | Implemented | ParseDoubleTests |
| FR-2.3 Input of the range end b | High | Lab 1, Lab 2 | #6, #11 | inputParamB(), checkRange() | Implemented | CheckParamsTests |
| FR-2.4 Input of the step | High | Lab 1, Lab 2 | #6, #11 | inputParamStep(), checkStep() | Implemented | CheckParamsTests |
| FR-2.5 Input of the parameter n | High | Lab 1, Lab 2 | #6, #11 | inputParamN(), checkN() | Implemented | ParseIntTests, CheckParamsTests |
| FR-2.6 Order of the input and validation of every parameter | High | Lab 1, Lab 2 | #6, #11 | calculateFunction(), checkValidParams() | Implemented | CheckParamsTests |
| FR-2.7 Retry or exit after an invalid input | High | Lab 1, Lab 2 | #6, #11 | askRetryOrExit() | Implemented | Manual console check |
| FR-3.1 Selection of the branch of the formula | High | Lab 1, Lab 2, Lab 5 | #6, #7, #10, #24 | isFirstBranch(), calculateY(), calculateRange() | Implemented | IsFirstBranchTests |
| FR-3.2 Calculation of the first expression (x < -4) | High | Lab 1, Lab 2 | #6, #10 | calculateY() | Implemented | CalculateYTests |
| FR-3.3 Calculation of the second expression (x >= -4) | High | Lab 1, Lab 2 | #6, #10 | calculateY() | Implemented | CalculateYTests |
| FR-3.4 Tabulation of the function over the range | High | Lab 1, Lab 2, Lab 5 | #7, #12, #24 | calculateRange(), calculateFunction() | Implemented | CalculateRangeTests |
| FR-4.1 Format of the result table | High | Lab 2 | #12, #13 | printResults() | Implemented | Manual console check |
| FR-4.2 Branch label in every row | Medium | Lab 2 | #12 | printResults() | Implemented | Manual console check |
| FR-4.3 Message about the end of the calculation | Low | Lab 2 | #12 | printResults() | Implemented | Manual console check |
| FR-4.4 Retry or exit after the calculation | Medium | Lab 2 | #13 | calculateFunction(), askRetryOrExit() | Implemented | Manual console check |
| FR-5.1 Display of the formula information | Medium | Lab 2 | #13, #18 | showFormulaInfo() | Implemented | Manual console check |
| FR-5.2 Return from the formula information | Low | Lab 2, Lab 5 | #13, #25 | showFormulaInfo(), readLine() | Implemented | Manual console check |
| FR-6.1 Input of the data from a file | Low | Lab 1 | - | Not implemented | Planned (not implemented yet) | - |
| FR-6.2 Saving of the results to a file | Low | Lab 1 | - | Not implemented | Planned (not implemented yet) | - |

## Issues of the project

| Issue | Title | Iteration |
| --- | --- | --- |
| #5 | Analyze formula and model the domain (epic) | Iteration 1 |
| #6 | Analyze formula and define constraints | Iteration 1 |
| #7 | Draw Activity diagram | Iteration 1 |
| #8 | Draw Use Case diagram | Iteration 1 |
| #9 | Implement console application in C++ (epic) | Iteration 2 |
| #10 | Implement calculateY | Iteration 2 |
| #11 | Implement input validation | Iteration 2 |
| #12 | Implement tabulation and output table | Iteration 2 |
| #13 | Design wireframe and main menu | Iteration 2 |
| #14 | Set up project tracking (epic) | Iteration 3 |
| #15 | Create repository, labels and milestones | Iteration 3 |
| #16 | Create epics and subtasks | Iteration 3 |
| #17 | Push code and create task branch | Iteration 3 |
| #18 | Formula description in showFormulaInfo() does not match calculateY() (Bug, fixed by Pull request #19) | Iteration 2 |
| #20 | Write Software Requirements Specification (epic) | Iteration 4 |
| #21 | Choose SRS pattern | Iteration 4 |
| #22 | Fill in SRS sections | Iteration 4 |
| #23 | Write detailed requirement descriptions | Iteration 4 |
| #24 | Wrong branch near x = -4 because of accumulated rounding error (Bug, fixed by Pull request #30) | Iteration 5 |
| #25 | Formula info screen needs Enter pressed twice (Bug, fixed by Pull request #30) | Iteration 5 |
| #26 | Refactor and test the code (epic) | Iteration 5 |
| #27 | Refactor into functions and add exception handling | Iteration 5 |
| #28 | Write unit tests | Iteration 5 |
| #29 | Fix bugs found by tests | Iteration 5 |