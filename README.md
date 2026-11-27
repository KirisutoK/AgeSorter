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

### Step 1: Install Java
You need the **Java Development Kit (JDK) 8 or newer**.

1. If you don't have it, download a free JDK from [Adoptium](https://adoptium.net/) and install it. Use the default options; on Windows, make sure **"Set JAVA_HOME"** and **"Add to PATH"** are checked.
2. Check that it worked by opening a terminal and running:
   ```bash
   java -version
   javac -version
   ```
   Both should print a version number. If you see "not recognized" or "command not found," see [Troubleshooting](#troubleshooting).

### Step 2: Download the project
Choose one:

- **With Git:**
  ```bash
  git clone https://github.com/KirisutoK/AgeSorter.git
  cd AgeSorter
  ```
- **Without Git:** on this page, click the green **Code** button → **Download ZIP**, then unzip it.

### Step 3: Run it

#### Option A: IntelliJ IDEA
1. Open IntelliJ → **File → Open** → select the **AgeSorter** folder → **OK**.
2. If IntelliJ asks for a JDK (a yellow bar at the top), click **Setup SDK** and choose the JDK you installed.
3. In the Project panel on the left, right-click **Main.java** → **Run 'Main.main()'**.
4. The program starts in the **Run** window at the bottom. Click inside it to type your choices.

#### Option B: VS Code
1. Install the **Extension Pack for Java** from the Extensions tab.
2. **File → Open Folder** → select the **AgeSorter** folder.
3. Open **Main.java** and click **Run** above the `main` method.
4. Type your choices in the **Terminal** panel at the bottom.

#### Option C: Command Line (CMD / PowerShell / Terminal)

**1. Open the command line**
- **Windows:** press the **Windows key**, type `cmd`, and press **Enter**.
- **macOS:** press **Cmd + Space**, type `Terminal`, and press **Enter**.

**2. Copy the path of the AgeSorter folder**
- **Windows:** in File Explorer, right-click the **AgeSorter** folder → **Copy as path**.
- **macOS:** in Finder, right-click the **AgeSorter** folder, hold **Option**, and click **Copy "AgeSorter" as Pathname**.

**3. Go to the folder** with `cd`, then paste the path (keep the quotes in case the path has spaces):
```bash
cd "C:\Users\YourName\Downloads\AgeSorter"
```
> **Windows:** if the folder is on a different drive (like `D:`), use `cd /d "D:\path\to\AgeSorter"`.

**4. Compile** the code (turns the `.java` files into runnable `.class` files):
```bash
javac -encoding UTF-8 Main.java AgeSorter.java Exceptions/ChoiceOutOfBoundsException.java
```
If it worked, nothing is printed and new `.class` files appear in the folder.

**5. Run** the program:
```bash
java Main
```
You should see the **AGE SORTER** title and the menu. Type a number and press **Enter**. To quit, press **Ctrl + C**.

### Troubleshooting

| Problem | Fix |
|---------|-----|
| `'java' / 'javac' is not recognized` or `command not found` | Java isn't installed or isn't on your PATH. Reinstall the JDK with "Add to PATH" checked, then **close and reopen** the terminal. |
| `error: package Exceptions does not exist` | Make sure you're in the AgeSorter folder and include `Exceptions/ChoiceOutOfBoundsException.java` in the `javac` command. |
| `Could not find or load main class Main` | Run `java Main` from the same folder where you ran `javac`, and type `Main` exactly (capital M, no `.java`). |
| Menu borders show as `?` or strange symbols | Windows terminal encoding issue. Run `chcp 65001`, then `java Main` again. |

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