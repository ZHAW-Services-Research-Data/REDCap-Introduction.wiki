In this first section, we will introduce users to the principles of REDCap, give an overview of the REDCap website structures and features, and introduce how to create and manage REDCap projects.

### Table of Content
* [Part 1: Introduction to REDCap](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap)
    * [1.1: Read before starting](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#11-read-before-starting)
        * [1.1.1: About REDCap](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#111-about-redcap)
        * [1.1.2: Main Features](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#112-main-features)
        * [1.1.3: REDCap principles](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#113-redcap-principles)
            * [1.1.3.1: Projects](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#1131-projects)
            * [1.1.3.2: Users](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#1132-users)
        * [1.1.4: Recommended Training Materials](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#114-recommended-training-materials)
    * [1.2: Get an account and log in](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#12-get-an-account-and-log-in)
        * [1.2.1: Setting up your Edu-ID account](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#121-setting-up-your-edu-id-account)
        * [1.2.2: Activating two-factor authentication](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#122-activating-two-factor-authentication)
        * [1.2.3: Create a REDCap account](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#123-create-a-redcap-account)
    * [1.3: Overview of the REDCap website and pages](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#13-overview-of-the-redcap-website-and-pages)
        * [1.3.1: My Projects](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#131-my-projects)
            * [1.3.1.1: Organizing projects in folders/categories](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#1311-organizing-projects-in-folderscategories)
        * [1.3.2: New project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#132-new-project)
            * [1.3.2.1: Exercise 01: Make a REDCap project](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#1321-exercise-01-make-a-redcap-project)
        * [1.3.3: Help and FAQ](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#133-help-and-faq)
        * [1.3.4: Training Videos](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#134-training-videos)
        * [1.3.5: Profile](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#135-profile)
    * [1.4: Overview of project stages](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-1:-Introduction-to-REDCap#14-overview-of-project-stages)

# 1.1: Read before starting
## 1.1.1: About REDCap
REDCap (Research Electronic Data Capture) is a secure web application, developed by Vanderbilt University, for the design and management of surveys and databases. The software is used by more than 6500 institutions, including more than 80 institutions in Switzerland. REDCap is available for use at no cost for Consortium members (non-profit organizations), such as the ZHAW. The software allows one to design surveys, collect data, process it (i.e. making calculations, summaries), and exporting the output to a suite of formats, including text-based output files (e.g. csv files), and data objects usable directly in statistical software (csv files + Rdata scripts, Stata scripts, SPSS scripts, Tableau scripts, to read in the data and prepare it for statistical analysis).

Because REDCap allows the users to create reproducible projects, including version control of survey instruments (“creating snapshots of instruments”; discussed later in the training), its structured storage of data, and possibilities to export data and project files to other formats, the ZHAW Services Forschungsdaten tries to promote the usage of REDCap, as a tool that facilitates open and reproducible research data. To this end, ZHAW hosts their own REDCap server, regularly maintained and updated by the IT department, with regular backups, to ensure researchers can use the tool with as few as possible technical issues, and with little risk of accidental loss of data. The supported server is built in such a way that survey participants or data collectors can easily participate in surveys, but that data itself is protected, and can only be accessed with those individuals that have access rights. Additionally, ZHAW Services Forschungsdaten provides support with specific problems, provides trainings on request, and tries to foster a community of users, that can also support each other, and facilitate the transfer of knowledge related to the use of REDCap.

## 1.1.2: Main Features
* Projects with highly customizeable settings and user access rights
* Streamlined development process that guides through development and testing of a project
* Coding-free creation of data capturing forms (so-called instruments)
    * Online Designer in real-time
    * Offline through so-called data dictionaries (excel sheets that can be uploaded)
* Ensuring data integrity:
    * Plausibility checks with approval process when updating instruments during data collection phase
    * Complete audit trail (possible to trace what each user modified in a project)
* Supporting safe and error-free data entry
    * Validation rules
    * Branching logic
* Surveys with built-in tools to distribute your survey link
* Report generation with built-in descriptive statistics
* Several data export formats
* Advanced features commonly needed in research
    * Anonymization
    * Support of longitudinal studies
    * Support of study arms
    * Support of randomization

## 1.1.3: REDCap principles
### 1.1.3.1: Projects
**Create a project**
* From scratch
* From a template

**Project Flow**
* Development
    * Design, implement and test your instruments
    * Ask others (colleagues, research staff) to test your survey/instrument
    * Test data export
* Production
    * Data collection
    * Changes of instruments are checked for potential data loss and keeping data integrity

### 1.1.3.2: Users
REDCap allows a fine granular definition of user access rights. When adding a person to a project, you can either choose custom user rights, or you can define roles, e.g. a role that only allows data input or a role that only allows de-identified data export for analysis. As a general guideline, grant access to project members as needed according to their role in the project and according to any other definitions from ethical approvals, collaboration contracts, etc. that might apply.

## 1.1.4: Recommended Training Materials
* Videos available when logged in into REDCap
* Detailed overview to get you started: [Overview and tutorial](https://redcap.vanderbilt.edu/consortium/videoplayer.php?video=redcap_overview03.mp4&title=A%20General%20Overview%20of%20REDCap&referer=redcap.zhaw.ch%7CGeneral)
* Training for data entry staff: [Entry](https://redcap.vanderbilt.edu/consortium/videoplayer.php?video=data_entry_overview_02.mp4&title=An%20Overview%20of%20Basic%20Data%20Entry%20in%20REDCap&referer=redcap.zhaw.ch%7CData)
* ZHAW REDCap Introduction Training

# 1.2: Get an account and log in
* ZHAW Employees, students, as well as external collaborators can access REDCap via Edu-ID.
* To do so, the following steps have to be followed:
    * Set up Edu-ID account
    * Activate two-factor authentication in Edu-ID
    * Create your REDCap account

## 1.2.1: Setting up your Edu-ID account
* After navigating to https://redcap.zhaw.ch/, you will be prompted to log in using Edu-ID, and to select your affiliation:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_000.png]]
    * If you already have an Edu-ID, you can immediately log in, and create your REDCap account (see 1.2.3 below).
    * If not, select "Create account" to make your Edu-ID account.
    * Doing so will prompt you to enter your details. Provide your name, personal email address, and create a secure password:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_001.png]]
* After entering the details, you will receive an email to confirm your account and activate it.

## 1.2.2: Activating two-factor authentication
* Navigate to your Edu-ID account page (https://eduid.ch/ → Account settings).
* There, go to Two-Step login to activate two-factor authentication:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_002.png]]
* There, select "Authenticator App" to set up the two-factor authentication using an authenticator app of your choice (either Microsoft authenticator or Google authenticator).
    * The webpage will have generated a QR code that you can scan with your authenticator app of choice, and add the account to the authenticator app
    * Next, give in the 6-digit code generated by the authenticator app on the Edu-ID website, to activate the two factor authentication.
    * The authenticator app should now be linked to your account, and Edu-ID will generate recovery codes in case you lose your authenticator app or phone.
        * Store these recovery code on a very secure place, as they can be used to get access to your account!
* Two factor authentication should now be active on your profile:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_003.png]]

## 1.2.3: Create a REDCap account
* Navigate back to https://redcap.zhaw.ch/, and login using your Edu-ID account.
* After logging in for the first time, you will be taken to a page, where you can enter your personal details (name, email, phone, etc).
    * After filling out these details, you should receive a verification to email to verify your email and activate your account. Use the link, activate your account, which should take you back to the REDCap login page.
* After registering this way, in the future you should be able to immediately log in using Edu-ID, and be taken to REDCap.
* ZHAW Employees will automatically be granted the right to create REDCap projects, but note that this process may take a couple of minutes. If after several minutes you still are not able to create projects, please contact the REDCap administrator. 
* External collaborators do not standard have the permission to create projects on the ZHAW REDCap server. Should you need this right, please contact the REDCap administrator at the ZHAW, along with the contact details of your ZHAW collaborators who are working on the project with you.

# 1.3: Overview of the REDCap website and pages
Before you start making a first survey or database, we will discuss in this section the structure of the REDCap website, and where you can find all the pages you may need to use. At first when you log in, you will see the REDCap homepage. This page provides a quick overview of REDCap’s functions, as well its different pages you might use. We here briefly list each of those pages, and show the layout of all of those pages, to give you a short explanation on what one can do on each page. For the most important pages, we also provide an overview of how it looks, and discuss the functions in more detail.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_004.png]]

* **A. Homepage:** this link leads back to the homepage, where you already are when you login. You will likely mostly use this button if you’re unsure where you need to find something, and want to go back to the overview of all pages
* **B. My Projects:** this page shows all the projects that you have access to. These are either projects that you yourself have created, or projects that another person has added you to, and has given you rights to view, change, or manage this project.
* **C. New project:** This link is used when one wants to create a new REDCap project. It will take you to a new page, where you can name and define the new project. After creating a project this way, it will from then on appear under “My Projects”.
* **D. Help and FAQ:** This page lists answered questions related to the use of REDCap. One can search these questions based on general topic, or look for specific keywords, in order to find a solution to one’s problem. We recommend first searching among these questions if you run into a problem, but if the answer is unclear, or not listed in this section, the ZHAW Services Forschungsdaten can be contacted on [researchdata@zhaw.ch](mailto:researchdata@zhaw.ch) for further inquiry, and we will try to resolve the problem as quickly as possible.
* **E. Training videos:** This page provides further aid for those new to REDCap. Here, a number of introduction videos are listed on a range of topics on the use of REDCap, that can be watched for introduction to specific topics, and that can show the usage of REDCap.
* **F. Send-it:** This link leads you to a feature that can let you send data securely to others (e.g. sending data securely to partners on the project). This feature is normally not used often, as the preferred method of sharing data with project partners would be to give them, for example, access to export the data from the project directly (see later under “User rights”).
* **G. Messenger:** This link opens a sidebar that can be used to communicate with other REDCap users/project collaborators, if communication directly via REDCap is preferred over using email.
* **H. Profile:** The profile page can be used to update personal and contact information, update user preferences in REDCap, or update two-factor authentication.
* **I. Log out:** This link can be clicked to log out from REDCap, when one is finished working. Note that if one doesn’t click log out, but instead just closes the tab of the browser, one will stay logged in for approximately half an hour longer. If someone were to reopen REDCap, they would be able to still access your account and projects during that time. Therefore, make sure to always use the log out button, when using REDCap from a public device or personal device that others may have access to.

## 1.3.1: My Projects
In the “My Projects” page, users can access, manage, and organize all their projects. On this page, all active projects that you made or are a member of are listed. For each project, you can see the name, the Process ID (PID), the number of recorded records (i.e. entries in the dataset), the total number of fields (i.e. questions/variables in a survey or dataset), the total number of instruments, the type of survey (e.g. regular or longitudinal data), and the status (development stage, production stage, clean-up and analysis stage; see below for more details on the project stages). Note that projects that have been completed (i.e. marked as completed) will no longer appear under “My projects”, as they are no longer active.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_005.png]]

### 1.3.1.1: Organizing projects in folders/categories
Note that it is possible to organize projects that belong together according to topic or other desired structure. Projects that are not assigned to any specific folder, are instead listed under the “Unorganized Projects” folder.
* One can organize projects by clicking the button “Organize” written in green, on top of the page, next to “My Projects”. When doing so, one comes to a page where one can either create new folders or assign projects to specific folders.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_006.png]]

* For example, one can create a new folder “Practice”, to which one then can assign projects. To do so, I enter the name “Practice” under step 1, and press “Add”.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_007.png]]

* This will open a new pop-up box, in which one can confirm the name, and change the text colour/background colour of the project

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_008.png]]

* Now, the new folder will appear in the list of folders. One can then assign projects to this new folder, by selecting the folder “Practice” under step 2, and marking  projects with a checkmark, to include them in this folder. 
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_009.png]]

* Any projects added to a folder this way, will now appear in that folder, under the "My Projects" page.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_010.png]]

## 1.3.2: New project
* Under the “New Project” page, one can create a new REDCap survey. In order to initiate the new project, a name has to be provided, that will be used to display the project under “My Projects”. Additionally, one has to provide a purpose for the project from the dropdown list. You will most likely select either “Practice/just for fun” or “Research”, depending on whether you are creating the project just to get to know REDCap, or you are preparing a survey you intend to use to collect actual data.
* Additionally, one can also assign the project to a specific project category/folder, by checking the “Assign project to a Project Folder?” box, and subsequently checking one or more boxes, to select all project folders you want to add the project to. Note that if one does not assign the project to a specific folder, it will be listed under “Unorganized projects” on the “My projects” page.
* It is also optionally possible (but highly recommended!), to include a description or goal for the project, under “Project notes”. This may facilitate understanding or finding the project for any collaborators, or for yourself in the future.
* Lastly, one can select from what basis to start a new project:
    1. Empty Project (blank slate): Select this option if you are designing a project from scratch, designing the survey entirely from the beginning.
    1. Upload a REDCap project XML file: This option can be selected if you are using another project as the basis for your new survey. In this case, one can upload the xml file to import the structure of the old project, and adapt the new project from the old project structure.
    1. Use a template: This last option can be chosen if you want to use one of the available REDCap templates on the ZHAW REDCap server.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_011.png]]

### 1.3.2.1: Exercise 01: Make a REDCap project
* In this exercise, you should make a new project, and call it "Exercise 01: making a project"
* Classify the project as "Practice/Just for fun"
* Assign the project to a folder where you will save any future exercises. Note that you first may need to create a folder to do so
* Enter a description of the project under "Project notes"
* Start the project from a template, and select "Basic demography"
* Finally, find the project in the "My projects" page
* To see the solution to the exercise, you can view the next section:

**solution**
* First make a folder where you can store your new project.
    * To do so, navigate to "My Projects", and click on "Organize".
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_012.png]]
    * This will open a new pop-up window where you can create a new folder, by entering a new folder name, and clicking "Add".
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_013.png]]
    * Then you can edit the folder, by changing the name, folder colour, and text colour. For example, I've made a folder with the name "REDCap_Training_Exercises", and assigned it a yellow colour, and black text colour.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_014.png]]
