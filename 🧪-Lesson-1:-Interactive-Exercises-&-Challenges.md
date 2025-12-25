Exercise 1: Personal Greeting 👤

Description: A script that captures the user's name and age, then calculates their age for the following year. It demonstrates string input and basic integer casting.
    <img width="667" height="151" alt="Capture d’écran 2025-12-25 122108" src="https://github.com/user-attachments/assets/ca22ad83-8075-49c8-99da-8db9ac425423" />

📝 Notes on Exercise 1: Personal Greeting
1. The Default Data Type (Input behavior) ⚠️

    Observation: The input() function always returns data as a String (str), even if the user types a number.

    The Bug: Attempting to perform math directly on the input (e.g., age + 1) without conversion.

    The Error: TypeError: can only concatenate str (not "int") to str.

    Solution: Wrap the input with int() to convert it to an integer before calculation.

2. Concatenation vs. Addition ➕

    Observation: If you forget to convert to int, Python treats the + sign as a "joiner" (concatenation).

    Result: If the user enters 20, the code "20" + "1" results in "201" (text) instead of 21 (math).

    Lesson: Always distinguish between mathematical addition and string concatenation in your logic.

3. Output Formatting (F-Strings) ✨

    Observation: Using f"..." (formatted strings) is the cleanest way to embed variables inside a sentence.

    Benefit: It improves Readability and avoids messy syntax like using multiple commas or plus signs.

    Example: f"Hello {name}" is much better than "Hello " + name.

4. The Value Error (Validation) 🛑

    Observation: If a user types a word (e.g., "twenty") when the program expects a number, the program crashes.

    The Error: ValueError: invalid literal for int() with base 10.

    Documentation: "The int() function strictly expects numeric characters; any other input will terminate the script execution."

     <img width="708" height="406" alt="Capture d’écran 2025-12-25 122812" src="https://github.com/user-attachments/assets/58986051-bbe2-42b1-8409-4ef65fe3d9bd" />
