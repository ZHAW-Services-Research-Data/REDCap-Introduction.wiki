* Now that we’ve completed the project, we can discuss how to enter data into the project, and perform testing of the surveys, before we continue to the production phase of the project.
* We have several ways in which we can enter the data into the project:
    * Upload of csv files
    * Upload of xml files
    * Manual entry on the redcap website
    * Sending out the surveys
    * Data collection with the REDCap app
* We'll discuss each of those methods in detail in this part of the training material.

### Table of Content
* [Part 4: Development phase ‐ entering data and project testing](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-4:-Development-phase-%E2%80%90-entering-data-and-project-testing)
    * [4.1: Data entry via csv files](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-4:-Development-phase-%E2%80%90-entering-data-and-project-testing#41-data-entry-via-csv-files)
    * [4.2: Data entry via xml files](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-4:-Development-phase-%E2%80%90-entering-data-and-project-testing#42-data-entry-via-xml-files)
    * [4.3: Manual data entry](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-4:-Development-phase-%E2%80%90-entering-data-and-project-testing#43-manual-data-entry)
    * [4.4: Sending out participant invitations](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-4:-Development-phase-%E2%80%90-entering-data-and-project-testing#44-sending-out-participant-invitations)
    * [4.5: Testing adding data, and moving to production phase](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-4:-Development-phase-%E2%80%90-entering-data-and-project-testing#45-testing-adding-data-and-moving-to-production-phase)

# 4.1: Data entry via csv files
* When creating REDCap projects to store or complete existing data, the most efficient way to enter that data is to use the “Data import tool”.
* This tool can be accessed by clicking on the link on the left side of the screen, under “Applications”:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_000.png]]

* When having to upload large amounts of data from a different source (e.g. stored excel files), it makes most sense to use this tool, to ensure that no errors occur during manual entry of data.
* When using the data import tool, it is important to pay attention to a couple of points:
    * The csv sheet needs to exactly match the variable names to those in the REDCap project. This includes all lowercase names, and no special characters except underscore.
    * The first variable MUST be the record_id.
    * On the REDCap website, you must specify the format of the dates, if any are included, and the dates in the csv sheet must match one of those two formats, even if a different format is used within the REDCap project.
    * You must also specify the used delimiter in the sheet.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_001.png]]

* To facilitate this process, a template can be downloaded from the REDCap page, that you can use to format the data for upload:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_002.png]]

# 4.2: Data entry via xml files
* Whereas data entry via csv files is very efficient to import existing data from a different source, using xml files is most efficient when importing data that originally came from a different REDCap project, with a same project structure.
* This is especially of advantage if the data's structure is quite complex, for example if the project has extensive scheduling or repeating instruments.
* Luckily, import of such data is fairly straightforward with the xml import tool, as long as the project structure matches between the projects:
* One needs to indicate whether:
    * Blank values should overwrite existing ones or not (this may be important when data is entered with the same record id’s as the existing data).
    * Whether records need to be renamed or not. If record id’s are renamed, data is always appended, whereas if original record id’s are kept, it     may overwrite existing data in the project.
* **Be sure to check your project for this setting, as to not overwrite your own data!**

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_003.png]]

# 4.3: Manual data entry
* Another possibility to enter data is to manually input the data in REDCap.
* Note that this can only be done by project users, not by external participants.
* This option for data import is mainly useful when either testing a project, during its development stages, or when data should only be added by the researchers involved in the project.
* For example, a lab may write a template document for an experiment they have to do repeatedly, in which for example images are created.
* The researchers can then enter all relevant metadata, and attach the images to the project, as to store all data in a structured way, and facilitate future analysis of the data.
* We’ll demonstrate the manual data entry here.
    * First, to view our current data entries, we can navigate to the “Record status dashboard”, listed under the “Data Collection” panel on the left side of the page:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_004.png]]

    * Note that currently, no data is listed, as we haven’t actually entered any data yet.
    * On the Record Status Dashboard we can see that our two events are listed, and that both the “Movie information form” and “Movie evaluation form” are listed under the “Gather movie info” event.
    * Note that records can have a different status, from incomplete (no data; grey), incomplete (data missing; red), to unverified (orange) and complete (green).
    * Note also that users can mark data as complete, even if some required data is missing.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_005.png]]

    * To enter our first data, we can either press the “+ add new record” button directly on the Record status dashboard, or press the “add/edit record” button on the left of the screen, under the “Data collection” section.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_006.png]]

    * This opens a new window, where we can start adding the first record. 

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_007.png]]


    * Here, we can select each instrument to add. Let’s start by filling out the Participant form. Click on the grey circle, to start filling in the data.
    * This brings you again to a new page, where we can fill out all the fields. Here, I filled it out with some info, and marked the record as “complete.
    * Note that now when I save and close the form, the instrument is marked as “complete”, indicated by the green circle on the image.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_008.png]]

    * We can then continue to also fill out the other forms in the same way:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_009.png]]
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_010.png]]

    * Finally, we add the movie review, and also mark this record as complete.
    * Note that now, all three forms are marked as completed.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_011.png]]

    * Note also that because our “Gather movie info” is a repeating event, we can add an instance, by pressing the “+ Add new” button. 
    * So next, let’s add a second instance of the “Gather movie info” event.
    * See how this creates another row where we can fill out both the “Movie information” and Movie evaluation” forms.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_012.png]]

        * After we fill out both forms with some new information, let’s mark them now respectively as “incomplete” and “unverified”.
        * As you’ll notice, the colours of the new instances of these forms now indicate the different status:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_013.png]]

        * Note that at any time we can change or edit these records from the record status dashboard.
        * Also note that now on the dashboard, a blue dot is listed for the two surveys in the “Gather movie info” event, as we have multiple records, but with different statuses:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_014.png]]

