# ShaderView

Minimal C++ OpenGL shader viewer (example project skeleton).

Build dependencies
- CMake >= 3.14
- A C++ toolchain on Windows (Visual Studio 2019/2022 or MinGW)
- Internet connection for CMake FetchContent to download `glfw` and `glad`

Quick build (PowerShell)

```powershell
cd "c:\Users\eceni\OneDrive\Документы\ShaderView"
mkdir build; cd build
cmake -S .. -B . -G "Visual Studio 17 2022" -A x64
cmake --build . --config Release
```

or with Ninja (if installed)

```powershell
cmake -S .. -B build -G Ninja
cmake --build build
```

Run

The executable will be in `build/` (or the Visual Studio binary folder). Run `ShaderView` from the project root so the `shaders/` folder is next to the executable, or copy the `shaders/` folder next to the built binary.

Create GitHub repo and push

If you have the GitHub CLI (`gh`) installed and authenticated, run:

```powershell
cd "c:\Users\eceni\OneDrive\Документы\ShaderView"
gh repo create ShaderView --public --source=. --remote=origin --push
```

If you prefer the web UI, create an empty repo named `ShaderView` and then run:

```powershell
git remote add origin https://github.com/<your-username>/ShaderView.git
git branch -M main
git push -u origin main
```
