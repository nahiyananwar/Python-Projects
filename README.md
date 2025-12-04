# Python Basic Projects

A collection of beginner-friendly Python projects demonstrating various programming concepts, from basic arithmetic to game logic and external library usage.

## 📂 Project Structure

| Project File | Description |
| :--- | :--- |
| `calculator.py` | A simple calculator performing addition, subtraction, multiplication, and division. |
| `currency_converter.py` | Converts amounts between EUR, CAD, and GBP using fixed exchange rates. |
| `dice_rolling_game.py` | Simulates rolling two dice, tracking the number of rolls. |
| `emoji_converter.py` | Converts text emoticons (like `:)`) into emojis. |
| `hangman_game.py` | A classic Hangman game where you guess fruit names within limited chances. |
| `number_calling.py` | Converts numeric input (e.g., `12`) into its English word representation (e.g., `Twelve`). |
| `number_guessing_game.py` | A game where you guess a randomly generated number within a user-defined range. |
| `qr_code_generator.py` | Generates QR codes from text or URLs with customizable colors. |
| `rock_paper_scissor_game.py` | Rock, Paper, Scissors game featuring both Player vs. Computer and Player vs. Player modes. |

## 🚀 Getting Started

### Prerequisites

Make sure you have Python installed. Some projects require external libraries. You can install them using pip:

```bash
pip install qrcode pwinput pillow
```

*Note: `Pillow` is a dependency for `qrcode` to generate images.*

### Running the Projects

Navigate to the directory and run any script using Python:

```bash
python <script_name>.py
```

**Example:**
```bash
python calculator.py
```

## 🛠️ Project Details

### 1. Calculator (`calculator.py`)
A command-line calculator that takes two numbers and an operator selection to perform basic arithmetic.

### 2. Currency Converter (`currency_converter.py`)
Supports conversion between **Euro (EUR)**, **Canadian Dollar (CAD)**, and **British Pound (GBP)**.
-   **Features**: Input validation, fixed exchange rates.

### 3. Dice Rolling Game (`dice_rolling_game.py`)
Simulates rolling a pair of 6-sided dice.
-   **Features**: Asks user for the number of rolls and displays the result for each die.

### 4. Emoji Converter (`emoji_converter.py`)
A simple script that replaces specific text patterns with emojis.
-   **Usage**: Type a sentence like "I am happy :)" and it converts to "I am happy 😊".

### 5. Hangman Game (`hangman_game.py`)
Guess the secret fruit name letter by letter.
-   **Features**: Visual progress display, limited chances based on word length, replay option.

### 6. Number Calling (`number_calling.py`)
Takes a list of numbers as input and prints them out in English words.
-   **Example**: Input `10, 25` -> Output `Ten Twenty-Five`.

### 7. Number Guessing Game (`number_guessing_game.py`)
-   **Setup**: User defines the Lower and Upper bounds.
-   **Gameplay**: Guess the random number within 7 attempts. Provides "Too High" or "Too Low" hints.

### 8. QR Code Generator (`qr_code_generator.py`)
Creates a QR code image from user input.
-   **Customization**: Prompts for foreground and background colors.
-   **Output**: Saves the image with a custom filename.

### 9. Rock Paper Scissors (`rock_paper_scissor_game.py`)
-   **Modes**:
    -   **Solo**: Play against the computer.
    -   **Dual**: Player vs. Player (uses `pwinput` to hide choices).
-   **Features**: Best of N rounds, statistics tracking (wins/losses/draws).
