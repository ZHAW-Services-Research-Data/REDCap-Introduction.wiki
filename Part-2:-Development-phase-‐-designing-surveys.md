In this section of the training material, we'll introduce how to design a REDCap survey, including a discussion of all different variable types, and using special functions such as action tags, branching logic, stop actions, and piping.

### Table of Content
* [Part 2: Development phase ‐ designing surveys](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys)
    * [2.1: Creating a new REDCap-project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#21-creating-a-new-redcap-project)
        * [2.1.1: Starting a project as an empty project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#211-starting-a-project-as-an-empty-project)
        * [2.1.2: Starting a project from an existing XML file](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#212-starting-a-project-from-an-existing-xml-file)
        * [2.1.3: Starting a project from a template](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#213-starting-a-project-from-a-template)
    * [2.2: Project page overview](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#22-project-page-overview)
        * [2.2.1: Project home screen](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#221-project-home-screen)
            * [2.2.1.1: REDCap page navigation](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2211-redcap-page-navigation)
            * [2.2.1.2: Project home and navigation](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2212-project-home-and-navigation)
            * [2.2.1.3: Data collection](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2213-data-collection)
            * [2.2.1.4: Applications](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2214-applications)
            * [2.2.1.5: External modules](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2215-external-modules)
            * [2.2.1.6: Help and information](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2216-help-and-information)
            * [2.2.1.7: Project home tab](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2217-project-home-tab)
            * [2.2.1.8: Project setup](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2218-project-setup)
            * [2.2.1.9: Other functionality](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2219-other-functionality)
            * [2.2.1.10: Project revision history](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#22110-project-revision-history)
    * [2.3: Main project settings](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#23-main-project-settings)
        * [2.3.1 Exercise 02: Making a new project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#231-exercise-02-making-a-new-project)
    * [2.4: User rights management](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#24-user-rights-management)
        * [2.4.1: Adding users with custom rights](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#241-adding-users-with-custom-rights)
        * [2.4.2: Adding users according to user roles](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#242-adding-users-according-to-user-roles)
        * [2.4.3: Data Access Groups (DAGs)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#243-data-access-groups-dags)
    * [2.5: Designing the survey instruments and field types](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25-designing-the-survey-instruments-and-field-types)
        * [2.5.1: Basic operations with fields and survey instruments](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#251-basic-operations-with-fields-and-survey-instruments)
            * [2.5.1.1: Creating fields](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2511-creating-fields)
            * [2.5.1.2: Deleting fields](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2512-deleting-fields)
            * [2.5.1.3: Changing the order of existing fields](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2513-changing-the-order-of-existing-fields)
            * [2.5.1.4: Copying a field](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2514-copying-a-field)
            * [2.5.1.5: Creating new survey instruments](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2515-creating-new-survey-instruments)
            * [2.5.1.6: Deleting, renaming, copying, or downloading survey instruments](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2516-deleting-renaming-copying-or-downloading-survey-instruments)
            * [2.5.1.7: Enabling a survey instrument as a survey](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2517-enabling-a-survey-instrument-as-a-survey)
            * [2.5.1.8: Exercise 03: Making a medical questionnaire (1) - basic field and instrument operations](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2518-exercise-03-making-a-medical-questionnaire-1---basic-field-and-instrument-operations)
        * [2.5.2: Field types/variable types](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#252-field-typesvariable-types)
            * [2.5.2.1: General field information, and record ID](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2521-general-field-information-and-record-id)
            * [2.5.2.2: Short text box and validation](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2522-short-text-box-and-validation)
                * [2.5.2.2.1: Exercise 04: making a medical questionnaire (2): field validation](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25221-exercise-04-making-a-medical-questionnaire-2-field-validation)
            * [2.5.2.3: Notes box](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2523-notes-box)
            * [2.5.2.4: Calculated fields](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2524-calculated-fields)
            * [2.5.2.5: Multiple Choice - Drop-down list (single answer)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2525-multiple-choice---drop-down-list-single-answer)
            * [2.5.2.6: Multiple Choice - Radio buttons (single answer)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2526-multiple-choice---radio-buttons-single-answer)
            * [2.5.2.7: Checkboxes (multiple asnwers)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2527-checkboxes-multiple-asnwers)
            * [2.5.2.8: Yes/No field](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2528-yesno-field)
            * [2.5.2.9: True/False fields](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2529-truefalse-fields)
            * [2.5.2.10: Signature field](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25210-signature-field)
            * [2.5.2.11: File upload field](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25211-file-upload-field)
            * [2.5.2.12: Slider field](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25212-slider-field)
            * [2.5.2.13: Descriptive text field](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25213-descriptive-text-field)
                * [2.5.2.13.1: Video/Image/PDF embedding](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#252131-videoimagepdf-embedding)
            * [2.5.2.14: Begin new section](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25214-begin-new-section)
            * [2.5.2.15: Dynamic SQL query](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25215-dynamic-sql-query)
            * [2.5.2.16: Matrix of fields](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25216-matrix-of-fields)
            * [2.5.2.17: Exercise 05: Making a medical questionnaire (4) - Adding additional field types](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25217-exercise-05-making-a-medical-questionnaire-4---adding-additional-field-types)
        * [2.5.3: Advanced functionality for fields and survey instruments](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#253-advanced-functionality-for-fields-and-survey-instruments)
            * [2.5.3.1: Variable piping](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2531-variable-piping)
            * [2.5.3.2: Branching logic](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2532-branching-logic)
            * [2.5.3.3: Action tags](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2533-action-tags)
            * [2.5.3.4: Smart variables](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2534-smart-variables)
            * [2.5.3.5: Field embedding](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2535-field-embedding)
            * [2.5.3.6: Exercise 06: Making a medical questionnaire (5) - Advanced field functions](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2536-exercise-06-making-a-medical-questionnaire-5---advanced-field-functions)
        * [2.5.4: Making snapshots of instruments](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#254-making-snapshots-of-instruments)
        * [2.5.5: Marking the survey as completed](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#255-marking-the-survey-as-completed)
            * [2.5.5.1: Exercise 07: Making a medical questionnaire (6) - Data sensitivity and obligatory fields](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2551-exercise-07-making-a-medical-questionnaire-6---data-sensitivity-and-obligatory-fields)

# 2.1: Creating a new REDCap-project
To create a new project, one can simply click the "New project" button, and this will lead to the project creation page. We already discussed the different ways to start a project before (i.e. starting a new project from scratch, starting from an XML file, or starting from a template; [1.3.2: New Project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#132-new-project)). We'll briefly discuss the different options in more detail here.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_000.png]]

Note that ZHAW Employees should automatically be able to create projects (this process can take up to several minutes after registering). If you are not able to create projects, please contact the REDCap administrator. External collaborators do not automatically get the permission to create projects on the ZHAW REDCap server. Should you need this right, please contact the REDCap administrator with the contact details of your ZHAW collaborators for the project included in the message.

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

# 2.5: Designing the survey instruments and field types
* After you’ve set the main settings of the project, you can start developing the survey instruments.
* Please draft your questions and answer options before you start designing the survey instruments and review them with the project team.
* In this section, we’ll walk through the process of developing several survey instruments, the different types of variables and fields we can include in our survey instruments, and some other more specific functions including calculated fields, branching logic, field embedding, and piping.
* To start creating the survey instrument, return to the "Project Setup" tab, and look at the section “Design your data collection instruments and enable your survey”:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_026.png]]

* Here, you can go to the “Online designer”, which allows you to create and change the survey instruments.
* You can also go to the “Data dictionary”, which allows you to download a csv file containing structured information on the survey instruments that you’ve created so far:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_027.png]]

* Alternatively, if we have a csv file containing the data dictionary of a previous project, that we want to use as template for (a) survey instrument(s), we can upload this here as well.
* Note that if such an approach is chosen, it is very important to ensure that the correct delimiter is chosen for the csv file, and that the correct date format is chosen, to ensure that survey instruments are read correctly and useable.

* Finally, you can also visit the “REDCap instrument library” (see image below), a shared repository hosted by Vanderbilt university, containing a diverse range of different data dictionary templates, that can be used as a basis for new survey instruments/projects:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_028.png]]


* Next, we'll explain 1) the basic operations for working with fields and survey instruments, 2) all field types, and 3) discuss other special functionality while designing surveys:

## 2.5.1: Basic operations with fields and survey instruments
* Here we explain how you can create and edit fields and survey instruments. 
* This includes: 
    * Creating and deleting fields
    * Changing the order of fields
    * Embedding fields in other fields
    * Enabling survey instruments as surveys
    * Creating or deleting new survey intrstruments

### 2.5.1.1: Creating fields
* To create a new field, one can simply press the "Add field" button on the Survey instrument. To do so, navigate first to the online designer, by clicking the "Designer" link:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_029.png]]

* This will take you to a list of the survey instruments. Note that all REDCap projects come with a first survey instrument (Form 1) by default, containing a single identifier field (record_id). For more information, see [2.5.2.1: General field information, and Record ID](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2521-general-field-information-and-record-id)
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_030.png]]

* To edit a survey instrument, click its name, and this will take you to a list of all the fields in that survey instrument.
* For example, in the "Dates" survey instrument, we currently have three fields:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_031.png]]

To add a new field, click the "Add field" button. Note that the position of the field will depend on what button you click: for example if we click the button between the "birthdate" and "visitdate" field, a new field will be created in between the two.
Clicking this button will open a pop-up window where we can specify the type of field, as well as its characteristics. See [2.5.2.1: General field information, and Record ID](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2521-general-field-information-and-record-id). Each field needs to receive a unique variable name, for it to be stored and used in the project.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_032.png]]

### 2.5.1.2: Deleting fields
* To delete a field, one can click on the red cross next to the field description:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_033.png]]

* Doing so will open a prompt to verify:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_034.png]]

* And after confirming, the field will no longer be present in the survey instrument:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_035.png]]

### 2.5.1.3: Changing the order of existing fields
* The order of fields can be changed in two ways:
    * Either one can click on a field, and simply drag it up or down, towards the wanted position in the survey instrument.
    * Alteratively, one can click on the "move" button next to the field description (symbol that looks like a page with crossed arrows on the corner), and select the location in the survey instrument where the field needs to be.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_036.png]]
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_037.png]]

