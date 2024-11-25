* Now that we have our survey instruments, we need to find a way to schedule and invite our participants.
* In some cases, you may have different instruments, some of which you may want to send out once, and some that you may want to send out repeatedly.
* For example, coming back to the previous example of a medical study, you may want a participant/patient to register their personal information once. From then on, you may want to ask both the patient and the doctor to complete a survey instrument, whenever the patient visits the doctor.
* Thus, we need a way to schedule our survey accordingly.
* REDCap has two main ways to do so, either via defined events, or via automated email invitations.
* We’ll walk through both methods, but before we do so, let’s adjust two settings that we’ll need for the scheduling of surveys: the use of repeated instruments, and enabling the scheduling module.

### Table of Content
* [Part 3: Development phase ‐ scheduling surveys](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys)
    * [3.1: Updating settings - repeated instruments and scheduling](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#31-updating-settings---repeated-instruments-and-scheduling)
    * [3.2: Approach 1: Using automated email scheduling](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#32-approach-1-using-automated-email-scheduling)
        * [3.2.1: Defining events](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#321-defining-events)
        * [3.2.2: Repeating instruments](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#322-repeating-instruments)
        * [3.2.3: Setting automated invitations](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#323-setting-automated-invitations)
        * [3.2.4: Setting up automated invitations (2)](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#324-setting-up-automated-invitations-2)
        * [3.2.5: Survey distribution tools - creating an email to invite participants to fill out the participant information form](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#325-survey-distribution-tools---creating-an-email-to-invite-participants-to-fill-out-the-participant-information-form)
    * [3.3: Approach 2: using events and calendar scheduling](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#33-approach-2-using-events-and-calendar-scheduling)
    * [3.4: Other distribution methods](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#34-other-distribution-methods)
    * [3.5: Finalizing the scheduling](https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/wiki/Part-3:-Development-phase-%E2%80%90-scheduling-surveys#35-finalizing-the-scheduling)

# 3.1: Updating settings - repeated instruments and scheduling
* Before we can use repeated instrument, or use the scheduling functionality in REDCap, we need to enable those options for a project.
* To enable both settings, navigate to the “Project setup” tab, and scroll down to “optional”. Here, we can enable both settings.
* First, when enabling the “Repeating instruments and events” button, REDCap will open a pop-up window, where it will ask you which survey instruments will be repeated instruments. Those are the instruments that participants will need to fill out multiple times per participant.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_000.png]]

* After indicating which survey instruments are repeating instruments, participants can fill them out multiple times:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_001.png]]

* Next, we also want to enable the “Scheduling module (longitudinal only)” setting. In case of longitudinal data collection, we can schedule (up to the level of individual survey participants) timelines for which the survey instruments are sent out to participants.
* The scheduling module allows us to define specific schedules for participants, to let them receive invitations to fill out survey instruments or events:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_002.png]]

# 3.2: Approach 1: Using automated email scheduling
* To schedule your survey through email invitations, it can help to first produce a workflow of how you want to distribute our different instruments. An example for the previously discussed medical study is shown below. In this example:
    * We first collect the email addresses of the participants. These can be entered in REDCap in such a way, that they are connected to, but not stored in the dataset, to ensure anonymity. We'll discuss how to do so later.
    * Patients receive an invitation to fill out a survey instrument with their general information.
    * Then after every doctors visit, the doctor will fill out the survey instrument for this visit.
    * The patient will then receive an invitation after each visit to also fill out a survey instrument related to that specific visit:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_003.png]]

* To see how we can configure a survey in such a way, you can follow the steps below:

## 3.2.1: Defining events
* The first thing we want to do, is to create events, to which we can assign our survey instruments.
* Events are collections of survey instruments, that we can use to schedule both the timing of instruments, as well as to configure how instruments are repeated.
* To make events, navigate to the “Project settings” page, and there scroll down to the “Define your events and designate instruments for them”:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_004.png]]

* On this page, click “Define my Events, and this will take you to a new page, where you can name and define events.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_005.png]]

* In our case, we will define two events: 1) Gather participant information and 2) Gather visit info.
* This is because we want to have a first event, where we gather the information about the participant, and then a second event, where we gather both the information on the visit by the doctor, and the information on the visit by the patient
* One can reorder events, by changing the number associated with them (Event #)
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_006.png]]

* Now that we have made the events, we can assign survey instruments to individual events.
* To do so, click at the top of the page on the “Designate Instruments for My Events” tab.
* There, you can click “begin editing” to add survey instruments to the events.
* In principle, you can assign survey instruments to multiple events, but in our case, let’s just assign the “Patient information” to the “Gather participant information” event, and the other two instruments to the “Gather visit info” form:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_007.png]]

