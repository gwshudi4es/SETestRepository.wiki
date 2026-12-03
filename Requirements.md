<html>
<body>
<!--StartFragment--><html><head></head><body><h1>3. Specific requirements</h1>
<h2>3.1 External interface requirements</h2>

ID | Interface | Requirement
-- | -- | --
EI-1 | Console | The program reads from the standard input and writes to the standard output. Every input is a whole line finished with Enter.
EI-2 | Hardware interface | A standard keyboard for the input and a monitor for the text output. No direct access to hardware is required.
EI-3 | Software interface | The program uses only the C++ standard library (C++14 or higher). No third-party libraries and no databases.
EI-4 | Communication interface | The program is self-contained and works without a network.

</body></html><!--EndFragment-->
</body>
</html># 3. Specific requirements

## 3.1 External interface requirements

| ID | Interface | Requirement |
| --- | --- | --- |
| EI-1 | Console | The program reads from the standard input and writes to the standard output. Every input is a whole line finished with Enter. |
| EI-2 | Hardware interface | A standard keyboard for the input and a monitor for the text output. No direct access to hardware is required. |
| EI-3 | Software interface | The program uses only the C++ standard library (C++14 or higher). No third-party libraries and no databases. |
| EI-4 | Communication interface | The program is self-contained and works without a network. |

## 3.2 Functional requirements

Every functional requirement is connected with the issues of the GitHub project (the column Source in section 3.2.1) and with the function of the code that implements it (the row Implemented by). The tables of this section give a short overview; **section 3.2.1 gives the full description of every requirement.**

