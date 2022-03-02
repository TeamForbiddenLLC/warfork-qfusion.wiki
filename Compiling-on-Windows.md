# Install the tools
On Windows, the recommended tool for compiling Warfork engine is [Microsoft Visual Studio](https://visualstudio.com/en-us/products/visual-studio-express-vs.aspx). "Community" version would be enough. During installation select "Desktop development with C++" (or at least "MSVC C++ x64/86 build tools").

Once you have installed Visual Studio, you need to install [CMake win64-x64](https://cmake.org/download/).

# Generate the project
In CMake GUI, set the source code folder to the `source` folder in the repository, and the destination to an empty folder.

Then press Configure, select your Visual Studio version, choose "Use default native compilers", click Finish and then press Generate.

# Build the binaries
Open `qfusion.sln` in the destination folder in Visual Studio, select the configuration (Debug or Release) and press Ctrl+Shift+B to build (F7 on older versions of Visaul Studio).

After building, you can get the binaries in the `build` folder in `source`.