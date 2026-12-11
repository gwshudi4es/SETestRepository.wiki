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

The table connects every functional requirement with its priority, the iteration, the issue of the GitHub project and the function of the code. The column Tests is filled in Iteration 5 (Lab 5), when unit tests are written.

| Requirement | Priority | Iteration (Lab) | Issue | Function in the code | Status | Tests |
| --- | --- | --- | --- | --- | --- | --- |
| FR-1.1 Display of the main menu | High | Lab 2 | #13 | main() | Implemented | Lab 5 |
| FR-1.2 Reading of the menu choice | High | Lab 2 | #13 | readInt(), main() | Implemented | Lab 5 |
| FR-1.3 Handling of an invalid menu choice | Medium | Lab 2 | #13 | main() | Implemented | Lab 5 |
| FR-1.4 Exit from the program | High | Lab 2 | #13 | main() | Implemented | Lab 5 |
| FR-2.1 Reading of numbers line by line | High | Lab 2 | #11 | readDouble(), readInt() | Implemented | Lab 5 |
| FR-2.2 Input of the range start a | High | Lab 1, Lab 2 | #6, #11 | inputParamA() | Implemented | Lab 5 |
| FR-2.3 Input of the range end b | High | Lab 1, Lab 2 | #6, #11 | inputParamB() | Implemented | Lab 5 |
| FR-2.4 Input of the step | High | Lab 1, Lab 2 | #6, #11 | inputParamStep() | Implemented | Lab 5 |
| FR-2.5 Input of the parameter n | High | Lab 1, Lab 2 | #6, #11 | inputParamN() | Implemented | Lab 5 |
| FR-2.6 Order of the input and validation of every parameter | High | Lab 1, Lab 2 | #6, #11 | calculateFunction() | Implemented | Lab 5 |
| FR-2.7 Retry or exit after an invalid input | High | Lab 1, Lab 2 | #6, #11 | askRetryOrExit() | Implemented | Lab 5 |
| FR-3.1 Selection of the branch of the formula | High | Lab 1, Lab 2 | #6, #7, #10 | calculateY(), calculateFunction() | Implemented. Defect K-1 (see section 3.7) | Lab 5 |
| FR-3.2 Calculation of the first expression (x < -4) | High | Lab 1, Lab 2 | #6, #10 | calculateY() | Implemented | Lab 5 |
| FR-3.3 Calculation of the second expression (x >= -4) | High | Lab 1, Lab 2 | #6, #10 | calculateY() | Implemented | Lab 5 |
| FR-3.4 Tabulation of the function over the range | High | Lab 1, Lab 2 | #7, #12 | calculateFunction() | Implemented. Defect K-1 (see section 3.7) | Lab 5 |
| FR-4.1 Format of the result table | High | Lab 2 | #12, #13 | calculateFunction() | Implemented | Lab 5 |
| FR-4.2 Branch label in every row | Medium | Lab 2 | #12 | calculateFunction() | Implemented | Lab 5 |
| FR-4.3 Message about the end of the calculation | Low | Lab 2 | #12 | calculateFunction() | Implemented | Lab 5 |
| FR-4.4 Retry or exit after the calculation | Medium | Lab 2 | #13 | calculateFunction(), askRetryOrExit() | Implemented | Lab 5 |
| FR-5.1 Display of the formula information | Medium | Lab 2 | #13, #18 | showFormulaInfo() | Implemented | Lab 5 |
| FR-5.2 Return from the formula information | Low | Lab 2 | #13 | showFormulaInfo(), clearInputBuffer() | Implemented. Defect K-2 (see section 3.7) | Lab 5 |
| FR-6.1 Input of the data from a file | Low | Lab 1 | - | Not implemented | Planned (not implemented yet) | Lab 5 |
| FR-6.2 Saving of the results to a file | Low | Lab 1 | - | Not implemented | Planned (not implemented yet) | Lab 5 |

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