### Main menu and navigation

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| [[FR-1.1](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-11-display-of-the-main-menu)](#fr-11-display-of-the-main-menu) | On start and after every finished action the program shows the main menu with three options. | Manual console check | Implemented |
| [[FR-1.2](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-12-reading-of-the-menu-choice)](#fr-12-reading-of-the-menu-choice) | The menu choice is read as a whole line and must be exactly one integer. | Manual console check | Implemented |
| [[FR-1.3](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-13-handling-of-an-invalid-menu-choice)](#fr-13-handling-of-an-invalid-menu-choice) | Wrong menu input gives an error message and the menu prompt again. | Manual console check | Implemented |
| [[FR-1.4](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-14-exit-from-the-program)](#fr-14-exit-from-the-program) | Option 3 shows a farewell message and terminates the program. | Manual console check | Implemented |

### Input of parameters

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| [[FR-2.1](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-21-reading-of-numbers-line-by-line)](#fr-21-reading-of-numbers-line-by-line) | Each parameter is read as a whole line that holds exactly one number. | Manual console check | Implemented |
| [[FR-2.2](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-22-input-of-the-range-start-a)](#fr-22-input-of-the-range-start-a) | The parameter a accepts any real number. | Manual console check | Implemented |
| [[FR-2.3](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-23-input-of-the-range-end-b)](#fr-23-input-of-the-range-end-b) | The parameter b must be a real number with b >= a. | Manual console check | Implemented |
| [[FR-2.4](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-24-input-of-the-step)](#fr-24-input-of-the-step) | The step must be a real number greater than 0. | Manual console check | Implemented |
| [[FR-2.5](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-25-input-of-the-parameter-n)](#fr-25-input-of-the-parameter-n) | The parameter n must be an integer greater than or equal to 5. | Manual console check | Implemented |
| [[FR-2.6](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-26-order-of-the-input-and-validation-of-every-parameter)](#fr-26-order-of-the-input-and-validation-of-every-parameter) | The parameters are entered in the order a, b, step, n, and each one is checked before the next. | Manual console check | Implemented |
| [[FR-2.7](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-27-retry-or-exit-after-an-invalid-input)](#fr-27-retry-or-exit-after-an-invalid-input) | After an error the user chooses to retry the same parameter or go back to the main menu. | Manual console check | Implemented |

### Calculation

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| [[FR-3.1](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-31-selection-of-the-branch-of-the-formula)](#fr-31-selection-of-the-branch-of-the-formula) | The branch depends on x: x < -4 uses the first expression, x >= -4 the second. | Reference check (see FR-3.2 and FR-3.3) | Implemented. Defect K-1 (see section 3.7) |
| [[FR-3.2](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-32-calculation-of-the-first-expression-x---4)](#fr-32-calculation-of-the-first-expression-x---4) | y = product of (j+2)x for j = -1..3, plus 3 times the sum of (12i + 1/x) for i = 3..n. | Reference check: values from the criteria | Implemented |
| [[FR-3.3](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-33-calculation-of-the-second-expression-x---4)](#fr-33-calculation-of-the-second-expression-x---4) | y = sum for i = 0..n+1 of the product for j = 1..n-3 of (i + j + i/j) squared. | Reference check: values from the criteria | Implemented |
| [[FR-3.4](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-34-tabulation-of-the-function-over-the-range)](#fr-34-tabulation-of-the-function-over-the-range) | x starts at a and grows by step while x does not exceed b. | Manual console check | Implemented. Defect K-1 (see section 3.7) |

### Output of results

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| [[FR-4.1](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-41-format-of-the-result-table)](#fr-41-format-of-the-result-table) | A framed table with the columns Step, x, y and Branch; x and y have 4 decimal places. | Manual console check | Implemented |
| [[FR-4.2](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-42-branch-label-in-every-row)](#fr-42-branch-label-in-every-row) | Every row shows which branch was used: "x < -4" or "x >= -4". | Manual console check | Implemented |
| [[FR-4.3](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-43-message-about-the-end-of-the-calculation)](#fr-43-message-about-the-end-of-the-calculation) | After the table the program prints "Calculation completed.". | Manual console check | Implemented |
| [[FR-4.4](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-44-retry-or-exit-after-the-calculation)](#fr-44-retry-or-exit-after-the-calculation) | After the table the user can start a new calculation or return to the main menu. | Manual console check | Implemented |

### Formula information

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| [[FR-5.1](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-51-display-of-the-formula-information)](#fr-51-display-of-the-formula-information) | Option 2 shows the formula of Variant 14 in text form and the input constraints. | Manual console check | Implemented |
| [[FR-5.2](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-52-return-from-the-formula-information)](#fr-52-return-from-the-formula-information) | After Enter the program returns to the main menu. | Manual console check | Implemented. Defect K-2 (see section 3.7) |

### Work with files (planned)

| ID | Requirement | Verification | Status |
| --- | --- | --- | --- |
| [[FR-6.1](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-61-input-of-the-data-from-a-file)](#fr-61-input-of-the-data-from-a-file) | The parameters can be read from a text file instead of the keyboard. | Not available yet | Planned (not implemented yet) |
| [[FR-6.2](https://claude.ai/chat/f26b707c-d5cb-4b80-bf71-f7fbb6ac767c#fr-62-saving-of-the-results-to-a-file)](#fr-62-saving-of-the-results-to-a-file) | The result table can be saved to a text file. | Not available yet | Planned (not implemented yet) |

### 3.2.1 Detailed requirement specifications

Every requirement below is described with the full set of parameters of the requirement template.

#### FR-1.1: Display of the main menu

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-1.1 |
| Requirement Type | Functional |
| Title | Display of the main menu |
| Description | The program shall display the main menu on start and after every finished action. The menu contains the title MAIN MENU, a short description of the program, a list of features, the hint to choose option 2 for the first time and three numbered options: 1 (Calculate function in a range [a, b]), 2 (View formula info & constraints) and 3 (Exit), followed by the prompt "Select option [1-3]: ". |
| Priority | High |
| Source | Lab 2, issue #13 |
| Rationale | The user must see which actions are available before choosing one. |
| Preconditions | The program is started, or an action (calculation, formula info) is finished. |
| Inputs | None. |
| Expected Result | The main menu and the prompt for the option are displayed. |
| Acceptance Criteria | 1. The title MAIN MENU is shown.<br>2. Three numbered options 1, 2 and 3 are shown.<br>3. The prompt "Select option [1-3]: " is shown.<br>4. After option 1 or option 2 is finished, the menu is shown again. |
| Verification | Manual console check |
| Implemented by | main() |
| Dependencies | None |
| Status | Implemented |

#### FR-1.2: Reading of the menu choice

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-1.2 |
| Requirement Type | Functional |
| Title | Reading of the menu choice |
| Description | The program shall read the menu choice as a whole line and accept it only if the line contains exactly one integer (spaces around the number are allowed). Choice 1 starts the calculation, choice 2 shows the formula info and choice 3 exits the program. |
| Priority | High |
| Source | Lab 2, issue #13 |
| Rationale | Reading the whole line prevents leftover characters from breaking the next input. |
| Preconditions | The main menu prompt is shown. |
| Inputs | One line typed at the menu prompt. |
| Expected Result | The chosen action starts. |
| Acceptance Criteria | 1. The line 1 starts the calculation (input of parameters).<br>2. The line 2 shows the formula info.<br>3. The line 3 exits the program.<br>4. The line " 2 " (with spaces) is accepted as 2.<br>5. The line 2x is not accepted as a choice (see FR-1.3). |
| Verification | Manual console check |
| Implemented by | readInt(), main() |
| Dependencies | FR-1.1 |
| Status | Implemented |

#### FR-1.3: Handling of an invalid menu choice

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-1.3 |
| Requirement Type | Functional |
| Title | Handling of an invalid menu choice |
| Description | If the line at the menu prompt is not an integer, the program shall show "[!] Error: Please, select an option between 1 and 3.". If it is an integer outside 1-3, the program shall show "[!] Error: Invalid choice. Select 1, 2, or 3.". In both cases the menu is shown again and the program keeps running. |
| Priority | Medium |
| Source | Lab 2, issue #13 |
| Rationale | A wrong key press must not stop the program or start a wrong action. |
| Preconditions | The main menu prompt is shown. |
| Inputs | Any line typed at the menu prompt. |
| Expected Result | An error message and the main menu again. |
| Acceptance Criteria | 1. The lines abc, an empty line and 2.5 give the message "Please, select an option between 1 and 3".<br>2. The lines 0, 4, 7 and -1 give the message "Invalid choice. Select 1, 2, or 3.".<br>3. After the message the menu is shown again.<br>4. The program does not terminate. |
| Verification | Manual console check |
| Implemented by | main() |
| Dependencies | FR-1.1, FR-1.2 |
| Status | Implemented |

#### FR-1.4: Exit from the program

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-1.4 |
| Requirement Type | Functional |
| Title | Exit from the program |
| Description | When the user chooses option 3, the program shall show a farewell message ("Thank You for using My program...") and terminate with exit code 0. |
| Priority | High |
| Source | Lab 2, issue #13 |
| Rationale | The user must be able to finish the work in a controlled way. |
| Preconditions | The main menu prompt is shown. |
| Inputs | The line 3. |
| Expected Result | The farewell message and the end of the program. |
| Acceptance Criteria | 1. The farewell message is displayed in a frame.<br>2. The program terminates and returns 0.<br>3. No calculation is started. |
| Verification | Manual console check |
| Implemented by | main() |
| Dependencies | FR-1.1, FR-1.2 |
| Status | Implemented |

#### FR-2.1: Reading of numbers line by line

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.1 |
| Requirement Type | Functional |
| Title | Reading of numbers line by line |
| Description | When the program asks for a, b, step or n, it shall read the whole line and accept it only if the line contains exactly one number and no other characters except spaces. The parameters a, b and step are real numbers (integer or decimal notation); the parameter n is an integer. |
| Priority | High |
| Source | Lab 2, issue #11 |
| Rationale | Letters or extra symbols in a number field would give wrong or undefined results. |
| Preconditions | The user chose option 1 and the program asks for one of the four parameters. |
| Inputs | One line typed by the user. |
| Expected Result | A valid number is accepted; any other line is rejected with an error message (FR-2.2 - FR-2.5). |
| Acceptance Criteria | 1. For a, b and step the lines -5, 2.5 and 0 are read as numbers.<br>2. The line 2w is rejected.<br>3. The line 3 4 (two numbers) is rejected.<br>4. An empty line is rejected.<br>5. For n the line 5.5 is rejected, because it is not an integer. |
| Verification | Manual console check |
| Implemented by | readDouble(), readInt() |
| Dependencies | FR-1.2 |
| Status | Implemented |

#### FR-2.2: Input of the range start a

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.2 |
| Requirement Type | Functional |
| Title | Input of the range start a |
| Description | The program shall ask "Enter range start (a): " and accept any valid real number. After a valid value it shall show "[OK] a = &lt;value&gt;". For an invalid value it shall show "[!] Error: Value of 'a' must be a valid number." and continue as described in FR-2.7. |
| Priority | High |
| Source | Lab 1, issue #6; Lab 2, issue #11 |
| Rationale | The range start is the first value of x in the table. |
| Preconditions | The user chose option 1; this is the first parameter. |
| Inputs | One line typed by the user. |
| Expected Result | The value of a is stored and confirmed. |
| Acceptance Criteria | 1. The values -5, 0 and 3.5 are accepted and confirmed with "[OK] a = ...".<br>2. The line abc is rejected with the error message.<br>3. After the rejection the retry-or-exit question is shown (FR-2.7). |
| Verification | Manual console check |
| Implemented by | inputParamA() |
| Dependencies | FR-2.1 |
| Status | Implemented |

#### FR-2.3: Input of the range end b

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.3 |
| Requirement Type | Functional |
| Title | Input of the range end b |
| Description | The program shall ask "Enter range end (b) [b >= a]: " and accept a real number that is greater than or equal to a. After a valid value it shall show "[OK] b = &lt;value&gt;". If b is less than a, it shall show "[!] Error: 'b' must be greater than or equal to 'a' (&lt;a&gt;)."; if the line is not a number, it shall show "[!] Error: Value of 'b' must be a valid number.". Then it continues as described in FR-2.7. |
| Priority | High |
| Source | Lab 1, issue #6; Lab 2, issue #11 |
| Rationale | The range [a, b] must not be empty. The value b = a is allowed and gives one row of the table. |
| Preconditions | The value of a is accepted. |
| Inputs | One line typed by the user. |
| Expected Result | The value of b is stored and confirmed. |
| Acceptance Criteria | 1. For a = -5, the values -3 and -5 are accepted.<br>2. For a = -5, the value -6 is rejected with the message that b must be greater than or equal to a.<br>3. The line abc is rejected with the "valid number" message.<br>4. After any rejection the retry-or-exit question is shown (FR-2.7). |
| Verification | Manual console check |
| Implemented by | inputParamB() |
| Dependencies | FR-2.1, FR-2.2 |
| Status | Implemented |

#### FR-2.4: Input of the step

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.4 |
| Requirement Type | Functional |
| Title | Input of the step |
| Description | The program shall ask "Enter step (step > 0): " and accept a real number that is strictly greater than 0. After a valid value it shall show "[OK] Step = &lt;value&gt;". For zero or a negative value it shall show "[!] Error: Step must be strictly greater than 0."; for a non-number it shall show "[!] Error: Step must be a valid number.". |
| Priority | High |
| Source | Lab 1, issue #6; Lab 2, issue #11 |
| Rationale | With a zero or negative step the loop over x would never reach b. |
| Preconditions | The value of b is accepted. |
| Inputs | One line typed by the user. |
| Expected Result | The value of step is stored and confirmed. |
| Acceptance Criteria | 1. The values 1, 0.5 and 0.1 are accepted.<br>2. The values 0 and -1 are rejected with the message "Step must be strictly greater than 0".<br>3. The line abc is rejected with the "valid number" message.<br>4. After any rejection the retry-or-exit question is shown (FR-2.7). |
| Verification | Manual console check |
| Implemented by | inputParamStep() |
| Dependencies | FR-2.1, FR-2.3 |
| Status | Implemented |

#### FR-2.5: Input of the parameter n

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.5 |
| Requirement Type | Functional |
| Title | Input of the parameter n |
| Description | The program shall ask "Enter parameter n (n >= 5): " and accept an integer that is greater than or equal to 5. After a valid value it shall show "[OK] n = &lt;value&gt;". For an integer less than 5 it shall show "[!] Error: 'n' must be an integer >= 5."; for a line that is not an integer it shall show "[!] Error: 'n' must be an integer.". |
| Priority | High |
| Source | Lab 1, issue #6; Lab 2, issue #11 |
| Rationale | The upper limit of the inner product in the second branch is n-3, so n must be at least 4 for the product to have terms. The project requires n > 4 (n >= 5), as defined in the Lab 1 analysis. |
| Preconditions | The value of step is accepted. |
| Inputs | One line typed by the user. |
| Expected Result | The value of n is stored and confirmed. |
| Acceptance Criteria | 1. The values 5 and 10 are accepted.<br>2. The values 4, 0 and -3 are rejected with the message "'n' must be an integer >= 5".<br>3. The values 5.5 and abc are rejected with the message "'n' must be an integer".<br>4. After any rejection the retry-or-exit question is shown (FR-2.7). |
| Verification | Manual console check |
| Implemented by | inputParamN() |
| Dependencies | FR-2.1, FR-2.4 |
| Status | Implemented |

#### FR-2.6: Order of the input and validation of every parameter

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.6 |
| Requirement Type | Functional |
| Title | Order of the input and validation of every parameter |
| Description | The program shall ask for the parameters one by one in the fixed order a, b, step, n. Each parameter shall be validated immediately after it is entered, and the next parameter shall be asked only after the previous one is accepted. The parameter b is validated using the accepted value of a. |
| Priority | High |
| Source | Lab 1, issue #6; Lab 2, issue #11 |
| Rationale | Step-by-step input shows the user exactly which value is wrong and lets him fix only that value. |
| Preconditions | The user chose option 1. |
| Inputs | Four lines typed by the user. |
| Expected Result | Four valid parameters a, b, step and n are stored. |
| Acceptance Criteria | 1. The first prompt is for a, the second for b, the third for step and the fourth for n.<br>2. If b is rejected, the program does not ask for step until b is accepted or the input is cancelled.<br>3. The calculation starts only after all four parameters are accepted. |
| Verification | Manual console check |
| Implemented by | calculateFunction() |
| Dependencies | FR-2.2 - FR-2.5 |
| Status | Implemented |

#### FR-2.7: Retry or exit after an invalid input

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.7 |
| Requirement Type | Functional |
| Title | Retry or exit after an invalid input |
| Description | After an input error the program shall ask "Do you want to retry, or exit to main menu?" with the options 1 (Retry) and 2 (Exit to the main menu). Choice 1 asks for the same parameter again, and the already accepted parameters are kept. Choice 2 cancels the input and returns to the main menu without calculation. Any other answer gives "[!] Invalid choice. Please enter 1 or 2." and the question is asked again. |
| Priority | High |
| Source | Lab 1, issue #6; Lab 2, issue #11 |
| Rationale | The user is never stuck in the input and does not lose the work after one typing mistake. |
| Preconditions | The program showed an input error message. |
| Inputs | One line with the answer 1 or 2. |
| Expected Result | Retry of the same parameter or the return to the main menu. |
| Acceptance Criteria | 1. Answer 1 asks for the same parameter again.<br>2. Answer 2 returns to the main menu and no table is printed.<br>3. Answers 3, abc and an empty line give the message "Please enter 1 or 2." and the question is shown again.<br>4. After Retry, the parameters accepted earlier are not asked again. |
| Verification | Manual console check |
| Implemented by | askRetryOrExit() |
| Dependencies | FR-2.2 - FR-2.5 |
| Status | Implemented |

#### FR-3.1: Selection of the branch of the formula

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-3.1 |
| Requirement Type | Functional |
| Title | Selection of the branch of the formula |
| Description | For every value of x the program shall choose the branch of the piecewise formula: if x < -4, the first expression is used; if x >= -4 (including x = -4), the second expression is used. |
| Priority | High |
| Source | Lab 1, issues #6 and #7; Lab 2, issue #10 |
| Rationale | The piecewise function of Variant 14 has two expressions that depend on x. |
| Preconditions | A value of x and the parameter n are available. |
| Inputs | x, n. |
| Expected Result | The first or the second expression is evaluated. |
| Acceptance Criteria | 1. For x = -5 the first expression is used.<br>2. For x = -4 the second expression is used.<br>3. For x = -3 and x = 0 the second expression is used.<br>4. The branch shown in the table (FR-4.2) is the branch that was used for the calculation. |
| Verification | Reference check (see FR-3.2 and FR-3.3) |
| Implemented by | calculateY(), calculateFunction() |
| Dependencies | None |
| Status | Implemented. Defect K-1 (see section 3.7) |

#### FR-3.2: Calculation of the first expression (x < -4)

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-3.2 |
| Requirement Type | Functional |
| Title | Calculation of the first expression (x < -4) |
| Description | For x < -4 the program shall calculate y = Π(j=-1..3) (j+2)·x + 3·Σ(i=3..n) (12·i + 1/x). |
| Priority | High |
| Source | Lab 1, issue #6; Lab 2, issue #10 |
| Rationale | This is the first expression of the Variant 14 formula. |
| Preconditions | x < -4 and n >= 5. |
| Inputs | x, n. |
| Expected Result | The value of y for the given x and n. |
| Acceptance Criteria | 1. For x = -5 and n = 5, y = -374569.8.<br>2. For x = -6 and n = 5, y = -932689.5.<br>3. For x = -5 and n = 6, y = -374354.4.<br>4. The product part is calculated for j = -1, 0, 1, 2, 3 (five factors). |
| Verification | Reference check: values from the criteria |
| Implemented by | calculateY() |
| Dependencies | FR-3.1 |
| Status | Implemented |

#### FR-3.3: Calculation of the second expression (x >= -4)

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-3.3 |
| Requirement Type | Functional |
| Title | Calculation of the second expression (x >= -4) |
| Description | For x >= -4 the program shall calculate y = Σ(i=0..n+1) Π(j=1..n-3) (i + j + i/j)². The division i/j is a real division. The value of this expression does not depend on x. |
| Priority | High |
| Source | Lab 1, issue #6; Lab 2, issue #10 |
| Rationale | This is the second expression of the Variant 14 formula. |
| Preconditions | x >= -4 and n >= 5. |
| Inputs | n (x only selects the branch). |
| Expected Result | The value of y. |
| Acceptance Criteria | 1. For n = 5 and x = -4, -3, 0 or 2, y = 39362.75.<br>2. For n = 6 and x = -3, y = 9326039.8889.<br>3. The inner product has n-3 factors and the outer sum has n+2 terms.<br>4. The result is the same for all x >= -4 with the same n. |
| Verification | Reference check: values from the criteria |
| Implemented by | calculateY() |
| Dependencies | FR-3.1 |
| Status | Implemented |

#### FR-3.4: Tabulation of the function over the range

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-3.4 |
| Requirement Type | Functional |
| Title | Tabulation of the function over the range |
| Description | The program shall calculate y for x = a, a + step, a + 2·step, ... while x <= b (with the tolerance 1e-9). The first row has x = a. If b >= a, the table has at least one row; the number of rows is floor((b - a) / step) + 1. |
| Priority | High |
| Source | Lab 1, issue #7; Lab 2, issue #12 |
| Rationale | Tabulation of the function over a range with a fixed step is the main purpose of the program. |
| Preconditions | Parameters a, b, step and n are accepted. |
| Inputs | a, b, step, n. |
| Expected Result | A sequence of pairs (x, y). |
| Acceptance Criteria | 1. For a = -5, b = -3, step = 1 and n = 5 there are three rows: x = -5, -4, -3.<br>2. For a = 0, b = 1, step = 0.5 there are three rows: x = 0, 0.5, 1.<br>3. For a = b = 2 there is one row.<br>4. For a = 0, b = 1, step = 5 there is one row (x = 0).<br>5. The value x = -4 is always calculated by the second expression (see defect K-1). |
| Verification | Manual console check |
| Implemented by | calculateFunction() |
| Dependencies | FR-2.6, FR-3.1 - FR-3.3 |
| Status | Implemented. Defect K-1 (see section 3.7) |

#### FR-4.1: Format of the result table

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-4.1 |
| Requirement Type | Functional |
| Title | Format of the result table |
| Description | The program shall print the results under the title CALCULATION RESULTS as a table with the columns Step, x, y and Branch. Rows are numbered from 1. The values of x and y are printed in fixed notation with 4 digits after the decimal point. |
| Priority | High |
| Source | Lab 2, issues #12 and #13 |
| Rationale | A uniform table makes the results easy to read and to compare. |
| Preconditions | The calculation is finished. |
| Inputs | None. |
| Expected Result | The formatted table. |
| Acceptance Criteria | 1. The header line contains Step, x, y and Branch.<br>2. The first row has number 1; the next rows have numbers 2, 3, ...<br>3. For a = -5, b = -3, step = 1, n = 5 the table is: 1, -5.0000, -374569.8000; 2, -4.0000, 39362.7500; 3, -3.0000, 39362.7500.<br>4. The table is closed with a separator line. |
| Verification | Manual console check |
| Implemented by | calculateFunction() |
| Dependencies | FR-3.4 |
| Status | Implemented |

#### FR-4.2: Branch label in every row

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-4.2 |
| Requirement Type | Functional |
| Title | Branch label in every row |
| Description | The program shall print in the column Branch the text "x < -4" for rows calculated by the first expression and "x >= -4" for rows calculated by the second expression. |
| Priority | Medium |
| Source | Lab 2, issue #12 |
| Rationale | The user can see which expression produced every value. |
| Preconditions | A row of the table is printed. |
| Inputs | None. |
| Expected Result | The label of the used branch. |
| Acceptance Criteria | 1. The row with x = -5 has the label "x < -4".<br>2. The rows with x = -4 and x = -3 have the label "x >= -4".<br>3. The label is always the branch that was used for y. |
| Verification | Manual console check |
| Implemented by | calculateFunction() |
| Dependencies | FR-3.1, FR-4.1 |
| Status | Implemented |

#### FR-4.3: Message about the end of the calculation

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-4.3 |
| Requirement Type | Functional |
| Title | Message about the end of the calculation |
| Description | After the last row the program shall print a separator line and the message "Calculation completed.". |
| Priority | Low |
| Source | Lab 2, issue #12 |
| Rationale | The user knows that all rows are printed. |
| Preconditions | All rows of the table are printed. |
| Inputs | None. |
| Expected Result | The message "Calculation completed.". |
| Acceptance Criteria | 1. The message appears after the last row.<br>2. The message appears once per calculation. |
| Verification | Manual console check |
| Implemented by | calculateFunction() |
| Dependencies | FR-4.1 |
| Status | Implemented |

#### FR-4.4: Retry or exit after the calculation

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-4.4 |
| Requirement Type | Functional |
| Title | Retry or exit after the calculation |
| Description | After the calculation the program shall ask "Do you want to retry, or exit to main menu?" (options 1 and 2, as in FR-2.7). Choice 1 starts a new input of all four parameters beginning with a. Choice 2 returns to the main menu. |
| Priority | Medium |
| Source | Lab 2, issue #13 |
| Rationale | The user can repeat the calculation with other data without restarting the program. |
| Preconditions | The result table and the message "Calculation completed." are printed. |
| Inputs | One line with the answer 1 or 2. |
| Expected Result | A new input of parameters or the main menu. |
| Acceptance Criteria | 1. Answer 1 shows the INPUT PARAMETERS screen and asks for a again.<br>2. Answer 2 shows the main menu.<br>3. Other answers give the message "Please enter 1 or 2." and the question is repeated. |
| Verification | Manual console check |
| Implemented by | calculateFunction(), askRetryOrExit() |
| Dependencies | FR-4.3, FR-2.7 |
| Status | Implemented |

#### FR-5.1: Display of the formula information

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-5.1 |
| Requirement Type | Functional |
| Title | Display of the formula information |
| Description | When the user chooses option 2, the program shall show the screen FORMULA INFORMATION with the text of both expressions of Variant 14 and the input constraints: a and b are real numbers with b >= a, step > 0, n is an integer with n >= 5. Then it shall show the prompt "Press Enter to go to the main menu...". |
| Priority | Medium |
| Source | Lab 2, issues #13; defect fix in Bug #18 |
| Rationale | The user can check the formula and the allowed values before entering the data. |
| Preconditions | The main menu prompt is shown. |
| Inputs | The line 2. |
| Expected Result | The information screen. |
| Acceptance Criteria | 1. The text for x < -4 shows Prod(j=-1..3, (j+2)\*x) + 3 \* Sum(i=3..n, 12i + 1/x).<br>2. The text for x >= -4 shows Sum(i=0..n+1, Prod(j=1..n-3, (i + j + i/j)^2)).<br>3. The three constraints are listed.<br>4. The text of the formula is the same as in the function calculateY(). |
| Verification | Manual console check |
| Implemented by | showFormulaInfo() |
| Dependencies | FR-1.2 |
| Status | Implemented |

#### FR-5.2: Return from the formula information

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-5.2 |
| Requirement Type | Functional |
| Title | Return from the formula information |
| Description | After the information screen the program shall wait for the Enter key and then return to the main menu. |
| Priority | Low |
| Source | Lab 2, issue #13 |
| Rationale | The user has time to read the information. |
| Preconditions | The formula information is displayed. |
| Inputs | The Enter key. |
| Expected Result | The main menu. |
| Acceptance Criteria | 1. The program waits until the user presses Enter.<br>2. After Enter the main menu is shown.<br>3. The Enter key has to be pressed only once (see defect K-2). |
| Verification | Manual console check |
| Implemented by | showFormulaInfo(), clearInputBuffer() |
| Dependencies | FR-5.1 |
| Status | Implemented. Defect K-2 (see section 3.7) |

#### FR-6.1: Input of the data from a file

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-6.1 |
| Requirement Type | Functional |
| Title | Input of the data from a file |
| Description | The program shall be able to read the parameters a, b, step and n from a text file chosen by the user. The values from the file shall be validated by the same rules as the keyboard input (FR-2.2 - FR-2.5). |
| Priority | Low |
| Source | Lab 1, Use Case diagram (Input from file); methodical recommendation (Individual task) |
| Rationale | The methodical recommendation requires data input from the keyboard and from a file. |
| Preconditions | The user chose to read the data from a file. |
| Inputs | The name of a text file with four values. |
| Expected Result | The parameters are read and validated. |
| Acceptance Criteria | 1. A file with valid values is read and the table is calculated.<br>2. A file with an invalid value gives an error message that names the parameter.<br>3. A missing file gives an error message and a return to the menu. |
| Verification | Not available yet |
| Implemented by | Not implemented |
| Dependencies | FR-2.2 - FR-2.5 |
| Status | Planned (not implemented yet) |

#### FR-6.2: Saving of the results to a file

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-6.2 |
| Requirement Type | Functional |
| Title | Saving of the results to a file |
| Description | The program shall be able to save the result table to a text file chosen by the user, with the same columns as on the screen. |
| Priority | Low |
| Source | Lab 1, Use Case diagram (Output result - save to file); methodical recommendation (Individual task) |
| Rationale | The methodical recommendation requires output of the results to the screen and to a file. |
| Preconditions | The calculation is finished. |
| Inputs | The name of the output file. |
| Expected Result | A text file with the table. |
| Acceptance Criteria | 1. The file contains the same rows as the table on the screen.<br>2. If the file cannot be created, the program shows an error message and continues to work. |
| Verification | Not available yet |
| Implemented by | Not implemented |
| Dependencies | FR-4.1 |
| Status | Planned (not implemented yet) |

## 3.3 Performance requirements

| ID | Requirement | Verification |
| --- | --- | --- |
| NFR-1 | The table of up to 1000 rows with n <= 20 shall appear without a noticeable delay (less than 1 second). | Measured: 1001 rows with n = 20 are calculated and printed in about 0.013 s. |

## 3.4 Logical database requirements

The program does not use a database or files. While it works, it keeps only the data of the current session in memory:

| Field | Type | Meaning |
| --- | --- | --- |
| a | double | the start of the range |
| b | double | the end of the range |
| step | double | the step of x |
| n | int | the parameter of the formula (n >= 5) |
| x | double | the current value of x in the loop |

## 3.5 Software system attributes

| ID | Attribute | Requirement | Verification |
| --- | --- | --- | --- |
| NFR-2 | Reliability | The program shall not terminate on wrong keyboard input (letters, empty lines, extra symbols, out-of-range numbers); it shall show an error message and ask again. | Manual console check: FR-1.3, FR-2.1 - FR-2.7. |
| NFR-3 | Reliability (limits of numbers) | Results are calculated with the type double. If a result is bigger than the range of double (for example x = 50, n = 100), the program prints "inf" instead of a number (known limitation K-3). | Manual console check: a = b = 50, step = 1, n = 100. |
| NFR-8 | Availability | The program is a local application: it is available whenever the user starts it and does not depend on a server or a network. | Manual check: the program starts without a network connection. |
| NFR-7 | Security | The program does not use network, files or user accounts, so there are no special security requirements. | Not applicable. |
| NFR-6 | Maintainability | The code is divided into functions with one task each (reading, validation, calculation, output) and has comments; unit tests are planned in Lab 5. | Code review; unit tests in Lab 5. |
| NFR-5 | Portability | The program is written in standard C++ (libraries iostream, sstream, iomanip, cmath, limits, string) and works in a Windows console. It shall build with Visual Studio (C++14 or higher). | Build in Visual Studio; build with g++ -std=c++17 was also checked. |
| NFR-4 | Usability | Every prompt shall show the allowed values (for example "step > 0"); confirmations use the mark [OK] and errors use the mark [!]. | Manual console check. |

## 3.6 Environment characteristics

### 3.6.1 Hardware

A personal computer that can run Windows and Visual Studio. No special requirements for the processor or the memory.

### 3.6.2 Peripherals

A keyboard and a monitor.

## 3.7 Known issues

The issues were found when the specification was checked against the real program. In the iterative model each of them is a return to the coding stage: a Bug issue is created in GitHub, the code is fixed in a separate branch, and after the fix the status of the requirement is changed to Implemented.

| ID | Affected requirements | Description | Example | Planned fix |
| --- | --- | --- | --- | --- |
| K-1 | FR-3.1, FR-3.4 | The value of x is calculated by repeated addition x += step, so the rounding error grows. Near the border x = -4 the program can choose the wrong branch. | a = -5, step = 0.1, n = 5: the 11th row is printed as x = -4.0000, but the real value is -4.0000000000000036, so the branch "x < -4" is used and y = -122450.2500 instead of 39362.7500. | Calculate x = a + k \* step for the row number k and compare the border with the tolerance 1e-9. |
| K-2 | FR-5.2 | On the formula information screen the Enter key has to be pressed twice, because clearInputBuffer() waits for the end of a line and then cin.get() waits again. | Menu option 2, then Enter: the menu does not appear until Enter is pressed one more time. | Remove the call clearInputBuffer() before cin.get() in showFormulaInfo(), because the line is already read. |
| K-3 | NFR-3 | For big x and n the products in the second branch are bigger than the range of double and the program prints "inf". | a = b = 50, step = 1, n = 100: y = inf. | Show a message that the result is too big, or limit the allowed values of n. |
| K-4 | FR-6.1, FR-6.2 | Input from a file and saving to a file are in the Use Case diagram (Lab 1) and in the methodical recommendation, but are not implemented. | - | Implement in a next iteration. |