### 2.5.1.4: Copying a field
* To make a copy of a field (including field type, field label, branching logic, etc), one can use the copy button (two sheets of paper, third button):
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_038.png]]

* This may be particularly handy, when for example several fields that are very similar need to be included, or fields that have similar branching logic.
* Copying a field will create a second instance of the field (including field type, field label, possible answers, etc.), but under a new name:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_039.png]]

### 2.5.1.5: Creating new survey instruments
* One can create any number of survey instruments for a REDCap project.
* Typically, one will want to create a single survey instrument per set of questions that participants need to answer.
    * For example, if we do a medical study, we may want to create a first survey instrument, where we ask the participants to provide their general information.
    * Then we may want to create a second instrument, that participants need to fill out whenever they visit their doctor.
    * Finally, we may wish to create a third instrument, with questions that the doctor needs to fill out after the patient visits them.
* To create a new survey instrument, navigate back to the list of instruments, and from there click on the "+ Create" button:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_040.png]]

* Then, you can select where in the order of instruments you want to create the new survey instrument:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_041.png]]

* And give the new instrument a name:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_042.png]]

* This will then initiate a new survey instrument, devoid of any fields:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_043.png]]
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_044.png]]

### 2.5.1.6: Deleting, renaming, copying, or downloading survey instruments
* To delete survey instruments, simply navigate to the list of survey instruments. From there, click on the "Choose action" button, and select "Delete":
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_045.png]]

* After verifying, the survey instrument will now be deleted:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_046.png]]

* Using the same action button, we can also copy the survey instrument (i.e. create a copy of the instrument and all its fields, under a new name), rename it, or download a zip file, containing a csv file with the structure of the instrument (i.e. field names and types of the instrument).
* This zip file can later be used to recreate the survey instruments in different projects, using the "Upload" function.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_047.png]]

### 2.5.1.7: Enabling a survey instrument as a survey
* Before we can gather data, and send it out to participants, we need to enable our survey instruments as surveys.
* To do so, we can simply click the “Enable” button under “Enabled as survey” in the instrument list of the online designer.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_048.png]]

* Until we do so, it will be impossible to send the form to participants, and data can only be entered by project users within REDCap.
* After we click on the “Enable” button, the survey setting page opens, where we can adjust the settings for this particular instrument form.
* Let’s walk through all of the settings:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_049.png]]

1. **Survey status:** here, we can switch our status to “survey active”. This will make sure that the survey is available online for participants to fill out
1. **Survey title:** at this point we can still change the name of the survey, but as we already changed it in a previous step, there is no need to do so again.
1. **Survey instructions:** In this section, we can write a set of instructions that participants will see when they fill out the survey.

* Next, we can change some formatting aspects, adjusting how our participants will see the survey:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_050.png]]

1. **Width of the survey page:** In this setting we can adjust how much of the screen width will be taken up by the survey. Unless there is a specific need to change this (e.g. it is known that the survey will be filled out on a specific device, and one wants to adjust the width based on that screensize), we can leave this on default.
1. **Logo:** We can add a logo to our survey page, if we wish so. a standard option for now.
1. **Size of the survey text:** We can adjust text size, which may be useful. For example, if the survey will be done on a handheld tablet device, it may be useful to increase the text size, to facilitate readability. 
1. **Font of survey text:** Here we can change the font as we wish. 
1. **Survey theme:** In this final cosmetic setting, we can change the color pallet of the survey.

