# AgeSorter

A Java console app that sorts people into **custom age groups**. Create groups with their own age ranges, add profiles, and AgeSorter automatically places each person in the right group and re-sorts everyone whenever the groups or ages change.

Built as the final project for my self-study lesson on the **Java Collections Framework**.

---

## Features

- **Create age groups** with a name and an age range (for example, *Teens: 13–19*).
- **Add profiles** with a name and age; each profile is placed into the matching group automatically.
- **Groupless list:** profiles that don't fit any group are kept in a separate "Groupless" list instead of being lost.
- **Automatic re-sorting:** adding a group, removing a group, changing a group's range, or changing a profile's age re-sorts every profile into the correct group.
- **Remove** profiles and groups, and **change** profile ages and group ranges.
- **Input validation:**
    - Group ranges can't overlap with existing groups.
    - Ages must be between 0 and 200.
    - A group's start age must be lower than its end age.
    - No duplicate profile or group names.
    - A group must exist before profiles can be added.
- **Error handling:** invalid menu choices and non-number input are caught and the user is asked again instead of the program crashing.

---

## Java Concepts Used

| Concept | Where it's used |
|---------|-----------------|
| **HashMap** | Maps each `Group` to the `ArrayList` of profiles inside it |
| **HashSet** | Stores group names, and detects overlapping age ranges between groups |
| **ArrayList** | Holds the profiles in each group and the Groupless list |
| **Static nested classes** | `AgeSorter.Profile` and `AgeSorter.Group` |
| **Custom exceptions** | `ChoiceOutOfBoundsException` for invalid menu choices |
| **Exception handling** | `try/catch` for `InputMismatchException` and other input errors |
| **Enhanced for loops, switch statements, Scanner** | Menus, searching and user input |
| **OOP** | Encapsulated fields with getters and validation methods |

---

## Project Structure

```
AgeSorter/
├── Main.java                              # Entry point: menus and user input
├── AgeSorter.java                         # Core logic: groups, profiles, sorting, validation
│                                          #   (includes the Profile and Group classes)
└── Exceptions/
    └── ChoiceOutOfBoundsException.java    # Custom exception for invalid menu choices
```

---

## How to Run

### Requirements
- **JDK 8 or newer** (`java -version` to check)

### Option 1: IDE (IntelliJ IDEA / VS Code)
1. Clone the repository and open the folder in your IDE.
2. Run `Main.java`.

### Option 2: Command Line / PowerShell
From the project folder:

```bash
javac -encoding UTF-8 Main.java AgeSorter.java Exceptions/ChoiceOutOfBoundsException.java
java Main
```

**Windows tip:** if the menu borders show up as `?` or strange symbols, run `chcp 65001` first to switch the terminal to UTF-8.

---

## How to Use

1. **Create a group first** (option 4), for example *Kids*, from 0 to 12.
2. **Create profiles** (option 1) by entering a name and age. Each one is sorted into its group automatically.
3. Use the other options to **remove** profiles or groups, or **change** ages and group ranges. AgeSorter re-sorts everyone after each change.

```
╔══════════════════════════════════════════════════════╗
║ 1. Create Profile          4. Create Group           ║
║ 2. Remove Profile          5. Remove Group           ║
║ 3. Change Profile Age      6. Change Group Range     ║
╚══════════════════════════════════════════════════════╝
```

---

## Author

**Christ Aerjil C. Dampog**, Computer Information Systems student at Finger Lakes Community College
GitHub: [@KirisutoK](https://github.com/KirisutoK)