In this section of the training material, we'll introduce how to design a REDCap survey, including a discussion of all different variable types, and using special functions such as action tags, branching logic, stop actions, and piping.

## 2.1: Creating a new REDCap-project
To create a new project, one can simply click the "New project" button, and this will lead to the project creation page. We already discussed the different ways to start a project before (i.e. starting a new project from scratch, starting from an XML file, or starting from a template; [1.3.2: New Project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#132-new-project)). We'll briefly discuss the different options in more detail here.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_000.png]]

### 2.1.1: Starting a project as an empty project
When using this option, a project will be created with no surveys/instruments present, except for the obligatory ID field, a field that is present in all REDCap surveys, and serves to identify each unique record in the data.

### 2.1.2: Starting a project from an existing XML file
* We can select the option to use an existing project file (XML file) to start a project based on a previous project structure. In this case, we’ll be prompted to select a file, and can upload it:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_001.png]]
* When one presses the “Durchsuchen” button, this will open a window with a file explorer, where one can select an XML file, and upload it for use for the project:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_002.png]]
* This can be used to create projects that mimic the structure of existing surveys, or even to include the data from the existing project as well (in the latter case, thus creating a full copy of the original project).

### 2.1.3: Starting a project from a template
* One can also choose to start a project from one of the project templates that have been made available on the ZHAW REDCap server. This can be useful if your project is similar in structure to one of those templates, or if you want to design a project using a specific feature, for which a template has been made in the past.
* For example, imagine we need to make a project in which we need to ask the participants for informed consent, we can scroll down the template list (which becomes useable after selecting the option “Use a template” on the “New project” page, and selecting the “ZHAW Project with informed consent (DE)” template:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_003.png]]

## 2.2: Project page overview
* After creating a project, you can start editing it, to design your survey.
* Before you do so, it may be useful to get an overview of where to find all the elements and functions of a project.
* Here, we'll give a brief overview of a project page, to help you navigate more easily.

### 2.2.1: Project home screen
* After initiating the project, you will view a project home screen (see below)
* We will explain all the elements in detail. The home screen is divided by the navigation sidebar on the left, and the project details on the right. The navigation sidebar is again divided in six segments:
    * REDCap page navigation
    * Project home and design
    * Data collection
    * Applications
    * External modules
    * Help and information

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_004.png]]