* Note that below these settings, you can see an example of the survey, that updates with your changes.
* After this cosmetic changes to the survey instrument, we can make further customizations to the survey and its ease of access. Usually, you can leave most of these settings to the default and they’re only used in specific occasions, but we’ll discuss them all anyway, in case you ever need any of them:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_051.png]]

1. **Question numbering:** Here, we can switch between auto numbered questions, and manually numbered questions. Unless a specific numbering is needed, it is usually recommended to leave the questions auto numbered. This setting can’t be changed if one uses branching logic in the survey
1. **Pagination:** We can set whether the whole survey is shown on a single page, or divided over multiple pages, each containing one section (we’ll show you in a bit, how to make sections). Especially if the survey is very long, it may be beneficial to use multiple pages (see also [2.5.2.14: Begin new section](https://confluence.zhaw.ch/display/REDCAP/2.5.2.14%3A+Begin+new+section)). 
1. **Allow participants to download a pdf of answers:** With this option enabled, participants can download a copy of their answers after filling out the survey. This can be useful, if for example participants may need to reference certain data in future surveys. Let’s leave this disabled for now.
1. **Save a PDF of completed survey response to a File Upload field:** This setting can be used to also store a pdf of the answers within REDCap. Unless there is a specific need to do so, we recommend disabling this option, as this may increase the needed storage space quite a lot.
1. **Survey-specific email field:** This option can be used if certain survey instruments need to be sent to one person, and other survey instruments to another. For example, imagine you’re doing a medical study, and need to gather information from both the doctor and from the patient. In this case, we can have a field containing patient email addresses, and a field containing doctor email addresses. Note that this means that email addresses are stored within the dataset, and therefore the data will NOT be fully anonymous. This is therefore not recommended, unless you have a specific need for this approach. We will show you later how you can invite participants, without storing the email addresses directly in the dataset. 
1. **For 'Required' fields, display the red 'must provide value' text on the survey page:** Here, we can change whether the survey will indicate the failure to fill out a required field by a red warning text, or only a red asterisk. 
1. **Display the font resize options at the top of the survey page:** This option allows participants to change the font size if enabled. 
1. **Allow survey respondents to view aggregate survey results after completing the survey:** With this option, we can allow participants to see a summary of all results filled out by other participants. Unless there is a specific reason to demonstrate the findings to the participants, we can leave this option disabled.
1. **Text-To-Speech functionality:** Allows information to be read out loud on the webpage, to facilitate ease of access. Generally, unless we expect a participant pool that has a high representation of people who may struggle with written text, this option will be disabled. Note that this option is only available in certain languages, but English and most Swiss languages are included (German, French, and Italian).
1. **Show or hide the submit buttons:** This allows to hide the buttons to submit or switch pages on the survey. This setting should only be enabled, if you want to demonstrate the survey (e.g. for training purposes), but want to prevent data being submitted.
1. **Customize the text on the submit buttons:** Here, one can adjust the text on the survey buttons (submit, previous, next).

* Next, we can adjust some of the survey access options, in case we want to limit the accessibility of the survey in certain ways:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_052.png]]


1. **Response limit (optional):** With this option, we can limit the total number of survey participations that can be entered. We have the option to choose here whether we want to include only complete survey participations (i.e. where all needed information is added), or also incomplete ones. If we leave this option black, the number of participations is unlimited
1. **Time limit for Survey Completion (optional):** With this option, we can limit the time that is available to participants to complete the survey, after they have received the invitation to participate. Unless specified, there is no time limit. This time limit starts for each invited participant separately
1. **Survey expiration (optional):** With this option, we can provide an overall expiration time for our survey, after which the survey will go offline, and participants can no longer enter new data. Contrary to the previous option, this applies to all participants equally, independent of when they were invited to participate.
1. **Allow 'Save & Return Later' option for respondents:** With this option, we can give participants the opportunity to return and complete the survey later. This may be important to enable, to ensure (especially for longer surveys), that data is complete. Otherwise, participants will have no option to complete their survey, if for some they reason did not complete it at the first time. In this setting, we can also mark whether participants may, at a later time, still edit their answers.


* Finally, we can adjust some settings related to the termination of the survey. These settings affect what will happen after participants complete a survey, and the auto-termination of the survey (i.e. early termination, if specific conditions are met):

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_053.png]]

1. **Auto continue to next survey:** With this setting, we can enable that participants are brought to a screen where they can fill out the next survey immediately after they have completed the first survey. This can be useful when several survey instruments need to be filled out immediately, and there is no specific condition (i.e. time passed since the first instrument was completed) that needs to be fulfilled, before the next survey instrument should be filled out.
1.** Redirect to URL:** Alternatively, we can provide a URL to which the survey participants are led after completing the survey instrument. This can, for example, be useful, when we want to provide more information about the project to the participants, but only after they complete the survey.
1. **Survey completion text:** Default, the participants will see a short text when the fill out an instrument. You can provide any information you wish in this form.
1. **Prevent survey responses from being saved if the survey ends via Stop Action:** If this option is enabled, survey responses from participants that triggered the early termination, will not be saved. By default, all responses, including these that triggered early termination, will be saved. Generally, unless specifically wanted for some reason, we would suggest to leave the default setting: it is better to keep all entered data, and perhaps remove them during the clean-up phase, rather than not saving them, and perhaps later realizing you may still have had use for the data!
1. **Alternate Survey Completion Text (optional):** This option allows to enter an alternative text for the survey completion text, if the participant triggered the early termination.
1.** E-consent framework:** This setting allows one to enable the e-consent framework. If enabled, participants will be asked to provide their electronic consent, that all information provided is correct. A pdf with the consent will then be saved for each participant. A survey is not complete, unless a participant has provided this electronic consent.
1. **PDF auto-archiver:** If enabled, this setting will auto-archive the participants responses as pdfs, in a project-specific repository. From this repository, all responses can then be downloaded together.
1. **Send confirmation email:** With this setting, we can enable a confirmation email to be sent to the participants, upon completion of the project. This setting may be enabled, if we wish to provide participants with extra information when they complete the survey.

* After completing all those settings, click save, and your survey should now be enabled. Note that now, a green shield with a checkmark is displayed under “Enabled as survey”, indicating that the survey is indeed enabled (Figure 81). If we at some point would need to change the survey settings, or take this survey instrument offline again, we can simply click this green shield, or the button saying, “Survey settings”.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_054.png]]

