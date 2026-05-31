## LAB 2 PROCEDURES

This document explains how to work on Lab 2 and submit your work. Lab 2 consists of four exercises in `Lab2-Task1` through `Lab2-Task4`.

### Prerequisites
- .NET 8 SDK installed
- Git installed (if using the Git workflow)
- A code editor (VS Code recommended)

## Workflows

### Option A: Clone with Git and work locally
1. Clone your repository and open it in your editor. Run the following commands in your terminal:
```bash
git clone <your-repo-url>
cd <your-repo-folder>
```
2. Run each task from the lab's main folder or inside the task folder. When your terminal is in the lab's main folder, run:
```bash
dotnet run --project Lab2-Task1
dotnet run --project Lab2-Task2
dotnet run --project Lab2-Task3
dotnet run --project Lab2-Task4
```
3. **Work by hand first**, then edit the `Program.cs` files:
   - **Read** the instructions at the top of each `Program.cs` file
   - **Work through the problems by hand** using the specified method for each task
   - **Fill in the placeholders** in the Console.WriteLine statements with your hand-calculated results
   - **Run the program** to verify your hand work matches the computer's output
4. Commit and push your changes. When your terminal is in the lab's main folder, run:
```bash
git add Lab2-Task1/Program.cs Lab2-Task2/Program.cs Lab2-Task3/Program.cs Lab2-Task4/Program.cs
git commit -m "Complete Lab 2 tasks"
git push origin main
```

### Option B: Download ZIP, work locally, then paste into GitHub
1. Download the repository ZIP from the Code menu on GitHub and extract it.
2. Open the folder in your editor.
3. For each task, work by hand first, then edit and run locally. When your terminal is in the lab's main folder, run:
```bash
cd Lab2-Task1
dotnet run
# Work through the problems by hand using the specified method
# Fill in Program.cs with your hand-calculated results, then run again to verify
```
4. When done, open your repository in the browser. For each `Program.cs` in `Lab2-Task1` through `Lab2-Task4`:
   - Open the file, click the pencil icon, paste your updated code, and commit the change.


## Running and building
- From a task folder: `dotnet run`
- From the lab's main folder: `dotnet run --project Lab2-TaskN` where N is 1–4
- Optional: `dotnet build` to check compilation for all projects (run from the lab's main folder)

## What to edit
- Only edit these files:
  - `Lab2-Task1/Program.cs`
  - `Lab2-Task2/Program.cs`
  - `Lab2-Task3/Program.cs`
  - `Lab2-Task4/Program.cs`

## What to submit
- Ensure the four `Program.cs` files are committed and pushed to your repository. Double check by refreshing the repository in your browser and checking that each file is updated.
- Verify on GitHub that your changes are present in `Lab2-Task1` through `Lab2-Task4`.
- Your submitted code should contain the expressions that match your hand-calculated solutions.

## Important: Hand Work First
The key to success in this lab is **working by hand first**:

1. **Lab2-Task1 (Integers: Arithmetic)**: Calculate integer operations including overflow/underflow wrapping on paper before coding
2. **Lab2-Task2 (Integers: Division and Modulo)**: Work through division truncation and modulo sign rules by hand before filling in expressions  
3. **Lab2-Task3 (Floating-Point: Double)**: Calculate double precision operations and understand equality pitfalls on paper before coding
4. **Lab2-Task4 (Comparisons)**: Evaluate comparison operators and boolean logic by hand before filling in expressions

The C# program is your verification tool - you're done when your hand calculations match the program output.


