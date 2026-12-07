Number Systems Lab
About
Number Systems Lab is an educational website that helps users learn and practice conversions between decimal, binary, and hexadecimal number systems.

The website is designed to show not only the final conversion result, but also the steps used to perform the conversion.
Features
- Convert numbers between decimal, binary, and hexadecimal.
- Choose the original number system (radix) before converting.
- View binary and hexadecimal conversion results.
- See repeated-division steps used during conversions.
- See positional expansion for binary and hexadecimal inputs.
- Save successful conversions in session history.
- Clear the saved conversion history.
- Learn how binary, decimal, and hexadecimal number systems work.
- Practice converting decimal numbers to binary.
- Check practice answers and receive feedback.
- Generate a new practice problem.
Pages
Home
Introduces the Number Systems Lab and explains the supported number systems.
Converter
Allows users to enter a number, select its original number system, and convert it. The page also displays the conversion steps.
Learn
Provides explanations and examples for:
- Binary place values
- Decimal to binary conversion
- Decimal to hexadecimal conversion
- Binary and hexadecimal relationships
- Converting other bases to decimal
Practice
Provides decimal-to-binary practice problems. Users can enter an answer, check it, and receive feedback.
History
Displays successful conversions saved during the current session. Users can also clear the history.
Number Systems
Number System	Base	Digits
Binary	2	0, 1
Decimal	10	0–9
Hexadecimal	16	0–9, A–F


Binary values may be displayed with the 0b prefix and hexadecimal values with the 0x prefix. These prefixes identify the number's base; they are not additional digits in the converted value.
Technology
The website is built with:
- Python
- Drafter
- Python dataclasses
The application uses a State dataclass to keep track of the current input, selected base, conversion results, conversion history, and practice question.

A separate Conversion dataclass stores successful conversion records.
Main Routes
- / — Home
- /home — Home
- /converter — Converter
- /convert_number — Process a conversion
- /history — Conversion history
- /clear_history — Clear conversion history
- /learn — Learning page
- /practice — Practice page
- /new_practice — Generate a new practice problem
- /check_answer — Check a practice answer
Running the Project
The main Python file contains the website code, tests, site settings, and Drafter server setup.

To run the project locally, make sure Python and the required course dependencies are installed, then run the Python file with the Drafter environment used for the course.
Testing
The project includes unit tests for conversion helpers, validation, conversion routes, history behavior, practice behavior, and page routes.

The tests cover examples such as:
- Decimal 10 → Binary 1010
- Decimal 255 → Hexadecimal FF
- Binary 1010 → Decimal 10
- Hexadecimal FF → Decimal 255
- Invalid binary values
- Invalid hexadecimal values
- Empty input
- Practice answer checking
- Creating a new practice question
Project Purpose
The goal of Number Systems Lab is to make number-system conversions easier to understand by combining a working converter with explanations, worked examples, conversion traces, and practice problems.
Disclosure: AI was used to make this website.

Here is the link of a video explaining how the website works and the code:
https://drive.google.com/file/d/1lVDmfmllYuA1h9unkU4_bdWqqQx97ntr/view?usp=sharing


Author
Soumil Ghosh