## 2.5.1.8: Exercise 03: Making a medical questionnaire (1) - basic field and instrument operations
* In this exercise, you'll familiarize yourself with the basic operations that can be done with survey instruments and fields.
* To start the exercise, you can either 1) adapt exercise 02, 2) Make a copy of exercise 02 and adapt this copy (in case you want to keep a copy of each exercise, or 3) find the model solution of exercise 2 ([2.3.1: Exercise 02: Making a new project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#231-exercise-02-making-a-new-project)), load this xml file into REDCap, and adapt the model solution.
* To solve the exercise, perform the following operations:
    * Navigate to the online designer
        * Here, use the rename action to rename "Form 1" to "Patient information".
        * Create a new survey instrument, and name it "Doctor visit form".
    * Navigate to the "Patient information" form
        * Rename the "record_id" field to "patient_id", and rename the field label from "Record ID" to "Patient ID".
        * Create a new (short text) field called "patient_name", and write as field label "Patient last name".
        * Create a new (short text) field called "patient_first_name" and write as field label "Patient first name".
        * Rename the "patient_name" field to "patient_last_name".
        * Change the order of the fields so that "patient_first_name" appears before "patient_last_name".
    * Navigate to the "Doctor visit form".
        * Add a (short text) field called "visit_date" and add "Date of doctors visit" in the field label

**Solution**
* Word document containing the solution: <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_03/Solution%20to%20exercise%2003.docx" download="Solution to exercise 03.docx">Download here</a>

* Solution XML Template (compressed; unzip after download to use): <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_03/Solution%20to%20exercise%2003.zip" download="Solution to exercise 03.zip">Download here</a>

## 2.5.2: Field types/variable types
* In this section of the training material, we'll discuss all the different types of fields/variables that can be included in REDCap surveys.
* Please consider the following points when choosing a variable or form name:
    * Consider limitations of statistical software (length of name, don't start or end with numbers)
    * Use only commonly used abbreviations
    * Find self-explanatory names
    * DON'T use abbreviations with double meaning
    * Create a scheme with prefixes and stick to your system

### 2.5.2.1: General field information, and record ID
* As you can see in the figure below, REDCap will automatically create a first instrument, called “Form 1”, containing a single field:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_055.png]]
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_056.png]]

* This automatically generated field is named record_id, and is important in that it is used to identify unique entries in the data.
* Because of this, the **record_id variable always needs to come first on the survey, can not be deleted, nor moved.**
* As a standard, the record_id will be automatically be generated by REDCap as a numeric variable, but this option can be disabled, and one can use a different way of creating identifiers.
* Unless one has a specific reason to disable this automatic assignment of the record_id (for example one wants to import previous data in the project, that already uses or contains a specific record identifier), it is highly recommended to use the automated record assignment.
* Although we can’t delete or move the record_id, we can change certain aspects of it, if we want to. To change a field, one can click on the “edit” pencil (see Figure 53) to open the edit window. This will open a pop-up window (Figure 54), in which the changes can be made. Here, we can see that the field “record_id” has several characteristics:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_057.png]]

* **Field type:** This describes the type of data that is stored in the field. In this case, the record_id contains a text box, in which short text can be entered. 
* **Field label:** This is a text box, containing a description of the field, as will be seen by survey participants. It is therefore useful to provide a clear description, or instructions on what to fill out. 
* **Variable name:** The variable name is the name that will be associated with the data from this field. Important, **Variable names can only contain lower case, numbers, and underscores**. Spaces, uppercase letters, or special characters are not allowed in variable names.
* **Validation:** In case of short text boxes, the entered text can be validated if it follows a particular pattern e.g. should be a number, e-mail address, etc.
* **Identifier:** This describes whether the variable contains identifying information (e.g. a last name, phone numbers, addreses). and is therefore sensitive information. 
* **Field note:** Optional short info, to be displayed under the displayed text. This can for example be an instruction, such as "Limit the answer to 5 words" or which unit should be used "[m]".
* **Required fields:** One can mark fields as required, meaning that the value needs to be added. This is a **soft requirement**, and the user is warned, but **if a survey instrument is enabled as a survey, this becomes a hard requirement, and one can't proceed until the field is filled out.**

### 2.5.2.2: Short text box and validation
* Short text box fields allow the storage of short pieces of information, such as:
    * names
    * phone numbers
    * email addresses
    * short free answers (i.e. too many options for multiple choice)
    * dates
    * ...
* For example, a short text box can be used to ask participants of the survey about their date of birth
* Additionally, short text boxes allow us to validate a value, to check if:
    * It conforms to the expected format/pattern
    * The value is within the expected range
* To validate the entered value, select the expected format under "Validation". Options are:
    * Date/Datetime values
    * Email
    * Integer
    * Number
    * Phone (US)
    * Time
    * Zipcode (US)
    * Potentially, other validation methods may be added through the ontology services (not activated for ZHAW)
* For example, we can select "Date D-M-Y" for the date of birth, and REDCap will produce a warning if the entered data does not conform the the expected format
* Additionally, as we don't expect the participants to be born before or after a certain time, we can add a minimum/maximum value to the Validation
    * In the example below, REDCap will raise a warning if a a date of birth that is added, is prior to 1900, as our participants are highly unlikely to be over 120 years old:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_058.png]]

#### 2.5.2.2.1: Exercise 04: making a medical questionnaire (2): field validation
* In this exercise, you'll familiarize yourself with field validation, for different types of variables.
* To start the exercise, you can either 1) adapt exercise 03, 2) Make a copy of exercise 03 and adapt this copy (in case you want to keep a copy of each exercise, or 3) find the model solution of exercise 3 ([2.5.1.8: Exercise 03](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2518-exercise-03-making-a-medical-questionnaire-1---basic-field-and-instrument-operations)), load this xml file into REDCap, and adapt the model solution.
* To solve the exercise, adapt the project with the following changes
    * Navigate to the "Patient information" form.
        * We may want to add a way to contact our patient. Add a new Short text box field, name it "patient_email", add "Patient contact email address" as the field label, and under "Validation", select "Email".
        * Next, we may want to ask the number of times the patient has visited the doctor in the last year. Create a new short text box field, name it "patient_doctor_visits", and under field label, write: "How often did the patient visit a doctor in the last 12 months?". The answer to this question can only be a whole number, therefore select under "Validation" "Integer". Furthermore, we know that the expected number can not be negative. To make sure that only plausible answers are given, we can add under "Minimum" for the validation "0"
        * Next, we may want to ask when the patient was born. To do so, create a new field called "patient_birthdate", and add "Date of birth of the patient" as the field label. Under "Validation", select "Date D-M-Y". Note that you can select different date formats, depending on preference. We here can again provide some limits, to ensure data is entered in a plausible range. We can for example expect that none of our patients will be over a 120 years old, so we can enter "01-01-1900" as the minimum value. If we for example only will ask patients that are a minimum certain age (i.e. born before a certain date), we can also add a maximum. In our exercise, we'll indicate that only patients born before 2005 are eligible, so we can add "31-12-2004" as the maximum value.
    * Lastly, we may want to modify the visit_date variable, to also validate the entered data. First navigate to the "Doctor visit" form
        * Edit the "visit_date" variable, selecting "Date D-M-Y" under "Validation". We may only be interested in visits from 2023 on, so under minimum, enter "01-01-2023".

