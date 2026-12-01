# C++ Module 09

Standard Template Library (STL) in **C++98** (42 Common Core).  
This module covers standard containers (`std::map`, `std::stack`, `std::vector`, `std::deque`), container-specific constraints across exercises, Reverse Polish Notation, and the Ford-Johnson merge-insert sort algorithm.

All exercises compile with `c++` using `-std=c++98` (with `-Wall -Wextra -Werror` enabled in `ex00` and `ex02`, and commented out in `ex01/Makefile`).

---

## Project Structure

```text
CPP-09/
├── en.subject .pdf
├── ex00/
│   ├── Makefile
│   ├── BitcoinExchange.hpp
│   ├── BitcoinExchange.cpp
│   ├── main.cpp
│   ├── data.csv
│   └── input.txt
├── ex01/
│   ├── Makefile
│   ├── RPN.hpp
│   ├── RPN.cpp
│   └── main.cpp
└── ex02/
    ├── Makefile
    ├── PmergeMe.hpp
    ├── PmergeMe.cpp
    └── main.cpp
```

---

## Exercises

### ex00: Bitcoin Exchange

Calculates the value of a given amount of bitcoin on a specific date using a CSV exchange rate database (`data.csv`) and an input file (`date | value` format). If an exact date is not found in the database, it falls back to the closest earlier date.

Implemented with the `BitcoinExchange` class (Orthodox Canonical Form) using `std::map<std::string, double>` (`_data_csv`):
- `extract_csv()`: loads `data.csv` into `_data_csv`.
- `parseLine()`: trims spaces/tabs, splits `date | value`, validates the `Year-Month-Day` date via `parseDate()` (using `mktime`), and validates that the value is a number between `0` and `1000` via `parseValue()`.
- `calculateBtc()`: uses `std::map::lower_bound` to look up the exchange rate for the date (or closest lower date) and outputs `<date> => <value> = <result>` with 2 decimal places.

**Build & Run:**
```bash
cd ex00
make
./btc input.txt
```

---

### ex01: Reverse Polish Notation

Evaluates a Reverse Polish Notation (RPN) mathematical expression passed as a single command-line argument. Supports single-digit operands (`0`–`9`) and the operators `+`, `-`, `*`, and `/`.

Implemented with the `RPN` class (Orthodox Canonical Form) using `std::stack<int>` (`_stack`):
- `parseRpn()`: ensures numbers do not exceed `9`, strips whitespace, checks for unauthorized characters, and validates operand/operator balance.
- `executeRpn()` and `switchOnSign()`: evaluates the expression on `_stack`, handles division by zero, and prints the result to standard output.

**Build & Run:**
```bash
cd ex01
make
./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"
./RPN "7 7 * 7 -"
./RPN "1 2 * 2 / 2 * 2 4 - +"
```

---

### ex02: PmergeMe

Sorts a sequence of positive integers passed as command-line arguments using the **Ford-Johnson** merge-insert sort algorithm with Jacobsthal insertion ordering, and compares the processing time of two different STL containers.

Implemented with the `PmergeMe` class (Orthodox Canonical Form) using `std::vector<int>` (`_stack`) and `std::deque<int>` (`_stackDeque`):
- `parsing()`: parses positive integers from the arguments into both containers and prints the `Before:` sequence.
- `sortingInserting()`, `fordJohnson()`, `jacobsthalOrder()`, `jacobsthalInserting()`: Ford-Johnson merge-insert sort for `std::vector<int>`.
- `sortingInsertingDeq()`, `fordJohnsonDeq()`, `jacobsthalOrderDeq()`, `jacobsthalInsertingDeq()`: Ford-Johnson merge-insert sort for `std::deque<int>`.
- `main.cpp` requires at least two numeric arguments, prints the `After:` sequence, and reports the elapsed time in microseconds (`us`) for both `std::vector` and `std::deque`.

**Build & Run:**
```bash
cd ex02
make
./PmergeMe 3 5 9 7 4
./PmergeMe $(shuf -i 1-100000 -n 3000 | tr "\n" " ")
```

---

## Makefile Targets

All exercises (`ex00`, `ex01`, `ex02`) provide standard Makefile rules:
- `make` / `make all`: builds the executable
- `make clean`: removes object files
- `make fclean`: removes object files and the executable
- `make re`: rebuilds from scratch

## Author
Lilian Monsat

[LinkedIn](https://www.linkedin.com/in/lilian-monsat)

## 42 School

This project was developed as part of the school's curriculum (https://42luxembourg.lu/).
