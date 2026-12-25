// ========================================
// 1. Get HTML Elements
// ========================================

const display = document.getElementById("display");
const previous = document.getElementById("previous");
const buttons = document.querySelector(".buttons");

// ========================================
// 2. Calculator Variables
// ========================================

let currentInput = "0";
let firstOperand = null;
let operator = null;
let waitingForSecondOperand = false;
let expression = "";
let resultDisplayed = false;

// ========================================
// 3. Update Display
// ========================================

function updateDisplay() {

    display.textContent = currentInput;

    previous.textContent = expression;
}

// ========================================
// 4. Format Operator
// ========================================

function getOperatorSymbol(operation) {

    const symbols = {
        "+": "+",
        "-": "−",
        "*": "×",
        "/": "÷",
        "%": "%"
    };

    return symbols[operation];
}

// ========================================
// 5. Input Numbers
// ========================================

function inputNumber(number) {

    if (currentInput === "Error") {
        clearCalculator();
    }

    if (waitingForSecondOperand || resultDisplayed) {

        currentInput = number;

        waitingForSecondOperand = false;
        resultDisplayed = false;

    } else {

        currentInput =
            currentInput === "0"
                ? number
                : currentInput + number;
    }

    updateDisplay();
}

// ========================================
// 6. Input Decimal
// ========================================

function inputDecimal() {

    if (currentInput === "Error") {
        clearCalculator();
    }

    if (waitingForSecondOperand || resultDisplayed) {

        currentInput = "0.";
        waitingForSecondOperand = false;
        resultDisplayed = false;

    } else if (!currentInput.includes(".")) {

        currentInput += ".";
    }

    updateDisplay();
}

// ========================================
// 7. Choose Operator
// ========================================

function chooseOperator(nextOperator) {

    if (currentInput === "Error") {
        return;
    }

    const inputValue = parseFloat(currentInput);

    if (operator && waitingForSecondOperand) {

        operator = nextOperator;

        expression =
            formatNumber(firstOperand) + " " +
            getOperatorSymbol(operator);

        updateDisplay();

        return;
    }

    if (operator && !waitingForSecondOperand) {

        const result = calculate(
            firstOperand,
            inputValue,
            operator
        );

        if (!Number.isFinite(result)) {
            showError();
            return;
        }

        firstOperand = result;
        currentInput = formatNumber(result);

    } else {

        firstOperand = inputValue;
    }

    operator = nextOperator;

    expression =
        formatNumber(firstOperand) + " " +
        getOperatorSymbol(operator);

    waitingForSecondOperand = true;
    resultDisplayed = false;

    updateDisplay();
}

// ========================================
// 8. Perform Calculations
// ========================================

function calculate(first, second, operation) {

    switch (operation) {

        case "+":
            return first + second;

        case "-":
            return first - second;

        case "*":
            return first * second;

        case "/":
            return first / second;

        case "%":
            return first % second;

        default:
            return second;
    }
}

// ========================================
// 9. Format Number
// ========================================

function formatNumber(number) {

    return String(Number(number.toFixed(10)));
}

// ========================================
// 10. Calculate Result
// ========================================

function calculateResult() {

    if (
        operator === null ||
        waitingForSecondOperand ||
        currentInput === "Error"
    ) {
        return;
    }

    const secondOperand = parseFloat(currentInput);

    const firstValue = firstOperand;
    const operation = operator;

    const result = calculate(
        firstValue,
        secondOperand,
        operation
    );

    expression =
        formatNumber(firstValue) + " " +
        getOperatorSymbol(operation) + " " +
        formatNumber(secondOperand) + " =";

    if (!Number.isFinite(result)) {
        showError();
        return;
    }

    currentInput = formatNumber(result);

    firstOperand = null;
    operator = null;

    waitingForSecondOperand = true;
    resultDisplayed = true;

    updateDisplay();
}

// ========================================
// 11. Clear Calculator
// ========================================

function clearCalculator() {

    currentInput = "0";
    firstOperand = null;
    operator = null;

    waitingForSecondOperand = false;
    resultDisplayed = false;

    expression = "";

    updateDisplay();
}

// ========================================
// 12. Delete Last Digit
// ========================================

function deleteLastDigit() {

    if (currentInput === "Error") {
        clearCalculator();
        return;
    }

    if (waitingForSecondOperand || resultDisplayed) {
        return;
    }

    currentInput =
        currentInput.length > 1
            ? currentInput.slice(0, -1)
            : "0";

    if (currentInput === "-") {
        currentInput = "0";
    }

    updateDisplay();
}

// ========================================
// 13. Handle Errors
// ========================================

function showError() {

    currentInput = "Error";

    firstOperand = null;
    operator = null;

    waitingForSecondOperand = true;
    resultDisplayed = true;

    expression = "Invalid calculation";

    updateDisplay();
}

// ========================================
// 14. Button Click Events
// ========================================

buttons.addEventListener("click", function(event) {

    const button = event.target;

    if (button.tagName !== "BUTTON") {
        return;
    }

    const action = button.dataset.action;
    const value = button.dataset.value;

    switch (action) {

        case "number":
            inputNumber(value);
            break;

        case "decimal":
            inputDecimal();
            break;

        case "operator":
            chooseOperator(value);
            break;

        case "calculate":
            calculateResult();
            break;

        case "clear":
            clearCalculator();
            break;

        case "delete":
            deleteLastDigit();
            break;
    }

});

// ========================================
// 15. Keyboard Support
// ========================================

document.addEventListener("keydown", function(event) {

    const key = event.key;

    if (key >= "0" && key <= "9") {

        inputNumber(key);

    } else if (key === ".") {

        inputDecimal();

    } else if (
        ["+", "-", "*", "/", "%"].includes(key)
    ) {

        chooseOperator(key);

    } else if (key === "Enter" || key === "=") {

        event.preventDefault();
        calculateResult();

    } else if (key === "Escape") {

        clearCalculator();

    } else if (key === "Backspace") {

        deleteLastDigit();
    }

});

// ========================================
// 16. Initialize Calculator
// ========================================

updateDisplay();
