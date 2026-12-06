<div align="center">

# 🧮 Web-Based Calculator

### Simple. Fast. Interactive.

A lightweight web-based calculator built using HTML, CSS, JavaScript, and jQuery to perform everyday mathematical calculations through an intuitive user interface.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white)

![GitHub stars](https://img.shields.io/github/stars/SantoshM09/Calculator?style=flat-square)
![GitHub forks](https://img.shields.io/github/forks/SantoshM09/Calculator?style=flat-square)
![GitHub last commit](https://img.shields.io/github/last-commit/SantoshM09/Calculator?style=flat-square)
![GitHub repo size](https://img.shields.io/github/repo-size/SantoshM09/Calculator?style=flat-square)

[Explore Repository](https://github.com/SantoshM09/Calculator) · [Report Bug](https://github.com/SantoshM09/Calculator/issues) · [Request Feature](https://github.com/SantoshM09/Calculator/issues)

</div>

---

## 📌 Project Overview

Web-Based Calculator is an interactive frontend application designed to perform basic mathematical operations directly within a web browser.

The application provides a simple calculator interface with numerical buttons, arithmetic operators, dynamic expression evaluation, and instant result display.

This project demonstrates practical knowledge of frontend development, JavaScript programming, jQuery event handling, DOM manipulation, and mathematical expression processing.

The application operates entirely on the client side without requiring a backend server or database.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| ➕ Addition | Add numerical values |
| ➖ Subtraction | Calculate the difference between numbers |
| ✖️ Multiplication | Multiply numerical values |
| ➗ Division | Perform division operations |
| 🔢 Decimal Support | Perform calculations using decimal numbers |
| ⚡ Instant Results | Display results immediately after evaluation |
| 🧹 Clear Function | Reset the current expression and display |
| 🔄 Continuous Calculation | Continue calculations using the previous result |
| ⚠️ Error Handling | Display an error message for invalid expressions |
| 🎨 Interactive Interface | Simple and intuitive calculator layout |
| 🚀 Client-Side Processing | No backend server or database required |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Calculator structure and input buttons |
| CSS3 | Styling, layout, and visual presentation |
| JavaScript | Arithmetic logic and expression evaluation |
| jQuery 3.4.1 | Event handling and DOM manipulation |
| Git | Version control |
| GitHub | Source code management |

---

## 📂 Project Structure

```text
Calculator/
│
├── index.html       # Calculator interface
├── style.css        # Application styling
├── script.js        # Calculator functionality
└── README.md        # Project documentation
```

### File Description

| File | Description |
|------|-------------|
| `index.html` | Defines the calculator display, numerical buttons, and operators |
| `style.css` | Controls the appearance and layout of the calculator |
| `script.js` | Handles button events, mathematical expressions, results, and errors |
| `README.md` | Provides project documentation and setup instructions |

---

## ⚙️ Application Workflow

```mermaid
flowchart TD
    A[Launch Calculator] --> B[Display Calculator Interface]
    B --> C[User Clicks Button]
    C --> D{Button Type}
    D -->|Number or Operator| E[Update Expression]
    D -->|Clear| F[Reset Display]
    D -->|Equals| G[Evaluate Expression]
    E --> H[Update Display]
    G --> I{Evaluation Successful?}
    I -->|Yes| J[Display Result]
    I -->|No| K[Display Error]
    F --> C
    H --> C
    J --> C
    K --> C
```

---

## 🏗️ Application Architecture

```mermaid
flowchart LR
    A[User] --> B[HTML Interface]
    B --> C[jQuery Event Handler]
    C --> D[JavaScript Calculation Logic]
    D --> E[Expression Evaluation]
    E --> F[Result Display]
    G[CSS Styling] --> B
```

The application follows a client-side architecture consisting of three main layers:

- **Presentation Layer:** HTML and CSS provide the calculator interface.
- **Interaction Layer:** jQuery captures button clicks and updates the display.
- **Logic Layer:** JavaScript processes mathematical expressions and handles results.

---

## 🚀 Getting Started

Follow these instructions to run the project on your local machine.

### Prerequisites

- A modern web browser
- Git (optional)
- Visual Studio Code (recommended)
- Internet connection to load jQuery from its CDN

### Step 1: Clone the Repository

```bash
git clone https://github.com/SantoshM09/Calculator.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Calculator
```

### Step 3: Open the Project

```bash
code .
```

### Step 4: Run the Application

Open the `index.html` file directly in your web browser.

Alternatively, use the Live Server extension in Visual Studio Code:

1. Install the Live Server extension.
2. Right-click on `index.html`.
3. Select **Open with Live Server**.
4. Start using the calculator.

No additional package installation or backend configuration is required.

---

## 🎮 How to Use

1. Open the calculator in your web browser.
2. Click the numerical buttons to enter a number.
3. Select an arithmetic operator.
4. Enter the next number.
5. Click the `=` button to calculate the result.
6. Continue calculating using the displayed result.
7. Click the `C` button to reset the calculator.

---

## 📊 Example Calculations

| Operation | Input | Expected Output |
|-----------|-------|-----------------|
| Addition | 25 + 15 | 40 |
| Subtraction | 50 - 20 | 30 |
| Multiplication | 12 * 5 | 60 |
| Division | 100 / 4 | 25 |
| Decimal Calculation | 5.5 + 2.5 | 8 |
| Multiple Operations | 10 + 5 * 2 | 20 |
| Invalid Expression | 5 + | Error |

---

## 💡 Core Technical Concepts

This project demonstrates the practical implementation of:

- JavaScript variables and expressions
- Functions and conditional statements
- Arithmetic operators
- jQuery selectors
- Click event handling
- DOM manipulation
- Dynamic display updates
- Mathematical expression evaluation
- Exception handling using try-catch
- Client-side application development
- Separation of structure, styling, and logic

---

## 🧠 How the Calculator Works

The calculator maintains the current mathematical expression in a JavaScript variable.

Whenever a user clicks a numerical button or arithmetic operator, its value is appended to the expression and displayed on the screen.

When the equals button is clicked, JavaScript evaluates the expression and displays the result.

If the expression is invalid, exception handling displays an error message.

The clear button resets both the stored expression and the calculator display.

---

## ⚠️ Current Limitations

- The application supports basic arithmetic operations only.
- Keyboard input and individual digit deletion are not yet implemented.
- Calculation history is not stored.
- The current implementation uses JavaScript's `eval()` function for expression evaluation.
- jQuery is loaded through an external CDN.

For future development, a dedicated mathematical expression parser can replace `eval()` to improve security and input validation.

---

## 🎯 Learning Outcomes

Through the development of this project, I gained practical experience in:

- Building interactive frontend applications.
- Implementing mathematical logic using JavaScript.
- Handling user interactions using jQuery.
- Updating HTML elements dynamically.
- Managing application state.
- Implementing basic exception handling.
- Separating application structure, styling, and functionality.
- Organizing source code using Git and GitHub.

---

## 🔮 Future Enhancements

- [ ] Add keyboard input support.
- [ ] Implement backspace and delete functionality.
- [ ] Add dark and light mode.
- [ ] Improve mobile responsiveness.
- [ ] Introduce calculation history.
- [ ] Store calculation history using localStorage.
- [ ] Add percentage and square root operations.
- [ ] Implement scientific calculator functionality.
- [ ] Add memory functions.
- [ ] Replace eval() with a secure expression parser.
- [ ] Add automated unit tests.
- [ ] Improve accessibility.
- [ ] Deploy the application using GitHub Pages.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature/new-feature
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push the branch.

```bash
git push origin feature/new-feature
```

5. Open a Pull Request.

---

## 👨‍💻 Author

### M. Santosh Kumar

B.Tech — Computer Science and Engineering (AI & ML)

Aspiring Python Backend Developer and AI-powered Full Stack Developer, passionate about building practical applications, solving problems, and exploring modern software development technologies.

[![GitHub](https://img.shields.io/badge/GitHub-SantoshM09-181717?style=for-the-badge&logo=github)](https://github.com/SantoshM09)

---

<div align="center">

### ⭐ Support This Project

If you find this project useful or interesting, consider giving it a star.

**Every great developer starts with small projects and continuous learning.**

Made with ❤️ by M. Santosh Kumar

</div>