## 3.2.2: Repeating instruments
* Now that we have defined our events, we still need to indicate which of these surveys are repeating instruments (i.e. instruments that a single participant can fill out multiple times).
* To do this, we have to navigate back to our project settings page, and there under “Enable modules and customizations”, click on “modify” next to “Repeating instruments and events”:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_008.png]]

* When this is clicked, a new pop-up window is opened, where we can either assign entire events or specific instruments within events as repeated instruments.
* In our case, we want to be able to repeat the entire “Gather visitinfo” event, so select “Repeat entire event”.
* Note that in some cases, you can also choose to repeat individual events. For example, imagine that the doctor needs to fill out a survey instrument once after the visit, but the patient is asked to do so repeatedly over time, to track the change following the visit.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_009.png]]

## 3.2.3: Setting automated invitations
* After setting up the repeated instruments, we can set up that both the doctors and the patients receive an invitation to fill out the survey for the visits.
* To do so, we need to return to the “Online designer” page. Note that on this page, there is an option called “+ Automated invitations”, which is currently not activated for any of our instruments:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_010.png]]

* Let's set up the automated invitations, so that doctors receive an email, after a patient registers, where they can fill out a form whenever the patient comes in for a consultation.
* To do so, click the "+Automated invitations" button for the "Doctor form visit". This will give a small prompt, asking to set up the invitations for the "Gather visit info" Event

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_011.png]]

* This will then open a pop-up window where you can set up the settings for the automated invitations:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_012.png]]

* Let’s start defining our automated emails as follows:
    * Firstly, on default, the automated invitations are set to not active, meaning that whatever changes you make here, no emails will be sent out. Let’s change this status to active.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_013.png]]

    * Next, in step 1, we can define the content of our email. Here, you can choose from which email address (from the list of users for this REDCap project), the emails are sent. Notice how for this project, my email address ([moen@zhaw.ch](mailto:moen@zhaw.ch)) is listed, and any correspondence from the participants side will also be led to this email. Additionally, I’ve included my name to display.
    * Next, we can fill out the email subject, and compose the email body. We can change the email subject to “Patient visit form”.
    * You can then write a message to the doctor. Here, we will demonstrate two previously seen methods:
        * Piping: if we asked patients to provide the name of their doctor, we can refer to it in the email using the "[doctor-name]" command. This will look for the name of the doctor for each patient, and insert it in the email. 
        * Similarly, we can refer to a patient ID, to make sure the doctor knows which patient it pertains to.
        * Survey links are included through smart variables "[survey-link]" and "[survey-url]". By default these will open one instance of the survey, meaning that the link can only be used once. In this case however, we want to make sure that the doctor can reuse the same link each time. One can do this by appending the smart variable "[new-instance]".

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_014.png]]

    * Next, we can define under what conditions the automatic invitations will be sent out. In our case, we can specify that we want the email sent out, as soon as the participant has filled out their patient information on REDCap. To do so, select “When the following survey has been completed”, and then select “Patient information” instrument from the drop-down list.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_015.png]]

    * Note that it is also possible to specify additional conditions, to limit our follow-up to participants that meet specific requirements.
    * Lastly, we need to specify the time conditions for our email to be sent.
    * For example, we can specify to leave some time in between completing the “Patient information form”, and the email to be sent out.
    * We can also specify a reminder to be sent out, either if a certain time has passed, or if the participant has not responded after a certain amount of time.
    * In our case, as the same link should be used multiple times, we could for example set a reminder after a month, so doctors will receive the link once more.
    * Note that we can also specify that the email has to be sent multiple times, under step 4. This would for example be useful if the doctor would need to fill out the form every month. In this case, we could drop the "new-instance" command, and just have a fresh, single-use link be sent every month.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_016.png]]

* After completing these settings, we can save the survey distribution settings. 

* However, with the current settings, the email would be sent out to the patient, instead of to the doctor. To change this, we can specify in the instrument settings that a different email needs to be used, for this survey instrument only!
* To change this, return to the "Survey settings" for the Doctor visit form:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_017.png]]

* Here, if we asked patients to provide the email of their doctor, we can use this information to send the email to the doctor instead of to the patient:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_018.png]]

* There, we can refer to the field that patients had to fill out with the email address. Note that this function only works if **email validation has been used for that field**.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_019.png]]
* After updating this setting, the email with the invitations should be led to the doctor instead.

## 3.2.4: Setting up automated invitations (2)
* After setting the e-mail field for automated invitations to the e-mail of the doctor, we can do the same for the patients. Here, we want the email to be sent every time with a unique link, whenever the doctor has filled out the form.
* To do so, navigate to the "+Automated invitations" button for the Patient form visit:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_020.png]]

* There, we can adjust the settings in a similar way, except that:
    * we want to send the email whenever the doctor fills out the survey for the visit
    * we don't want to use the new-instance smart variable: in this case, we want to send a unique link, coupled to the filled out information by the doctor:
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_021.png]]

