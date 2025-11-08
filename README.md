# Personalized Coffee Order System

## Program Overview

This program is a **Personalized Coffee Order System** designed to demonstrate Object-Oriented Programming (OOP) principles. The system accepts a customer's name, desired coffee type, and size, and then calculates an estimated preparation time based on the size. The core functionality is encapsulated within a single class, `CoffeeOrder`, which manages the input data, performs the calculation, and generates a personalized, formatted order summary.

| Component | Description |
| :--- | :--- |
| **System** | Personalized Coffee Order System |
| **Input** | Customer Name, Coffee Type, Size (Small, Medium, Large) |
| **Output** | Personalized Order Summary with Estimated Preparation Time |
| **Language** | Python (OOP Style) |

## Development Environment

The program was developed using the following environment and tools:

*   **Programming Language:** Python 3.11
*   **IDE/Editor:** VS Code (Simulated)
*   **Tools:** Standard Python interpreter

## Implementation Process

The system was implemented using a single class, `CoffeeOrder`, to adhere to OOP principles.

### 1. Class Definition and Initialization (`__init__`)

*   The `CoffeeOrder` class was defined to represent the core entity of the system.
*   The `__init__` method was created to accept the three required inputs: `customer_name`, `coffee_type`, and `size`.
*   Input validation was immediately implemented in `__init__` to ensure the `size` is one of the allowed values (`small`, `medium`, `large`). A `ValueError` is raised for invalid sizes.
*   Inputs are cleaned up (e.g., `title()` for names, `lower()` for size) to ensure consistent data storage.

### 2. Logic Encapsulation (Preparation Time Calculation)

*   A private method, `_calculate_prep_time()`, was created to encapsulate the business logic for determining the preparation time.
*   Class-level constants (`PREP_TIME_BASE` and `SIZE_MULTIPLIER`) were used to define the base time (2 minutes) and the size-based multipliers (1, 1.5, 2) for maintainability and clarity.
*   The method calculates the time by multiplying the base time by the corresponding size multiplier.

### 3. Output Generation (`generate_order_summary`)

*   The public method `generate_order_summary()` was implemented to serve as the system's output function.
*   It calls the private calculation method to get the preparation time.
*   It uses an f-string to construct a clear, multi-line, and personalized summary, including the customer's name, order details, and the calculated preparation time.

### 4. Main Execution Block

*   A `main()` function was created to handle user interaction (input via `input()`) and error handling (using a `try...except` block).
*   The `CoffeeOrder` object is instantiated within the `try` block, and its `generate_order_summary()` method is called to produce the final output.

## Testing & Debugging

Two sample test runs were conducted to verify both successful execution and proper error handling.

### Test Run 1: Successful Order

This test verifies the system's core functionality with valid inputs.

| Input Field | Value |
| :--- | :--- |
| **Name** | Alice |
| **Coffee Type** | Latte |
| **Size** | Large |

**Output:**
Welcome to the Personalized Coffee Order System!
Enter your name: Renzy Cerezo
Enter coffee type (e.g., Latte, Cappuccino): Cappuccino
Enter size (Small, Medium, Large): Medium

Enter size (Small, Medium, Large): Medium

--- Coffee Order Summary ---
Customer: Renzy Cerezo
Order: Medium Cappuccino
Estimated Preparation Time: 3.0 minutes

Thank you, Renzy Cerezo! Your Cappuccino is being prepared.
Please wait approximately 3.0 minutes.
----------------------------

### Test Run 2: Invalid Input (Error Handling)
**Output:**
Welcome to the Personalized Coffee Order System!
Enter your name: Bob
Enter coffee type (e.g., Latte, Cappuccino): Espresso
Enter size (Small, Medium, Large): Extra-Large

[ERROR] Invalid input: Invalid size 'Extra-Large'. Must be one of: small, medium, large

### Initial Error:
During the initial development, the size validation was not case-insensitive, meaning an input of "Medium" would fail because the internal logic expected "medium".
### Fix:
The size input is now converted to lowercase using .lower() within the __init__ method before validation and storage. This ensures that inputs like "Small", "MEDIUM", or "large" are all correctly processed. The error handling was also wrapped in a try...except ValueError block in the main function to provide a user-friendly error message instead of crashing the program.


