# Introduction to Julia for Data Science

## Quick introduction to Julia

Day 1 (Tuesday, January 19, 2027, 11:00–12:30 EST)

**Lecturer** Łukasz Kraiński

**What is Julia**

Julia is a new Open Source language designed for science and data analysis. With the stable 1.0 version released in August 2018, an exponential growth of language popularity has been observed and the language is in the top-20 programming languages in IEEE Spectrum ranking and top-10 programming languages developed on GitHub. Julia takes “walks like Python, runs like C” approach and is a perfect replacement for Matlab, Python and R scientific data workflow, yet due to its speed it can be also used to implement computation intensive algorithms that are normally implemented in languages such as Java or C++. Nowadays, the most popular Julia applications include computations related to data science, machine learning, numerical simulation, quantitative economics, applied mathematics, physics, astronomy, chemistry, and bioinformatics.

### Installation instructions

Use the stable `release` channel managed by [Juliaup](https://github.com/JuliaLang/juliaup). As of December 29, 2026, the [current stable version](https://julialang.org/downloads/) is **Julia 1.13.6**.

#### 1. Install Julia with Juliaup

If you already use Juliaup, skip to step 2. Otherwise, run the command for your operating system. It installs both Juliaup and the stable version of Julia.

**Windows** (PowerShell or Command Prompt)

```powershell
winget install --name Julia --id 9NJNWW8PVKMN -e -s msstore
```

**macOS or Linux** (Terminal)

```sh
curl -fsSL https://install.julialang.org | sh
```

Follow the prompts, then close and reopen your terminal.

#### 2. Update and verify Julia

Run these commands in your terminal. The `+release` option selects the stable version for this command without changing your Juliaup default.

```sh
juliaup update release
julia +release --version
```

You should see `julia version 1.13.6` or a newer stable release.

#### 3. Open the Day 1 project

Clone the course repository once, then enter the introductory session folder and start Julia with its local `Project.toml`.

```sh
git clone https://github.com/pszufe/2027_MIT_18.S096_Introduction-to-Julia-for-Data-Science.git
cd "2027_MIT_18.S096_Introduction-to-Julia-for-Data-Science/Day-1a_Quick-introduction-to-Julia/"
julia +release --project=.
```

#### 4. Start Jupyter Notebook

At the `julia>` prompt, install IJulia once for this project.

```julia
using Pkg
Pkg.add("IJulia")
```

Run the following each time you want to open Jupyter from the introductory session folder. The parent directory contains all course sessions.

```julia
using IJulia
notebook(dir="..")
```

If prompted to install Jupyter via Conda, type `y`. Jupyter Notebook should open in a browser tab.

#### Optional editor setup

Julia works great with Jupyter, but the recommended development environment for the Julia language is Visual Studio Code (https://code.visualstudio.com/) with Julia extension. If you'd like to use VS Code during workshop, please follow the steps below:

    a) Download and install VS Code (available at https://code.visualstudio.com/download/)

    b) Start VS Code, click View->Command Palette...  and type `View: Show Extensions` to go to the extension manager

    c) In the extension manager search box type “Julia”

    d) On the top of the extension list you should see “Julia Language Support” – click *Install* to install the extension.

    If you run into any installation problem, more detailed instructions can be found in https://github.com/julia-vscode/julia-vscode#getting-started


**Literature**

1. Julia Language Manual, https://docs.julialang.org/en/v1/

2. The Julia Express - A concise Julia language introductory manual for programmers, https://github.com/bkamins/The-Julia-Express/

3. B. Kaminski: Julia for Data Analysis, Manning, 2023, https://www.manning.com/books/julia-for-data-analysis

[Course schedule](../README.md#schedule)
