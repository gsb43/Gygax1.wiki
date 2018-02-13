1. Click on the link https://github.com/ph463/Gygax/wiki

2. Create a github account (mfa47) and verify the email provided.

3. Go to the CIT Skills, and then to the foundation

4. Follow the instructions under the 1st step “install and build Gygax”
* Go to the “Getting started” and install PCL 1.7.2 
* Install EmguCV
* Install CMake
* Check the version of Visual Studio on your computer (Visual Studio 2015 with C++ addition)
* Go the “Checkout Repository” and Download “Gygax Master”
* Check whether the following folders are included in path variable and add any missing paths (Control panel-system-advanced system settings-system properties-environment variables-path (double click on it)-add libraries)
*          "C:\Emgu\emgucv-windows-universal 3.0.0.2157\bin\x64;"
*          "C:\Program Files\OpenNI\Bin64;"
*          "C:\Program Files\PCL 1.7.2\bin;"
*          "C:\Program Files\PCL 1.7.2\3rdParty\FLANN\bin;"
*          "C:\Program Files\PCL 1.7.2\3rdParty\VTK\bin;"
* Open CMake and setting up PCL
*           Source code: [Gygax Project]/PclWrapper/PclWrapper
*           Binaries: [Gygax Project]/PclWrapper
*           Clear cmake cache
*           Configure
*           Generate
* Open PCLWrapper solution (File-Open Solution-select PCL Wrapper)
* Go into the file and select “PCLWrapper.sln”
* There are three projects under Solution Explorer.
* Right click on “Solution PCLWrapper “(3Projects)’ and select “Build Solution”
* Be sure build is done. 
* Close the visual studio
* Then re-open Visual Studio, open: File, Open, Project/Solution, Gygax Project, Gygax.sln
* To see typical problems may be encountered, go to https://github.com/ph463/Gygax/wiki/Typical-problems
* If any more additions are required when you open Gygax.sln follow the instructions given above webpage. (Download DirectX, Unpack it, and install it under Emgu file)
