In this section of the training material, we'll introduce how to design a REDCap survey, including a discussion of all different variable types, and using special functions such as action tags, branching logic, stop actions, and piping.

# 2.1: Creating a new REDCap-project
To create a new project, one can simply click the "New project" button, and this will lead to the project creation page. We already discussed the different ways to start a project before (i.e. starting a new project from scratch, starting from an XML file, or starting from a template; [1.3.2: New Project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#132-new-project)). We'll briefly discuss the different options in more detail here.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_000.png]]

## 2.1.1: Starting a project as an empty project
When using this option, a project will be created with no surveys/instruments present, except for the obligatory ID field, a field that is present in all REDCap surveys, and serves to identify each unique record in the data.

## 2.1.2: Starting a project from an existing XML file
* We can select the option to use an existing project file (XML file) to start a project based on a previous project structure. In this case, we’ll be prompted to select a file, and can upload it:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_001.png]]
* When one presses the “Durchsuchen” button, this will open a window with a file explorer, where one can select an XML file, and upload it for use for the project:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_002.png]]
* This can be used to create projects that mimic the structure of existing surveys, or even to include the data from the existing project as well (in the latter case, thus creating a full copy of the original project).

## 2.1.3: Starting a project from a template
* One can also choose to start a project from one of the project templates that have been made available on the ZHAW REDCap server. This can be useful if your project is similar in structure to one of those templates, or if you want to design a project using a specific feature, for which a template has been made in the past.
* For example, imagine we need to make a project in which we need to ask the participants for informed consent, we can scroll down the template list (which becomes useable after selecting the option “Use a template” on the “New project” page, and selecting the “ZHAW Project with informed consent (DE)” template:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_003.png]]

# 2.2: Project page overview
* After creating a project, you can start editing it, to design your survey.
* Before you do so, it may be useful to get an overview of where to find all the elements and functions of a project.
* Here, we'll give a brief overview of a project page, to help you navigate more easily.

## 2.2.1: Project home screen
* After initiating the project, you will view a project home screen (see below)
* We will explain all the elements in detail. The home screen is divided by the navigation sidebar on the left, and the project details on the right. The navigation sidebar is again divided in six segments:
    * REDCap page navigation
    * Project home and design
    * Data collection
    * Applications
    * External modules
    * Help and information

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_004.png]]

### 2.2.1.1: REDCap page navigation
* From the page navigation, you can easily navigate to the “My Projects” page, or to the home screen, by clicking on the big “REDCap” icon.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_005.png]]

### 2.2.1.2: Project home and navigation
* This pane can be used to quickly navigate to the most important pages in a project. From here, we can navigate to the different project tabs, which will be explained below.
* Additionally, it displays the current production status.
* Notice for example that in Figure 31, the status of this project is set to “Development”.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_006.png]]

### 2.2.1.3: Data collection
* In this pane, one can navigate to the panels used for data collection, including the survey distribution tools, that are used to set up manual or automated survey invitations, the record status dashboard, which is used to display data entries, and the add/edit records page, which can be used to input or edit data.
* These functions will be explained in more detail later, when we get to the point where we start entering data for the project.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_007.png]]

### 2.2.1.4: Applications
* This pane can be used to navigate to a diverse suite of functions related to the project, some you may need, but many you will not.
* For now, don’t pay too much attention to the individual functions, we will cover those that you will use in more detail later.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_008.png]]

### 2.2.1.5: External modules
* REDCap has the possibility to include external modules for use, that can help with specific project needs and functions.
* As a new project typically has no external modules enabled, this pane appears empty.
* Unless your project has some very specific needs, you probably won't need this function, but we nonetheless explain below, how one can enable the use of external modules.
* For some external modules that are not yet enabled on the ZHAW REDCap server, you may need to contact an administrator first ([researchdata@zhaw.ch](mailto:researchdata@zhaw.ch))
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_009.png]]

### 2.2.1.6: Help and information
* The final pane leads back to the video and FAQ pages that were discussed above, or can be used to contact the REDCap administrators, in case of an issue.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_010.png]]

