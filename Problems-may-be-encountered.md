1. When downloading PCL 1.7.2 there was no way to download the given version hence the latest PCL version which is 1.8.0 was downloaded.
1. Installation of EmguCV and CMake could not directly download into the program files, instead downloaded to the “Downloads” folder and then moved to the program files.
1. Repository was named as “Gygax Master” and accordingly to match with the paths the name has been changed as “Gygax Project”
1. Once CMake was opened and tried to set the PCL wrapper it was failed due to the wrong binary given. 
1. When opening CMake and Visual Studio it always asked to carry out the process as administrator (run under different credentials). So always CMake and Visual Studio had to re-opened/re-run as the administrator. 
1. Took a long time to build the PCL Wrapper.
1. After building the PCL wrapper the visual studio has opened to follow the instructions given. However, at the end there was no code on it and didn’t connected with the Gygax. The reason is that at the right-hand corner “Gygax Core” has been selected not the “Gygax Visu”. When cheking the error it was discovered that there is one missing path on the path variables "C:\Program Files\OpenNI\Bin64;"
1. The error was corrected and repeated the step.
