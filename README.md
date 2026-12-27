# Lolipop

A collection of Java programming assignments and practice exercises ("Java Assignment questions continuation") organized into date-based packages inside an Eclipse JavaSE-21 project.

## Tech Stack

- **Language:** Java (JavaSE-21, `source=21`, `targetPlatform=21`, `compliance=21`)
- **IDE / Project Format:** Eclipse JDT (`.project`, `.classpath`, `.settings/org.eclipse.jdt.core.prefs`)
- **Module System:** Java Platform Module System (`module Lolipop` in `Lolipop/src/module-info.java`)
- **Dependencies:** Standard Java SE 21 library only (`java.util.*`, etc.) — no external third-party dependencies

## Project Structure

```text
Lolipop/
├── .classpath
├── .gitignore
├── .project
├── .settings/
│   ├── org.eclipse.core.resources.prefs
│   └── org.eclipse.jdt.core.prefs
└── src/
    ├── module-info.java
    ├── Sample/      # Basic array helpers and sample classes (Book, Demo, Demo2)
    ├── May14/       # Classes, static members, and library/employee models
    ├── May15/       # Object modeling and getters/setters (Bag, Branch, drivers)
    ├── May16/       # OOP exercises (ATM simulation, Box, Circle/Circles, Order)
    ├── May17/       # Student model and utility/driver classes
    ├── May21/       # Object composition (Mobile and Battery)
    ├── June3/       # String manipulation & filtering (ReverseString, Vowels, bannedWords, Pen)
    ├── June4/       # String algorithms & validation (CheckOTP, LongestWord, ReverseWordsInString, palindrome)
    ├── June5/       # String grouping & rotation checks (GroupStringBasedOnLength, CHeckIfStringIsRotated, wordsStartingWithChar, test)
    ├── June10/      # Email string processing & matrix traversal (checkMail, emailCheck, spiralMatrix)
    ├── June13/      # Custom exception handling (AgeException, AgeExceptionDriver)
    └── June14/      # Sorting (Comparable/Comparator) & custom exceptions (Laptop, Shoe, drivers & comparators)
```

## Programs & Topics Covered

- **OOP Fundamentals & Composition (`Sample`, `May14`, `May15`, `May16`, `May17`, `May21`):**
  - Classes, constructors, getters/setters, static counters (`May14.LibrarySystem` / `LibraryMember`), and object composition (`May21.Mobile` with `Battery`).
  - Interactive console ATM menu (`May16.ATMDriver`) for deposits and PIN-checked withdrawals.
- **Strings & Arrays (`June3`, `June4`, `June5`, `June10`):**
  - String reversal, vowel counting, banned-word detection, palindrome checking, OTP digit validation (`June4.CheckOTP`), longest-word search, string rotation checks, and grouping strings by length with `TreeMap` (`June5.GroupStringBasedOnLength`).
  - Email domain checks/replacements (`June10.checkMail`, `emailCheck`) and spiral order traversal of a 2D matrix (`June10.spiralMatrix`).
- **Exception Handling & Sorting (`June13`, `June14`):**
  - Custom exception `AgeException` validated in `June13.AgeExceptionDriver`.
  - `LaptopDriver` and `ShoeDriver` demonstrating `Arrays.sort`, `Comparator` implementations (`BrandComparator`, `BrandShoeComparator`, `ColorShoeComparator`, `TypeShoeComparator`), and custom validation exceptions (`ShoeBrandException`, `ShoeColorException`, `ShoePriceException`, `ShoeTypeException`).

## Setup & Running

### Option 1: Eclipse IDE
1. Clone the repository:
   ```bash
   git clone https://github.com/Sanjay3005v/Lolipop.git
   ```
2. Open Eclipse IDE (configured with **JavaSE-21**).
3. Select **File → Import → General → Existing Projects into Workspace** and choose the `Lolipop/` directory.
4. Open any driver or program class containing a `main` method (for example, `May16/ATMDriver.java`, `June10/spiralMatrix.java`, or `June14/ShoeDriver.java`) and choose **Run As → Java Application**.

### Option 2: Command Line (JDK 21)
Compile the module sources into `Lolipop/bin` and run a specific entry point:

```bash
# Compile (from repository root)
javac -d Lolipop/bin Lolipop/src/module-info.java Lolipop/src/*/*.java

# Run an example program (e.g. June14.ShoeDriver)
java --module-path Lolipop/bin -m Lolipop/June14.ShoeDriver
```