**Solution**
* Word document containing the solution: <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_04/Solution%20to%20exercise%2004.docx" download="Solution to exercise 04.docx">Download here</a>

* Solution XML Template (compressed; unzip after download to use): <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_04/Solution%20to%20exercise%2004.zip" download="Solution to exercise 04.zip">Download here</a>

### 2.5.2.3: Notes box
* Whereas the "Short text box" field is most useful for gathering short, text based answers (especially those that follow predictable patterns and can be validated), it is less suited for gathering longer, less structured text-based answers.
* For such questions, the "Notes box" field is most useful.
* This field can be used to collect for example opinions, or extensive descriptions that are asked from survey participants. For example:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_059.png]]

### 2.5.2.4: Calculated fields
* Calculated fields are fields that can be calculated from previously entered data, or from standard values, but where (for the calculation) no extra input from the participant is needed.
* Therefore, contrary to most other fields, participants will not be prompted to enter data.
* Instead, one can use the calculated field either to display the calculation to the participant, or simply for later use during data analysis.
* For example, we could use the calculated field to calculate the number of days between the birth of a baby, and the visit to the hospital for a medical checkup. This would look something like this:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_060.png]]

* Note that when you create the calculated field, you need to enter an equation. In this equation, you can use special functions, and refer to already collected variables, by enclosing the variable name between square brackets (piping; e.g. "[birthdate]"). More on these special functions and piping is explained later in this training material.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_061.png]]

### 2.5.2.5: Multiple Choice - Drop-down list (single answer)
* “Multiple choice” field labels, allow us to present participants with a set number of choices, from which they can choose.
* Answers will be displayed to participants as a drop-down list, where they can select the answer they want to input.
* This can help to streamline answers, by avoiding that participants enter the same answer, but slightly different than others.
* REDCap can efficiently store such data, if you provide a set of distinct possibilities, that the participant can choose from.
* To do so, go to the box labeled “Choices (one choice per line)”, and add the different possible answers, one per line. For example:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_062.png]]

* Note that after you enter these options, REDCap opens a new pop-up box, informing you that “Raw values for choices were added automatically” (see Figure below), and that numbers have been added to the box where you added the options.
* This because behind the scenes, REDCap encodes and stores multiple choice answers using numbers, rather than using the full text.
* This approach is more efficient in terms of memory usage, and allows REDCap to perform actions on the data more quickly.
* Alternatively, you can add numbering e.g. 0 for the answer "Nein" and 1 for the answer "Ja" manually or even change automatically added raw values for choices.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_063.png]]

* This does not affect user experience much, but **may affect if data is added through upload of CSV files**: in this case, **multiple choice options must also be encoded with the numbers in the CSV file**, for the upload to work. But don’t worry too much about this for now: if one were to upload a CSV file with data, and multiple-choice answers are stored as text rather than numbers, REDCap will warn you about this issue.
* Additionally, one can select the option “Enable auto-complete for this drop-down”. This option allows users to type one of the answers, and the fitting answer will be suggested. This can become very useful, when there are many options to choose from. 

### 2.5.2.6: Multiple Choice - Radio buttons (single answer)
Radio button fields can be created the exact same way as the drop-down list ([2.5.2.5: Multiple choice - Drop-down list (single answer)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2525-multiple-choice---drop-down-list-single-answer)).
The only difference being, that here results will be displayed as a series of answers, one of which can be selected:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_064.png]]

### 2.5.2.7: Checkboxes (multiple asnwers)
* Whereas the drop-down lists ([2.5.2.5: Multiple choice - Drop-down list (single answer)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2525-multiple-choice---drop-down-list-single-answer)) and radio buttons ([2.5.2.6: Multiple choice - Radio buttons (single answer)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2526-multiple-choice---radio-buttons-single-answer)) work well when the participants need to give a single answer, on some questions, we may expect more than a single answer.
* In this case, the “Checkboxes” field, allows us to store more than a single answer for a question. 
* In this format, you can enter a question and answers in much the same way as you did for the other multiple choice fields. However, contrary to the other field types, the answers will be diplayed in a list with checkboxes, where participants can select one or more of the answers. For example:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_065.png]]

### 2.5.2.8: Yes/No field
* In case of questions, where the answer will be a binary yes/no choice, we can use the REDCap “Yes – No” field type.
* Behind the scenes. REDCap efficiently stores the answer to such questions, by storing the “Yes” answer as a “1”, and the “No” answer as a “0”. Similarly as to the multiple choice questions), the yes and no answers are listed as options, with 1 and 0 respectively.
* However, contrary to the multiple choice fields, we here can't change the answers or the encoding.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_066.png]]

### 2.5.2.9: True/False fields
* To store binary data, REDCap can also use True/False fields. True/False fields function in exactly the same way as Yes/No fields do: the choices can’t be changed in the True/False fields, and correspond to 1=True, 0=False. 
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_067.png]]

### 2.5.2.10: Signature field
* With signature fields, survey participants can be asked to digitally input their signature, by drawing it on the screen of a tablet, or computer with touch screen.
* Note that this is not possible in combination with regular screens, and therefore one should only use these function if surveys will be collected using devices with touch screens.
* Collecting signatures may be important for consent reasons, but also limit anonymity, and should therefore be handled/stored with care, and be marked as identifying information.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_068.png]]

### 2.5.2.11: File upload field
* Aside from prompting just text info, REDCap also allows users to upload documents.
* Such a function can come in handy when some of the data is not easily included through a text prompt, or consists of non-text data.
* For example, imagine that you are doing a medical study, and as part of the study, participants undergo an X-ray scan.
* A “File upload” field allows participants or doctors to attach the X-ray image to the rest of the data.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_069.png]]

### 2.5.2.12: Slider field
* For some questions, we may want participants to evaluate or score a question using a quantitative scale. This can easily be done by using so-called “slider” fields in REDCap.
* Such slider fields provide a visual indication of a quantitative evaluation. 
* To make a slider field, we need to define the range of values that we want the variable to cover (e.g. 0-100).
* Additionally, REDCap allows us to provide up to three text values, to indicate qualitatively what these quantitative values correspond to. This may help participants to better understand the scaling. Here, we can for example enter "bad", "medium", "good".
* You can also check the “Display number values”, so participants can see the score, not just the visual slider.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_070.png]]

* After you click “save”, the new slider field should have appeared in the instrument, with a slider button:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_071.png]]

### 2.5.2.13: Descriptive text field
* To provide some information to our participants, we can use “Descriptive text” fields. These fields allow us to convey information to the participants, without them needing to fill out anything.
* In other words, these fields are purely informative, and do not store any participant responses.
* Additionally, we can use these “Descriptive text” fields to embed files, or videos/links in the survey.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_072.png]]

#### 2.5.2.13.1: Video/Image/PDF embedding
* Videos or files (image/pdf) can be embedded in REDCap in three ways, using descriptive text fields:

