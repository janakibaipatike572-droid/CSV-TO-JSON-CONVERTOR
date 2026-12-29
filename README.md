# Python CSV to JSON Converter

## Description

A command-line application built using Python that converts
CSV files into formatted JSON files. It is useful for data
transformation and application development.

## Features

- Convert CSV files into JSON
- Automatically read CSV column headers
- Generate formatted JSON output
- Support Unicode text
- Handle file errors
- Prevent overwriting existing output files
- Display the number of converted records

## Technologies Used

- Python 3
- csv module
- json module
- pathlib module

## Project Structure

```text
python-csv-to-json-converter/
├── main.py
├── students.csv
├── README.md
└── .gitignore
```

## Installation

1. Download or clone the repository.
2. Install Python 3.
3. Open the project folder.
4. Run the program.

```bash
python main.py
```

No external libraries are required.

## How to Use

1. Prepare a CSV file with column headers.
2. Run the Python program.
3. Enter the input CSV file path.
4. Enter a new output JSON file path.
5. Open the generated JSON file.

## Example Output

```text
=== CSV to JSON Converter ===
Enter CSV file path: students.csv
Enter JSON file path: students.json
Conversion successful!
Records converted: 3
Output file: students.json
```

## Input Format

```csv
Name,Age,Course
Ravi,20,Python
Anita,21,Java
Priya,19,HTML
```

## Applications

- Data transformation
- CSV data processing
- Preparing data for applications
- Python automation
- Beginner data engineering projects

## Future Improvements

- JSON to CSV conversion
- Graphical user interface
- Batch file conversion
- Automatic data type detection
- Data validation

## Author

Your Name