### 2.2.1.7: Project home tab
* When navigating to the project, four tabs will be opened by default, that you can navigate to: “Project home”, “Project setup”, “Other functionality”, and “Project revision history”.
* The first tab, “Project Home”, shows the basic information about the project: the current users (for this project, there is only one user, moen), and until when they have access to the project.
* We can also see project statistics, such as the number of records included in the project, the last activity, and the total space needed, and if there are any calendar events planned (e.g. surveys that will be sent on specific days).
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_011.png]]

### 2.2.1.8: Project setup
* This tab allows users to adjust the settings of a project, as well as move the project forward through the development stages.
* This will also be the default tab you will go to, when opening a project, and will guide you through the creation of the project. 
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_012.png]]

### 2.2.1.9: Other functionality
* In the “Other functionality tab”, we can see the Project Status, and perform a number of additional actions, including:
    * Marking the project as complete
    * Copying of project data
    * Making a copy of the project (i.e. creating a project cloned from the current one)
    * Downloading project structure or data in an XML file (that can be used to make a new project, as discussed in [2.1.2: Starting a project from an existing project XML file](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#212-starting-a-project-from-an-existing-xml-file)
    * Using the REDCap API functionality (discussed later).

* Most of these functions will only occasionally be used, and caution should be taken care when performing these actions, especially the deletion of projects and data!
* Although the backup system can help recover such loss of data, it is much better to avoid than solve this problem. Better to leave an inactive project that you don’t need on the server, than accidentally deleting one you may still need.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_013.png]]

### 2.2.1.10: Project revision history
* In this tab, you can see the saved versions (i.e. version controlled copies) of the data dictionary.
* REDCap has the built-in function to allow you to save your data dictionary (a structured file, containing the information of your survey instruments).
* This lets users revert to previous versions, if the changes made are later found to be not useful.
* We recommend to regularly perform such a backup of the data dictionary, especially when planning back changes to the survey instrument.
* It is demonstrated later in these training materials how to make such backups of your instruments.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_014.png]]

# 2.3: Main project settings
* When a project has been created, we should define the main settings to be used for the project.
* To do so, navigate back to the "Project setup" tab ([2.2.1.8: Project setup](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2218-project-setup))
* Here, you can see that the first section covers the main settings that will be used for the project. Three main settings can be adjusted:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_015.png]]

1. **Use surveys in the project:** This setting allows to change whether the project will use surveys (i.e. where external participants will be asked to provide data, through questionnaires), or whether data will be entered only by project users with a REDCap account. 
1. **Use longitudinal data with defined events:** In a classic survey, we would design several survey instruments that are only used a single time each. If, however, we want to design surveys or questionnaires, in which a certain instrument is repeated a finite number of times, we can enable this option. This will allow us to repeat certain instruments (i.e. have participants fill out parts of the survey multiple times), and to schedule the use of this instrument to certain time conditions, or if certain conditions have been fulfilled (see "scheduling" later in the training material). 
1. **Use the MyCap participant-facing mobile app:** This setting allows you to use the participant app, to have participants enter data via an Android/Iphone app. This is only possible for classical surveys, not when using longitudinal data.

* After choosing these options, we can now inform REDCap that the main settings of our project are set, and we are ready to move on to the next step.
* To do so, click the “I’m done!” button under “Main project settings”.
* This section should now display that this step is now completed.
* Note that it still possible to change these settings, even after the task has been marked as completed. It is however strongly recommended not to do so, to avoid loss of data or past work.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_016.png]]

