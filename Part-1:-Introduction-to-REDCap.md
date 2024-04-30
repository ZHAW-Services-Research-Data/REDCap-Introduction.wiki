* In this first section, we will introduce users to the principles of REDCap, give an overview of the REDCap website structures and features, and introduce how to create and manage REDCap projects.

## 1.1: Read before starting
### About REDCap
REDCap (Research Electronic Data Capture) is a secure web application, developed by Vanderbilt University, for the design and management of surveys and databases. The software is used by more than 6500 institutions, including more than 80 institutions in Switzerland. REDCap is available for use at no cost for Consortium members (non-profit organizations), such as the ZHAW. The software allows one to design surveys, collect data, process it (i.e. making calculations, summaries), and exporting the output to a suite of formats, including text-based output files (e.g. csv files), and data objects usable directly in statistical software (csv files + Rdata scripts, Stata scripts, SPSS scripts, Tableau scripts, to read in the data and prepare it for statistical analysis).

Because REDCap allows the users to create reproducible projects, including version control of survey instruments (“creating snapshots of instruments”; discussed later in the training), its structured storage of data, and possibilities to export data and project files to other formats, the ZHAW Services Forschungsdaten tries to promote the usage of REDCap, as a tool that facilitates open and reproducible research data. To this end, ZHAW hosts their own REDCap server, regularly maintained and updated by the IT department, with regular backups, to ensure researchers can use the tool with as few as possible technical issues, and with little risk of accidental loss of data. The supported server is built in such a way that survey participants or data collectors can easily participate in surveys, but that data itself is protected, and can only be accessed with those individuals that have access rights. Additionally, ZHAW Services Forschungsdaten provides support with specific problems, provides trainings on request, and tries to foster a community of users, that can also support each other, and facilitate the transfer of knowledge related to the use of REDCap.

### Main Features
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