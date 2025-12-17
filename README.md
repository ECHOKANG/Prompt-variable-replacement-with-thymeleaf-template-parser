# 提示词变量赋值工具 (Prompt Variable Assignment Tool)

A web-based tool for parsing and evaluating Thymeleaf expressions, supporting conditionals, function calls, and multiple variable formats.

## Features

- **Variable Detection**: Automatically detects variables in multiple formats: `{{variable}}`, `{variable}`, `${variable}`
- **Thymeleaf Expression Support**: Parses and executes Thymeleaf expressions like `th:if` and `th:unless`
- **String Functions**: Handles Thymeleaf string functions:
  - `#strings.contains(variable, 'text')` - Checks if a string contains another string
  - `#strings.equals(variable, 'text')` - Compares two strings for equality
  - `#strings.isEmpty(variable)` - Checks if a string is empty or null
- **Real-time Variable Input**: Automatically generates input fields for detected variables
- **Instant Preview**: Shows parsed results immediately after processing
- **Responsive Design**: Works on desktop and mobile devices

## Technologies Used

- **HTML5**: Semantic markup structure
- **Tailwind CSS**: Utility-first CSS framework for styling
- **JavaScript**: Core functionality for variable detection and expression parsing
- **Font Awesome**: Icon library for UI elements

## Quick Start

1. **Clone or download the repository**
   ```bash
   git clone https://github.com/yourusername/thymeleaf-expression-tool.git
   ```

2. **Open the application**
   - Simply open `index.html` in a web browser
   - Or serve it with a local server for better functionality
   ```bash
   python -m http.server 8000
   ```
   - Then visit `http://localhost:8000` in your browser

3. **Start using the tool**
   - Enter text with variables in the "原始文本" (Original Text) field
   - Fill in values for detected variables in the left panel
   - Click "执行替换" (Process Replacement) to see results

## Usage Examples

### Basic Variable Replacement

**Input:**
```
Hello, {{name}}! Today is {{date}}.
```

**Variables:**
- `name`: John Doe
- `date`: 2024-01-15

**Output:**
```
Hello, John Doe! Today is 2024-01-15.
```

### Thymeleaf Conditions

**Input:**
```
[# th:if="${#strings.contains(flightStatus, 'delayed')}"]
Your flight has been delayed.
[/]
[# th:unless="${#strings.contains(flightStatus, 'delayed')}"]
Your flight is on time.
[/]
```

**Variables:**
- `flightStatus`: On time

**Output:**
```
Your flight is on time.
```

### Complex Scenario

**Input:**
```
Dear {{passengerName}},

[# th:if="${#strings.contains(flightChangeInfo, 'cancelled')}"]
We regret to inform you that your flight {{flightNumber}} has been cancelled.
[/]
[# th:unless="${#strings.contains(flightChangeInfo, 'cancelled')}"]
Your flight {{flightNumber}} is scheduled to depart on time.
[/]

Thank you for choosing our airline.
```

**Variables:**
- `passengerName`: Jane Smith
- `flightNumber`: ABC123
- `flightChangeInfo`: No changes

**Output:**
```
Dear Jane Smith,

Your flight ABC123 is scheduled to depart on time.

Thank you for choosing our airline.
```

## Project Structure

```
.
├── index.html          # Main application file
├── README.md          # Project documentation
└── localhost-1765955658128.log  # Server log (generated automatically)
```

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

## License

MIT License - Feel free to use this project for personal or commercial purposes.

## Contributing

Contributions are welcome! If you have suggestions for improvements or bug fixes, please open an issue or submit a pull request.
