C++ Utility Libraries

A collection of reusable C++ utility libraries developed using Object-Oriented Programming (OOP) principles. This project provides powerful tools for string processing, date manipulation, calendar calculations, and period management.

Overview

This repository contains three interconnected libraries:

clsString │ ▼ clsDate │ ▼ clsPeriod 

Each library builds upon the previous one to provide higher-level functionality while maintaining a clean and reusable architecture.

Libraries

1\. clsString

A comprehensive string utility library that simplifies text processing and string manipulation.

Features

String length calculation.

Word counting.

Convert text to uppercase or lowercase.

Capitalize first letters of words.

Invert character case.

Count vowels and specific characters.

Count capital and small letters.

Split and join strings.

Trim whitespace.

Reverse words in a sentence.

Replace words.

Remove punctuation.

Purpose

Provides a solid foundation for text manipulation and serves as a dependency for higher-level libraries.

2\. clsDate

A complete date and calendar management library built on top of clsString.

Features

Date validation.

Leap year detection.

Date comparison.

Date formatting and parsing.

Day and month name retrieval.

Calendar generation.

Calculate date differences.

Add or subtract: 

Days

Weeks

Months

Years

Decades

Centuries

Millennia

Business day calculations.

Vacation calculations.

Age calculations.

Remaining days until: 

End of week

End of month

End of year

Purpose

Provides powerful date handling capabilities for scheduling, planning, and calendar-based applications.

Dependency

clsDate └── clsString 

3\. clsPeriod

A date range management library built on top of clsDate.

Features

Define periods using start and end dates.

Detect overlapping periods.

Compare date ranges.

Display period information.

Simplify scheduling and reservation logic.

Purpose

Designed for applications that work with date ranges such as booking systems, employee vacations, project planning, and event management.

Dependency

clsPeriod └── clsDate └── clsString 

Project Structure

. ├── clsString.h ├── clsDate.h ├── clsPeriod.h └── README.md 

Design Principles

Object-Oriented Programming (OOP)

Encapsulation

Method Overloading

Reusable Components

Static Utility Methods

Educational and Production-Ready Concepts

Example

\#include "clsString.h" #include "clsDate.h" #include "clsPeriod.h" int main() { clsDate Start("01/01/2025"); clsDate End("31/01/2025"); clsPeriod Vacation(Start, End); Vacation.Print(); return 0; } 

Requirements

C++11 or later

Visual Studio or any modern C++ compiler

Future Enhancements

Date formatting customization

Time support (Hours, Minutes, Seconds)

Time zones support

Serialization and file storage

Extended period calculations

