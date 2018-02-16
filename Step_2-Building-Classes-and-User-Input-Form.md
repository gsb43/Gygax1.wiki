1.	Open Visual Studio, Gygax Project.
2.	Go to the Solution Explorer-expand Gygax Visuo.
3.	To create Windows form, right click on the ‘Method’ folder, say Add-User Control. Click on the third form called ‘Windows Form’.
4.	On the right control panel, click on the form you created and rename it. (HumanInputForm)
* On the left, click on Toolbox. Click the pin. It will open your blank form template. It can be resized by the corners.
5.	To add Labels, go to ‘All Windows Form’. All different kinds of checkboxes are under All Windows Form.   
6.	From the form, find ‘Label’ and drag it into the input form. Add 5 labels. (after you add the labels, do not double click on it) (all these forms will be formed under ‘HumanInputFormDesign’ page.)
7.	Right click on Label1 and go to the Properties. A sheet will be opened. By minimizing it, you can drag it on top of the menu bar on the right.
8.	Start with the on the Properties, under Font, change the name in ‘Text’. And write ‘Enter Details’. 
9.	To change the icon on form (next to its name ‘Enter Details’) you can upload an image, picture, logo somewhere from the Properties.
10.	By clicking on the ‘Label1’ you can make the necessary chances. 
11.	Write ‘First Name’ to the place provided under ‘Text’.
12.	What your label will be called is determined based on the name given under ‘Design’. It cannot have any space or etc. You should add the word ’label’ to the end of the name you created.
13.	So under ‘Design’--‘Name’, specify your label name (FirstNameLabel). This name will appear what actually displays in the input form.
14.	Drag a ‘Text Box’ next to the First Name from ‘All Windows Form’.  Text boxes allow user to type something in there.
15.	Drag 4 Text boxes next to first 4 labels.
16.	Click on the first box and open the ‘Properties’.
17.	Chance the name of the Text Box (name under Design) by writing ‘FirstName’. (without Label as above. Do not write ‘FirstNameLabel’ as you wrote for the Lable1. This will distinguish the two definitions, and this is the important one for us as an input data.)
18.	Following this you can drag it, reposition it, whatever you need to do.
19.	Label2 is going to be called ‘LastNameLabel’. (first Font—Text—‘Last Name’; then Design—Name—‘LastNameLabel’ )
* (when labelling the Label Boxes, the Name under Design should include word ‘Label’ without any space in between the words whereas the Text under Font will not include the word ‘Label’ and include spacing between the words.)
20.	Text box 2 will be labelled as ‘Last Name’. In Text boxes we only change the Name under Design with the name we wanna give (First Name, Last Name, Height, Weight, etc)
21.	Change the naming of other two labels with Height and Weight.  
22.	Label 5 will be named as ‘HairColor’. (Font--Text—Hair Colour; Design—Name—‘HairColourLabel’)
* When we want to limit users’ choices, we should use Combo Box instead of Text Box.
23.	So, from left (All Windows Form) drag a ‘Combo Box’. Combo Box is the same thing as the Text Box but you have some choices (limitations).
24.	In Properties of a Combo Box, under Data—Items—Collections (click the dots appeared on the right). On the screen comes up, you can type the options you want your users to have. (black, brown, blonde, white, grey…)
* Then label this attribute as ‘HairComboBox’ (by using the Name box under Design)
25.	And add another Label and Combo Box from right (All Windows Form) to do the same thing for eye colour. (Font—Text—Eye Colour; Design—Name—EyeColourLabel) (For Combo Box, Design—Name—‘Eye Color’. Data—Items—Collections—options you wanna type)
26.	The last thing to add will be adding the image file (for picture uploading).
27.	So, add another Label (from All Windows Form). Name it as ‘Load Image’ (Font—Text—Load Image; Design—Name—LoadImageLabel)
28.	Then from All Windows From, drag a ‘Button’. And then put a ‘Text Box’ next to the ‘Button’.  Afterwards we will link the function of the Button to display the path in the ‘Text Box’.
29.	Name the ‘Button’ as ‘Browse’ from Design—Name.
30.	And then from Form—Text—write ‘Browse...’.
31.	Name the final ‘Text Box’ as ‘Image File Path’ (Design—Name—ImageFilePath).
32.	Under these, add two more ‘Button’ that will be named as ‘OK’ and ‘Cancel’.
33.	Go back to ‘Solution Explorer’. Under Gygax Visu—Method—HumanInputForm--HumanInputDesigner, double click on ‘HumanInputForm.Designer.cs’.
* All of the items added with below actions should be displayed in these page. (This is where you specify your attributes as public or private attributes. All the attributes are private by default.
34.	‘Labels’ and ‘Buttons’ are not supposed to be public. So they can be kept as private. All the ‘Text Boxes’, ‘Combo Box’ etc should be converted to public from private. (When you type ‘p’, when you see the first suggestion as ‘public’ you can click ‘Tab’ button on your keyboard to make the chance).
* A form is a class. So what we did by above action, we just take the attributes of this class and make them public so that anyone can access those.
35.	The following step will be telling the system what to do when the ‘Buttons’ are clicked. 
* By double clicking on any Button (Browse, OK, Cancel), a coding page will appear (double clicking will direct you to the page called ‘HumanInputForm.cs*’) (‘HumanInputForm.cs*’ is our version, the version we are creating while HumanInputForm.cs is Steve’s version).
* Scroll down till you find the coding related to ‘Browse’.
* Under Browse inside { } brackets, type the following coding (just give a name, Input is a random name we give) 
 	var Input = new OpenFileDialog(); 