1. Embedding with links from video-platforms
1. Inclusion of local files
1. Embedding videos using HTML-code and iframe

**1. Embedding with links from video-platforms**
* Videos from large video-platforms (e.g. YouTube, Vimeo) can be directly embedded in descriptive text fields.
* To do so, create a new text descriptive text field, and add a field label (optional) and variable name (obligatory)
* Next, on the right side, add the video link under "Embed an external video".
    * Here, one can choose if the video is embedded in the text, or opened in a new pop-up window.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_073.png]]

* Now, the videos should be displayed in the survey

**2. Embedding local files**
* Local files can also be embedded in descriptive text fields
* This includes video files, pdf files, audio files, and images
* Note that videos that are attached as files, are attached as downloadable links, and can not be embedded in the text.
* Links, images, pdfs. and audio files can be embedded.
* To add a local file, first create a new text descriptive text field, and add a field label (optional) and variable name (obligatory)
* Then, click "file upload" and select the file you wish to add
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_074.png]]

* The file should now be available, either embedded in the text or as downloadable file
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_075.png]]

* This video can then be opened and viewed by participants

**3. Embedding with HTML-code**
* When one, for example, uses videos hosted on other platforms (e.g. Kaltura/Switchdrive), one can't directly embed videos with the link, but it is still possible to embed those videos using HTML code.
* To do so, create a descriptive text field, and give it a variable name.
* In the field label, add the following code, and change the red text to fit the needs of your video:
    * <video controls src="Link/to/video" type="video/format"></video>
    * Here:
        * Link/to/video: Source link to the video
        * video/format: Here, you need to specify the format the video has. For example, use video/mp4 for .mp4 files, video/webm for .webm files, video/mov for .mov files.
    * The "controls" option enables control buttons for the video (pause, play, mute, etc).
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_076.png]]

* **IMPORTANT:** The used video link should be the source link to your video, which is not necessarily the same link as the webpage on which you can see the video
    * If you are unsure of the link, or the video does not show up when you enter the webpage link, you can try to discover the source link with the following steps:
        * First, right click on the video, and select "Inspect" or "Inspect element":
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_077.png]]
        * Next, look through the source code for the section where you find the video source, and copy the weblink listed there, this is the source link for your video:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_078.png]]
* Now, your video should be embedded on the page, and can be watched by survey participants. Note that this may only be visible in the online survey, not the designer of the survey.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_079.png]]

### 2.5.2.14: Begin new section
* Survey sections allow us to divide parts of survey instruments, for example to display them on different pages.
* We’ll start by creating a first section. Click the “Add field” button, all the way at the top of the screen, and select “Begin new section”.
* For this type of field, we can only provide a field label, and no response from the participants is required. 
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_080.png]]

* Then click “save to add this first section to the survey instrument. Note that, because we clicked “add field” at the top of the instrument, the section now also starts at the top:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_081.png]]

* Any number of sections can be added. You may want to divide the survey by topic, or simply divide more or less equally by question number, to divide longer surveys over multiple pages.

* Note that, in order to have the sections be displayed on different pages, you will need to adjust the pagination option in the survey settings ([see also this section on survey settings](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2517-enabling-a-survey-instrument-as-a-survey)).

### 2.5.2.15: Dynamic SQL query
* SQL fields can be used to create relations between different REDCap projects, to create one-to-many or many-to one relations, that would not be possible within a single REDCap project.
* Using such queries, we can use results stored in project A to look up results in project B, and store that search.
* To give an example, say that we have two medical projects, one in which participants are reporting the use of drugs they are taking (Project A), and a second project in which the previously reported side effects of different drugs are stored (Project B).
* We can then use the SQL query, to use the drugs people are testing in Project A, look for all potential side effects they need to pay attention to in Project B, and store that result of the search again in Project A.
* Thus we have a convenient way to connect the information of both projects.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_082.png]]

### 2.5.2.16: Matrix of fields
* In some cases, especially when we have many questions that have the same type of answers, we may wish to use a “matrix of fields”.
* In essence, a matrix of fields is a collection of multiple choice questions that are listed together, for which all questions can be answered with the same selection of answer.
* Using such a matrix of fields can save time and effort, both on the project user side, and on the participant side.
* To make a matrix of fields, click the “Add matrix of fields button” under the “overall rating field”, which opens up a new pop-up window. We are first prompted to provide a “Matrix header text”. This text is an optional overall description or question that can be  given to the users to explain the question to them.
* Next, we can add matrix rows, which are the individual fields/questions that we want to ask within our matrix. Just like with individual fields, we have to provide a field label and variable name for each of the questions.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_083.png]]

* Note that we can only create matrix of fields using either [2.5.2.6: Multiple choice - Radio buttons (single answer)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2526-multiple-choice---radio-buttons-single-answer) or [2.5.2.7: Checkboxes (multiple answers)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2527-checkboxes-multiple-asnwers) fields.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_084.png]]