* Next, you can create a new project by clicking the "New project" button 
    * Note how the Project title, Project purpose, Project folder, and Project creation options have been filled out in the image below.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_015.png]]
* After creating the project, it should now be visible under "My projects".
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_016.png]]

## 1.3.3: Help and FAQ
On the help and FAQ page, REDCap users can find a list of questions with answers, related to the use of REDCap. These questions are ordered according to the following topics, for ease of searching:
* General
* Project Setup/Design
* Data Collection Instrument Design
* Data Entry/Collection
* Communicating from REDCap
* Applications
* Making Production Changes
* Optional Modules and Services

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_017.png]]

One can also use the keyword search to find specific topics. For example, if I have questions related to using Branching logic (discussed later in the training), I can search for “Branching logic”, and go to the “Data Collection Instrument Design”, to find questions related to using branching logic during the design of surveys.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_018.png]]

## 1.3.4: Training Videos
On this page, one can find a series of shorter (few minutes) to longer (approx. half an hour) videos related to different topics on the use of REDCap. These videos provide a good introduction to the use of REDCap, as well as a good way to refresh one’s knowledge on specific topics.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_019.png]]
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_020.png]]

## 1.3.5: Profile
On the “Profile” page, you can update your personal information, as well as change user preferences for REDCap. Under “Basic information”, users can input their name and contact details, including email and phone address. Additionally, here users can update/change their two-factor authentication (2FA) settings, to enable login with authenticator apps on smartphone such as Google authenticator or Microsoft authenticator. 