## 2.3.1 Exercise 02: Making a new project
* In this exercises of the course, you'll learn how to construct a REDCap project to make a questionnaire asking participants of a medical study about their doctor visits.
* During subsequent exercises, you will update this project with new functionality, until you finally will have created a full REDCap survey.
* If you only want to learn some specific functions, you don't have to go through all exercises. The solution template of the previous exercise will always be provided, so you can continue to work with this template.
* You can also use this template solution to check your solution against the template, by reading in the solution XML file in REDCap (see [2.1.2: Starting a project from an existing project XML file](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#212-starting-a-project-from-an-existing-xml-file)), and looking at the example solution in REDCap.

**Exercise: Making a new project, and define the settings**
* In this exercise, you'll simply make the project, name it, and define the main settings.
    * Click "+ New project" to start making your project.
    * Name your project "Exercise 02: Making a medical questionnaire"Exercise 02: Making a medical questionnaire".
    * Assign the project to a folder with the stored exercises.
    * Under project description, fill out "In this project, you'll learn how to make a REDCap questionnaire, to ask patients about their doctors visits."
    * Use the "Empty project (blank slate)" to create an empty project.
    * Click "Create project" to initiate your new project.
* Now, you can set the main settings of your project.
    * Enable the use of surveys in the project
    * Enable the use of longitudinal data
* Finally, mark your settings as complete, to indicate that the project is ready to start creating the survey instruments.

**Solution**
* Word document containing the solution: <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_02/Solution%20to%20exercise%2002.docx" download="Solution to exercise 02.docx">Download here</a>

* Solution XML Template (compressed; unzip after download to use): <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_02/Solution%20to%20exercise%2002.zip" download="Solution to exercise 02.zip">Download here</a>

# 2.4: User rights management
* After we have created a project, we need to manage who can access the project, modify it, and import or export data.
* REDCap has built-in functionality to add users with specific user rights, and to modify those rights.
* To navigate to the user rights, you can click the “User rights” link in the “Applications” section, on the left of the screen:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_017.png]]

* The person who created the project will have access to most user rights by default, including the right to add people or change their user rights. See for example:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_018.png]]

* Note that it is also possible (see upper left corner of the image above) to limit the time for which a user has user access rights.
* The default (blank) means unlimited access.
* User access rights can be added in two ways: 1) with custom rights, or 2) according to a role:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_019.png]]

* These different options are discussed in more detail in the next sections:

## 2.4.1: Adding users with custom rights
* When adding a new user with custom rights, the administrator will be prompted to select for each of the individual rights whether the user should have access.
* This includes the right to add users, change rights, change the design and setup of the project, use and manage tools for survey distribution, use and manage data import or export tools, add data, delete data, change data, or use API’s.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_020.png]]

* Especially when sensitive data is involved, one should carefully consider the user rights that are assigned.
* For example, not every user should perhaps have the rights to export sensitive data, and therefore, one may want to specify that for such users, "Identifier fields" should be removed (see figure above).

## 2.4.2: Adding users according to user roles
* One way that user right management can be facilitated is by creating user roles.
* This may be especially important when working with large groups of collaborators needing different rights.
* This functionality allows the creation of specific roles, already set with specific access rights, to which the project users can be assigned.
* For example, if we have people working on the project who will be involved in data analysis and interpretation, but who will not be involved in the data collection, we can create a role called “data analyst” with the specific rights:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_021.png]]


* In this case, we want to give those data analysts the right to view and export data, but not to enter, change, or delete data.
* Furthermore, to ensure data anonymity, we want to ensure that the exported data the data analysts gets to see is already anonymized and any identifiers (email addresses, names, phone numbers) are removed from the exported dataset (other users can still see identifiers if indicated by the user rights, data will therefore not be deleted from the dataset):
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_022.png]]

* After we have created this role, we can now assign new or already existing project users to this role.

## 2.4.3: Data Access Groups (DAGs)
* A last way in which access rights can be managed is via so-called Data access groups.
* Data access groups are groups of users, that have only rights to see /export/add/change specific subsets of the total dataset.
* For example, imagine you’re doing a large medical study, involving several of the hospitals throughout Switzerland. You want the medical staff of each hospital to be able to add or change data for their patients. But at the same time, they should not be able to access the data of any of the other hospitals.
* The solution exists in the creation of data access groups for each of the hospitals.
* That way, all the staff from one university (i.e. one access group) have rights to the data from all patients treated in this hospital, but not to the data of patients from other hospitals.
* To create Data access groups, click on the “DAGs” link on the left side of the screen, in the “Applications” section:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_023.png]]

* This will open a page, where you can create specific Data access groups, and assign users to one or more groups:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_024.png]]
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_025.png]]

* After creating and assigning project users to Data access groups, we can add the users to any of the DAGs, and on the Record Status Dashboard, we can assign records to one of the DAGs, so only the appropriate people can see those records.