### 2.5.2.17: Exercise 05: Making a medical questionnaire (4) - Adding additional field types
* Now that you've learned about the different field types, let's expand the medical questionnaire with some new fields. In this exercise, you'll adapt the medical questionnaire by expanding the doctors visit form, and creating a new form, called "Health assessment form".
* To start the exercise, you can either 1) adapt exercise 04, 2) Make a copy of exercise 04 and adapt this copy (in case you want to keep a copy of each exercise, or 3) find the model solution of exercise 4 ([2.5.2.2.1: Exercise 04](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25221-exercise-04-making-a-medical-questionnaire-2-field-validation)), load this xml file into REDCap, and adapt the model solution.
* To solve the exercise, adapt the project with the following steps:
    * Navigate to the "Doctor visit form".
        * First we want to record the description of the symptoms by the patient. To record such unstructured text, we can create a new "Notes box" field. Give the field the name "visit_description_symptoms", and under the field label, write "In the patient's own words, what are the experienced symptoms?".
        * Next, we may want to include a more quantitative/formalized description of the different possible symptoms, according to severity. To do so, create a matrix of fields, with only single answers (radio buttons) possible. Under the choices, add "No symptoms", "Light severity", "Intermediate severity", "High severity", and "Extremely high severity". Unde the "field labels", add "Nausea", Headache", "Stomach ache", "Soreness of muscles", "Stiffness of muscles", and "Fever. As the corresponding ffield/variable names, add visit_nausea, visit_headache, visit_stomach_ache, visit_musche_sore, visit_muscle_stiff, and visit_fever. Name the whole matrix "visit_symptom_severity", and under the Matrix header, write: "Evaluate the severity of the following symptoms:".
        * Next, we may want to add a field where the doctor can indicate which medicine will be prescribed to treat the patient. Create a multiple choice field (single answer/radio buttons), called "visit_prescr_medicine", with the field label "What medicine is prescribed to treat the patient?". Under the choices, add "Paracetamol", "Dafalgan", "Immodium", "Motilium", and "Other"
        * Next, we may want to record the prescribed dosage of the medication. Create a new short text box field, name it "visit_medicine_dosage", and indicate as field label "Provide the dosage of the active component of the medicine. Under validation, select number, and indicate "1" as the minimum value, as the dosage is expected to be strictly positive. Finally, under "Field note", you can provide information of the dosage unit, so write here "[mg]".
        * We also may want to indicate the frequency that the medication is taken. Create another short text box, name it "visit_medication_frequency", and write "Provide the frequency of medication useage" in the field label. Under validation, select "Integer", and add 1 as the minimum. We again here want to provide information about the unit, so under "Field note", add "[Doses/week]".
        * This form has two main sections, a section where the health is assessed, and a section discussing medication. We may way to make this separation clear. To do so, create a "Begin new section" field between the matrix of fields, asking about the symptoms, and the question about the prescribed medicine. Under field label, write "Information about prescribed treatment.".
    * Next navigate back to the list of instruments, and create a new instrument with the name "Health assessment form". Then navigate to this instrument to edit it. In this instrument, we'll evaluate how well the patient is responding to the treatment.
        * First create a new slider field, to inquire how the patient is feeling overall. Name the field "health_overall", and under the field label, write "Evaluate how healthy you are feeling, with 10 indicating best possible health, and 0 indicating worst possible health.". Limit the slider in values from 1 to 10, and add "Worst possible health" and Best possible health" to the left and right label respectively.
        * Then, let's ask if the patient feels that the medicine is helping them. Create a Yes/No field, name it "health_medicine_effect" and under field label, write "Do you feel the medicine is helping to improve your health?"
        * Finally, let's create a field to ask if the patient is experiencing side effects. To do so, create a multiple choice field (with checkboxes/multiple answers, as patients may be experiencing multiple side effects). Name the field "health_side_effects", and under field label write "Do you experience one or more of the following side effects?". Add the following options under Choices: "Dizziness", "Light-headedness", "Distracted", "Strong thirst", and "Moodiness"

**Solution**
* Word document containing the solution: <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_05/Solution%20to%20exercise%2005.docx" download="Solution to exercise 05.docx">Download here</a>

* Solution XML Template (compressed; unzip after download to use): <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_05/Solution%20to%20exercise%2005.zip" download="Solution to exercise 05.zip">Download here</a>

## 2.5.3: Advanced functionality for fields and survey instruments
* In this part of the training material, we'll introduce more complex functionality that can be used with REDCap fields and survey instruments.
* This includes branching logic (making fields conditional), piping (using stored information from other fields), using action tags (assigning special actions or functionality to fields), and using smart viariables.
* Use advanced functionality for the fields of survey instruments at the end (embed fields and add branching logic after all questions have been entered)

### 2.5.3.1: Variable piping
* Piping is a way in which we can use previously collected information in our survey instruments, and refer to it in a suite of spaces, including (but not limited to) in field labels, multiple choice options, descriptive texts, survey invitation emails, etc.
* This can be a very useful tool, to remind participants of their answer, personalize emails or messages, and use pre-existing information for calculations.
* To use piping, we can use square brackets [], with the variable name enclosed, to refer to an existing variable.
* For example, if we want to refer to a variable called “participant_age”, we would use [participant_age].
* You can also read more about piping when you click the “piping” button under “how to use”, in the pop-up window in REDCap.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_085.png]]

### 2.5.3.2: Branching logic
* Sometimes, it does not make sense to ask participants a question if they have given a specific answer before.
* For example, imagine you're doing a medical study, where you want to ask people whether they experienced side effects from a specific drug.
* Luckily, REDCap has a built-in function, that allows us to design surveys in such a way, that certain questions are hidden from the participants, unless they fulfill certain criteria.
* Although you may say that seeing an extra question is not such a problem, things get more complicated when you have many questions that only need to be filled out by certain participants: you don’t want to overwhelm your participants with a list of 100 questions, if they will only need to fill out 10 of those in the end.
* Here, branching logic provides the solution: it allows us to specify whether a question is shown, depending on the previous answers given.
* Branching logic can be accessed by clicking the green branching arrows, at the top of a variable field:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_086.png]]

* If we click the green branching arrows, a new pop-up window will open, where we can specify the conditions under which this field/question is presented to the participant.
* Here, the conditions can be entered two ways: by writing them out in code form, or by selecting the conditions from the Drag-N-Drop logic builder.
* Start out by using the second option, but doing so will create the code as well, for you to see:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_087.png]]

* To do so, simply select the conditions you want to apply from the left side of the logic builder to the right side.
* When applying these conditions, one can choose whether all specified conditions need to be true, or any.
* Note however that for more complex conditions, where for example condition A has to be true, and either condition B or condition C needs to be true, one has to use the coding approach for the branching logic, as these conditions are too complex to build with the Drag-N-Drop option.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_088.png]]

* Note that REDCap has automatically translated these conditions for the branching logic to code form.
* In REDCap, Variable names (for branching logic, piping, calculated fields) are referred to in square brackets, whereas values are referred to between apostrophes.
* Note also, that REDCap stores the multiple-choice answers as numbers.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_089.png]]

### 2.5.3.3: Action tags
* Action tags are ways to add special functions or characteristics to our fields.
* The action tags can be added when adding a field, by clicking the "Action tags/Field annotation" part at the bottom of the pop-up window, when editing fields:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_090.png]]

* Clicking in the "Action Tags/Field Annotation" field will open a new pop-up window, where action tags can be added, as well as the logic when the action tags should be applied:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_091.png]]

* We will not discuss every single action tag in detail here, but give a couple of useful examples. For a full list, click the red "@Action tags" button, to view a list of action tags.
* Examples:
    * "@CHARLIMIT": Limit the number of characters that can be entered in a response by participants
    * "@HIDDEN": Hide a field from view for the participants. This can be handy for example when you may wish to calculate a field, without the participants seeing the calculation.
    * "@FORCEMINMAX": Normally, the minimum/maximum values for field validation only yield a warning, but this action tag will force the limits through validation.
    * "@IF": Used to build conditional statements for the action tags.
    * "@MAXCHECKED": Limits the number of answers that can be checked in a multiple choice question.
    * "@MAXCHOICE": Limits the number of times a single answer from a multiple choice option can be picked, accross all participants (e.g. when dividing participants in groups, limit the nnumber of entries per group).
    * "@TODAY": Obtain the day at which the survey is opened/filled out by the participant.

### 2.5.3.4: Smart variables
* Smart variables are a special type of variables that we can refer to in REDCap field labels, emails, etc.
* Referring to smart variables works similar as piping, by enclosing the variable name in square brackets [].
* Contrary to regular piping, smart variables are not variables that we collected from survey participants. Instead, smart variables refer to variables that are linked to the project structure, information of the REDCap user, email links, etc.
* We will again not give a complete link of all smart variables, but will provide some examples below. To get a complete list of all smart variables, you can, from the "edit field" pop-up window, click the green "Smart variable" button:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_092.png]]