Under “User preferences”, REDCap users may adjust their personal preferences related to formatting of date and time variables, number formatting, and standard delimiters for text (csv) based file input. This may be useful to adjust, if one knows that one will do repeated data import, from a standardized file type (e.g. when one always uses semicolon (;) separated csv files, containing numbers using comma (,) as field separator). Lastly, users can adjust the settings for notifications, related to messages from REDCap projects, in which they are participating.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_021.png]]
_User profile_

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_1/Image_022.png]]
_User preferences_

# 1.4: Overview of project stages
Now that you have had an introduction to the structure of the REDCap website, we will discuss the creation of a REDCap project and introduce the different project stages. We here give a brief overview of the different project stages, and then discuss them in more detail, in the next major sections of the training material.
* **Development phase:** During the development phase, the project is designed and tested. This entails defining the settings and modules that are needed for the project, designing the survey instruments, testing the project using simulated data and testing of survey instruments (e.g. automated survey emails) by project collaborators.
* **Production phase:** After the project has been designed and thoroughly tested in the development phase, it is moved to the production phase. Typically, the test data is removed in order to move from the production phase to the development phase, after which the actual data is collected.
* **Clean-up/Analysis phase:** When data collection has been completed, the project is moved to the clean-up and analysis phase. During this phase, data collection is disabled, and no new entries can be added, unless the project is moved back to the production phase. This phase can be used to clean-up the data (e.g. remove incomplete entries that are not usable). Summary reports can be created directly in REDCap, and one can prepare output formats to export data or reports in a suite of different formats.
* **Completed project:** Lastly, when a project has been marked as completed, it is no longer possible to interact with the project in any way. The project will no longer be listed under your projects, and data can no longer be exported. Note that the project and all data remain stored onto the REDCap server indefinitely, ensuring that the data is protected, but it can’t be interacted with until a REDCap administrator restores it to the Clean-up/analysis phase.