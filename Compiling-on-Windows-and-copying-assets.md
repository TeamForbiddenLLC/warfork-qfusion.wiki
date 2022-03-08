# 1. Compiling on Windows 10\11 with Visual Studio 2017

## 1.1. Clone git repository

```
git clone https://github.com/TeamForbiddenLLC/warfork-qfusion.git
```
## 1.2. Install the tools

On Windows, the recommended tool for compiling is [Microsoft Visual Studio Community 2017](https://my.visualstudio.com/Downloads?q=visual%20studio%202017&wt.mc_id=o~msft~vscom~older-downloads). During the installation select "Desktop development with C++" (or at least "MSVC C++ x64/86 build tools").

Once you have installed Visual Studio, you need to install [CMake win64-x64](https://cmake.org/download/). For the sake of simplicity the Windows x64 Installer (msi) is likely easiest.

## 1.3. Generate the project

In CMake GUI, set the source code folder to the `source` folder in the repository, and the destination to an empty folder.

Then press Configure, select your Visual Studio version, choose "Use default native compilers", click Finish and then press Generate.

![default](https://user-images.githubusercontent.com/51063252/156425004-d81b5272-8f2a-469f-8984-98917c7f42ab.png)

![gen1](https://user-images.githubusercontent.com/51063252/156425334-12ed65ae-f7f5-4d7f-99e3-8d22a0a2a5b8.png)

## 1.4. Build the binaries

Open `qfusion.sln` in the destination folder in Visual Studio, select the configuration (Debug or Release) and press Ctrl+Shift+B to build (F7 on older versions of Visual Studio).

![vsreleasedebug](https://user-images.githubusercontent.com/51063252/156424498-7c658f32-8072-42fe-abc5-820eaa057e9f.png)

After building, you can get the binaries in the `build` folder in `source`. You can safely remove any files ending in .exp or .lib if you desire.

![release1](https://user-images.githubusercontent.com/51063252/156426972-f3ec99b9-f1af-4df6-aa3a-cc808dfb976a.png)

## 1.5. Assets

From the `assets` folder you can execute the following command to package the assets. It will compress and move them into the correct location in your build directory. This command utilizes [7zip](https://www.7-zip.org/download.html). You might need to manually add 7zip to your User environment variables. 

```
xcopy * ..\source\build\Release\basewf\ && xcopy configs ..\source\build\Release\basewf\configs\ /S && xcopy configs ..\source\build\Release\basewf\profiles\ /S && cd data0_000_21 && 7z a data0_000_21.zip -r && move data0_000_21.zip ..\..\source\build\Release\basewf\data0_000_21.pk3 && cd.. && cd data0_000_21pure && 7z a data0_000_21pure.zip -r && move data0_000_21pure.zip ..\..\source\build\Release\basewf\data0_000_21pure.pk3 && cd.. && cd data0_21 && 7z a data0_21.zip -r && move data0_21.zip ..\..\source\build\Release\basewf\data0_21.pk3 && cd.. && cd data0_21pure && 7z a data0_21pure.zip -r && move data0_21pure.zip ..\..\source\build\Release\basewf\data0_21pure.pk3 && cd.. && cd data1_21pure && 7z a data1_21pure.zip -r && move data1_21pure.zip ..\..\source\build\Release\basewf\data1_21pure.pk3 && cd..
```

## 1.6. Run Warfork

warfork_x86.exe

Note: You will not be able to connect to servers with sv_pure 1 enabled.