* Examples:
    * [user-email]: Fetch the email address of the current REDCap-user.
    * [record-name]: Fetch the name of the current record in the REDCap project.
    * [instrument-name]: Fetch the name of this survey instrument.
    * [new-instance]: Create a new instance of this survey instrument (for repeating instruments only, see later).
* Additionally, smart variables can be used to calculate some simple statistics, for example:
    * [aggregate-mean:fields:parameters]: Calculated the mean value accross the records in the projects, for the field(s) specified
    * [pie-chart:field:parameters]: Create a pie chart for the field values.

### 2.5.3.5: Field embedding
* In some cases, different fields/questions may be connected to each other, and in this case, we may wish to present the fields together.
* Here, field embedding can help. Field embedding is a way to link and display questions together.
* Note that under “Variable name”, there is a button with extra explanation on Field embedding, right next to the “Piping” button.
* To embed one field in another, put the name of the field that has to be embedded in curly brackets, and place it in the field label of the other field.
* E.g. to embed question B in question A, we place {question_b} in the Field label of question A:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_093.png]]
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_094.png]]

Note however that the field label of question B is not copied along in the field label of question A, and you have to write it again!
To see how the embedded field is displayed to the participants, you have to enter e test record.

### 2.5.3.6: Exercise 06: Making a medical questionnaire (5) - Advanced field functions
* In this exercise, you'll practice some of the more advanced functions you can use with survey fields. 
* To start the exercise, you can either 1) adapt exercise 05, 2) Make a copy of exercise 05 and adapt this copy (in case you want to keep a copy of each exercise, or 3) find the model solution of exercise 5 ([2.5.2.17: Exercise 05](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#25217-exercise-05-making-a-medical-questionnaire-4---adding-additional-field-types)), load this xml file into REDCap, and adapt the model solution.
* To solve the solution, complete the following tasks:
    * Navigate to the "Doctor visitation form".
        * Create a new variable, to determine the total dosage of medicine prescribed per week. To do so, create a calculated field called "visit_dosage_per_week", and write "Total dosage per week" as the field label. In the equation, pipe the "visit_medicine_dosage" and "visit_medication_frequency", and multiply them to calculate the weekly dosage. This field may be of interest for the analysis, but not so much to see for the doctor who fills out the report. Therefore, use an action tag to hide the field in the survey.
        * We also may want to ask which medicine is prescribed, if the doctor selects "other" on the "visit_prescr_medicine" field. Create a new short text box field under this field, and name it "visit_prescr_other". Under the field label, add "If other, which?". It only makes sense to show this field if the doctor actually indicated "other" in the previous question. Use branching logic, to hide the question unless the doctor has chosen the other option.
        * Lastly, we can imbed this field on the question above, so it appears directly in the multiple choice question. Change the "other" answer to "Other. If so, please specify: ", and embed the field directly after the answer.

**Solution**
* Word document containing the solution: <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_06/Solution%20to%20exercise%2006.docx" download="Solution to exercise 06.docx">Download here</a>

* Solution XML Template (compressed; unzip after download to use): <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_06/Solution%20to%20exercise%2006.zip" download="Solution to exercise 06.zip">Download here</a>

## 2.5.4: Making snapshots of instruments
* Now that you have created your instruments, it may be wise to make a snapshot of it.
* When we are editing surveys, we may want to experiment with new ideas of formats  from time to time, but still be able to revert to previous versions, when the idea doesn’t pan out. 
* Here, snapshots allows users to "version control" survey instruments, making it easy to revisit changes made in the past, or revert the survey instruments to a previous state, if you are unhappy with the new changes.
* We recommend you make snapshots regularly, especially on projects with many users. It does not take much space, and may save you a lot of time in the future!
* One can see the different snapshots of a project when one navigates to the “Project revision” tab, starting from the project home or project setup page. There, you will see a list of the current snapshots that have been saved so far:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_095.png]]

* To make a new snapshot, navigate to the “online designer” page. There, at the top of the page, you’ll find a button “Create snapshot of instruments”:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_096.png]]

* Click this button, and a new snapshot will be created. Now, a now snapshot will have appeared in the snapshot list.
* The new snapshot can be compared with the previous one, and the dictionary table downloaded, to revert the project to a previous state.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_097.png]]

## 2.5.5: Marking the survey as completed
* Now that we have finished designing and enabled our survey instruments, we can mark them as complete in the “project setup” page.
* To do so, navigate back to the “Project setup” tab.
* There, under “Design your data collection instruments & enable your surveys”, you can now click the “I’m done” button, to mark the survey instruments as completed.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_2/Image_098.png]]

* Note that, while it is in principle possible to still make changes to survey instruments, as long as the project in still in development phase, it is highly recommended to not do so until you revert this setting to "not completed", to avoid errors, especially on collaborative projects.
* For example, other users may start scheduling surveys, and your edits may jeopardize their scheduling, if you make changes to some survey fields (e.g. contact email fields).

### 2.5.5.1: Exercise 07: Making a medical questionnaire (6) - Data sensitivity and obligatory fields
* In this exercise, you'll practice how to ensure sensitive data is treated confidentially, and how to make fields obligatory.
* To start the exercise, you can either 1) adapt exercise 06, 2) Make a copy of exercise 06 and adapt this copy (in case you want to keep a copy of each exercise, or 3) find the model solution of exercise 6 ([2.5.3.6: Exercise 06](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-2:-Development-phase-%E2%80%90-designing-surveys#2536-exercise-06-making-a-medical-questionnaire-5---advanced-field-functions)), load this xml file into REDCap, and adapt the model solution.
* To solve the exercise, complete the following tasks:
    * Navigate to the "Patient information form".
        * Here, the first name, last name, birth date, and email address of the patient are sensitive, as they can identify the patient, and should not be exported in the final dataset. Mark for all these variables as "Identifier" in the dataset.
        * We also can't contact our patients unless we have an email address. Therefore, mark this field as a required field.
    * Navigate to the "Health assessment form".
        * Here, we may need the overall assessment of health to perform our analyses. Therefore, also mark the "health_overall" field as required.
    * Navigate back to the list of instruments, and make a screenshot of the instruments.
    * Finally, navigate back to the project settings, and mark that we are done with the design of the survey instruments.

**Solution**
* Word document containing the solution: <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_07/Solution%20to%20exercise%2007.docx" download="Solution to exercise 07.docx">Download here</a>

* Solution XML Template (compressed; unzip after download to use): <a href="https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/raw/main/Exercise_Solutions/Exercise_07/Solution%20to%20exercise%2007.zip" download="Solution to exercise 07.zip">Download here</a>