# 4.4: Sending out participant invitations
* This approach for data entry is also already discussed in the section on scheduling surveys ([3.2.5: Survey distribution tools - creating an email to invite participants to fill out the participant information form](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#325-survey-distribution-tools---creating-an-email-to-invite-participants-to-fill-out-the-participant-information-form))
* To do so, navigate to “Survey distribution tools” --> “Participant list”, and then click “+ add participants”.
* Here, we can add email addresses to invite participants.
* I will add my own email address ([moen@zhaw.ch](mailto:moen@zhaw.ch)), and press the “add participants” button

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_015.png]]

* Next, click the “Compose Survey invitations” button, and press “send invitations”. This will send the invitations to all newly added participants, that have not yet received their invitation:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_016.png]]

* As you can see, I have now received an email inviting me to participate in the survey.
* I can use the links in this email to fill out the “Participant information” form

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_017.png]]

* This opens the form, now in fully formatted form. I can fill out the form, and submit the data.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_018.png]]

* Note that, as soon as I submit the form, I will receive a new email, now inviting me to fill out the movie survey.
* Note also that, contrary to the first email, I can use this link multiple times, and each time it will start a new instance of the “Movie information form”, whereas for the first email, it will now guide it to the thank you page, rather than to a new “Participant information form”.
* This is because the movie information form is a repeated instrument, contrary to the participant information, and we adapted our link for the movie information form to open a new instance each time (see [3.2: Approach 1: Using automated email scheduling](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#32-approach-1-using-automated-email-scheduling)).

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_019.png]]

* We can fill out this second form, and as soon as we do so, we will receive an email to also provide our evaluation:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_020.png]]

* Let’s also fill out this form. After we do so, we can see on the record status dashboard, that we have now a second record, with each form filled out once.
* Note that if participants fill out a form in this way, it will be marked as complete by default:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_021.png]]

# 4.5: Testing adding data, and moving to production phase
* At this point of the project, it makes sense to test the project extensively, to detect any errors in the surveys, or find errors in the automated emailing.
* Ask colleagues to critically review your instruments or surveys, also to detect any spelling or typing errors.
* Also test data export and not only data entry. With that you can anticipate what your data will look like and how well this suits your statistical analysis tool.
* After you have completed this, you can move our project to production mode.
* The first thing we want to do at that point, is removing the test data or artificial data: we don’t want this to get confused with our actual data.
* To remove the data, go to the “Other functionality” tab, and click the “Erase data button”:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_022.png]]

* **Note that this can’t be undone.**
* If there is a chance or any doubt if actual data is still included in the project, you may be wiser to either first download and store the current data as xml or csv file, or create a copy of the project, that you will use for the actual data collection.
* Both actions (copying project and downloading xml data) can also be done on the “other functionality” tab.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_023.png]]

* To export data as csv, you’ll need to use the data export tool (discussed below).
* REDCap will also prompt you to remove the data, when you move the project to production phase.
* Now that this is out of the way, we are ready to move the project into production mode!
* To indicate that we are done testing, we can indicate this on the “Project setup page” by clicking the “I’m done” button next to “Test your product thoroughly”.
* To move to the production phase, we can also indicate so on the Project Setup page, by clicking the “Move to production phase” button under “Move your project to production phase”.
* **Note that after this is done, you can no longer change the survey instruments, until you revert this!**
* So be sure to take enough time for testing your project, before moving the project into production phase.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_4/Image_024.png]]