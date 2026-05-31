[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/Be8TQEON)
## Lab 2: Numeric Data Types and Operations (Four Exercises)

Complete the four exercises in `Lab2-Task1` through `Lab2-Task4`. Each folder contains a `Program.cs` with clear instructions at the top comment.

### Folder structure
```
Lab-2/
├── Lab2-Task1/
│   ├── Program.cs
│   └── Lab2-Task1.csproj
├── Lab2-Task2/
│   ├── Program.cs
│   └── Lab2-Task2.csproj
├── Lab2-Task3/
│   ├── Program.cs
│   └── Lab2-Task3.csproj
├── Lab2-Task4/
│   ├── Program.cs
│   └── Lab2-Task4.csproj

```

### What you will do
For each task, you must **work by hand first**, then use the C# program to verify your answers:

1. **Read the instructions** in each `Program.cs` file carefully
2. **Work by hand** using the specified method for that task:
   - **Task 1 (Integers: Arithmetic)**: Calculate integer operations including overflow/underflow wrapping
   - **Task 2 (Integers: Division and Modulo)**: Compute division truncation and modulo sign rules
   - **Task 3 (Floating-Point: Double)**: Work with double precision and equality pitfalls
   - **Task 4 (Comparisons)**: Evaluate comparison operators and boolean logic
3. **Edit the `Program.cs`** to fill in the placeholders with your hand-calculated results
4. **Run the program** to verify your hand work matches the computer's calculations
5. **You are done** when your hand-calculated answers match the program output

- Do not add new files. Only edit the four `Program.cs` files.
- The C# code is for verification only - the learning happens when you work through problems by hand.

## Choose how you want to work

You can complete the lab in any of the three ways below.

### Option A: Clone with Git and work locally
1. Install the prerequisites: .NET 8 SDK, Git, and a code editor (VS Code recommended).
2. Clone your repository. Run the following commands in your terminal:
```bash
git clone <your-repo-url>
cd <your-repo-folder>
```
3. Open the folder in your editor.
4. Run each exercise and make changes:
   - From inside the task folder. When your terminal is in the lab's main folder, first run:
     ```bash
     cd Lab2-Task1
     dotnet run
     # edit Program.cs, then run again
     ```
   - Or from the lab's main folder using project targeting:
     ```bash
     dotnet run --project Lab2-Task1
     dotnet run --project Lab2-Task2
     dotnet run --project Lab2-Task3
     dotnet run --project Lab2-Task4
     ```
5. Save, commit, and push. When your terminal is in the lab's main folder, run:
```bash
git add Lab2-Task1/Program.cs Lab2-Task2/Program.cs Lab2-Task3/Program.cs Lab2-Task4/Program.cs
git commit -m "Complete Lab 2 tasks"
git push origin main
```

### Option B: Download ZIP, work locally, then paste changes into GitHub
1. On your repository page, click Code > Download ZIP.
2. Extract the ZIP and open the folder in your editor.
3. For each task, run and edit locally. When your terminal is in the lab's main folder, run:
```bash
cd Lab2-Task1
dotnet run
# edit Program.cs, then run again
```
4. When finished, go back to your repository in the browser.
5. For each task file (`Lab2-Task1/Program.cs`, etc.):
   - Open the file on GitHub.
   - Click the pencil icon to edit.
   - Paste the contents from your local `Program.cs`.
   - Add a short commit message and click Commit changes.


- Or from the lab's main folder: `dotnet run --project Lab2-TaskN` (replace N with 1–4)
- Optional build step: `dotnet build` (run from the lab's main folder)

## What to submit
- Ensure all four `Program.cs` files are updated and committed to your repository.
- Verify the changes are visible on GitHub under `Lab2-Task1` through `Lab2-Task4`.
- Your submitted code should contain the expressions that match your hand-calculated solutions.

## Task Details

### Lab2-Task1: Integers - Arithmetic
- **Method**: Calculate integer operations by hand, accounting for overflow/underflow wrapping
- **Process**: Work through boundaries (int.MinValue/MaxValue), addition, subtraction, multiplication, and mixed operations on paper
- **Verification**: Run the program to confirm your hand-calculated results match C#'s integer arithmetic

### Lab2-Task2: Integers - Division and Modulo
- **Method**: Apply integer division truncation and modulo sign rules by hand
- **Process**: Calculate division (truncating toward zero) and modulo (remainder follows dividend sign) on paper
- **Verification**: Run the program to confirm your hand-calculated results match C#'s division and modulo operations

### Lab2-Task3: Floating-Point - Double
- **Method**: Work with double precision arithmetic and floating-point equality pitfalls
- **Process**: Calculate expressions involving doubles, understand precision limits, and use epsilon comparisons where needed
- **Verification**: Run the program to confirm your hand-calculated results and understand when exact equality fails

### Lab2-Task4: Comparisons
- **Method**: Evaluate comparison operators (<, >, <=, >=, ==, !=) and boolean connectors (&&, ||, !)
- **Process**: Work through integer comparisons, boundary conditions, combined conditions, and floating-point equality issues
- **Verification**: Run the program to confirm your boolean evaluation matches C#'s comparison logic