* After doing so, save the settings, and automated emails will have been set up for this survey as well.
[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_022.png]]

## 3.2.5: Survey distribution tools - creating an email to invite participants to fill out the participant information form
* We have now set up the settings, so that automated invitations are sent out to collect information on patient consultations to the doctor after patient information has been gathered. We should, however, still need to set up that the initial email is sent out to invite patients to the survey.
* We can do so by navigating to the project home screen, and there in the left bar, under “Data collection”, click “Survey distribution tools”:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_023.png]]

* This will lead to a new page, where you can adjust settings related to the distribution of the survey:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_024.png]]

* This page features three tabs:
    * Link actions: Here, one can obtains public links to distribute to people to fill out the survey. Using such public links has some limitations, however: they can only be used if either 1) all survey instruments are filled out one after the other (i.e. you’ve enabled that upon each survey instrument, the participant is directed to the next instrument), or 2) if an email address for contact is included in the first form, and that email address can be used to invite participants to the next survey instruments. Note however that for option 1, this is only possible when there is a linear structure to the surveys. It is not possible if for example longitudinal data is collected (participants need to fill out other instruments at a certain time in the future) or if we need to use email fields for specific survey instruments (for example in our case, where an email needs to be sent to the doctor as well). For option 2, this allows more flexibility in terms of collecting for example longitudinal data, but this option limits anonymity, as email addresses would now be stored in the dataset. Therefore, plan your strategy for data collection according to the specific practical and data security needs related to your project!
    * Participant list: On this tab, REDCap project users can enter email addresses to which invitations will be sent out. This page allows us also to compose the invitation email, and adjust scheduling options for the sending of the invitations.
    * Survey invitation log: This tab allows REDCap users to look up both scheduled and already sent invitation emails. Therefore, it provides a good way to check if both the planned emails are listed as expected, and if participants have received their emails when they should have or not.

* To create an automated invitation to ask participants to fill out the “Participant information form”, first navigate to the “Participant list”:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_025.png]]

* From this tab, we can add email-addresses for participants. To do so, click the "Add participants" button:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_026.png]]

* By adding participants this way, they will receive the invitation to participate in the survey, and the follow-up emails for other survey instruments, but their email-addresses are not stored directly in the dataset, helping to protect their anonymity.
* Next, click on “Compose Survey Invitations”, which should open up a new pop-up window.
* From this page, we can compose the email that has to be sent to the participants, and send it out to participants, after the participant list has been gathered.
* Note that, to ensure invitations emails arrive correctly, you will need to provide your ZHAW Email address, that is used for your REDCap/Switch account, as the sender email address. Note for example in the example image below the ZHAW email address used.

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_027.png]]

* Note that one can send the emails in batches, by adding a set of email-addresses, sending the invitation, and then repeating.
    * REDCap will automatically realize that the email has already been sent to some participants, and not add them to the second email as recipients, unless explicitly told so.
    * One does however need to rewrite the email every time, so it may be wise to store a template in a text/word document.
* Note that it is also possible to have REDCap send reminders, if participants haven't responded after a certain amount of time.

# 3.3: Approach 2: using events and calendar scheduling
* While the automated email system is a very powerful system to send automated emails to invite participants, this system also has limitations.
* Especially for longitudinal data, when we want to repeat the same instrument several times over time, or if we want to customize the survey timing for different participants, using the scheduler can be more efficient.
* To use this function, navigate to the "Scheduling" page under "Data collection":

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_028.png]]

* From here, we can generate a unique schedule for each of the participants, by selecting the ID for the participant/record, and create a schedule:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_029.png]]

* Here, we can define a scheduling date for each of the events.
* After generating a schedule for a record/participant, we can see both events in the "View or edit record" tab:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_030.png]]

* Or in the calendar:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_031.png]]

* Note that although this method is more flexible, it also is more work intensive to set up.

# 3.4: Other distribution methods
* Aside from these automated emails or the scheduling tool, REDCap has another way that surveys ca be distributed: Public survey links/QR-codes

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_032.png]]

* These links can simply be sent out to participants by email or other communication methods.
* This method does however only work if either a) there are no follow-up survey instruments that need to be filled out at a later point; all instruments can be filled out sequentially or b) if participants are asked for a contact email address that will be stored in the dataset.

# 3.5: Finalizing the scheduling
* Now we are finished with scheduling the survey invitations. On our “Project setup” page, we can indicate that we have completed this step, by clicking the “I’m done” button next to “Define your events and designate instruments to them”:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_033.png]]

* Additionally, we also completed making the changes to the modules we’ll need, so we can mark this section as complete as well:

[[https://github.com/ZHAW-Services-Research-Data/REDCap-Introduction/blob/main/Images/Part_3/Image_034.png]]