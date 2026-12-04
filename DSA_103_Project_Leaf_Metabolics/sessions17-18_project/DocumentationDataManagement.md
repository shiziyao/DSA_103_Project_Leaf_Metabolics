# Template Documentation and Data Management Plan
Meredith C. Schuman
Remember, data include metadata!

## Where do I store my files?
- How and where are my files backed up and archived? 
I would organize my research files in a structured project directory on github/personal desktop or secure cloud storage provided by my university. The directory would contain separate folders for raw data, processed data, analysis scripts, metadata, protocols, results and publications.
- How do you ensure that files are never without a backup?
I would implement an automatic backup system that regularly synchronizes the project directory with a secondary storage location. Important raw datasets would be backed up immediately after collection.
- How do you ensure that there are back-ups and an archive over the longer term?
Important datasets, metadata, protocols and analysis scripts would be preserved beyond the duration of the project in the GitHub Repo along with their presence in university's onedrive.
I would ensure that the archived files use commonly accessible formats such as CSV, TXT and PDF wherever possible.
- How do you implement version control? https://git-scm.com/book/ms/v2/Getting-Started-About-Version-Control
I would use Git and GitHub to maintain version control of analysis scripts, documentation and other project files.

## How are my processes documented?
- Where do you document your / the project’s “data story” so that others can understand? This includes motivation and reasoning, scope, research questions, hypotheses, tests, and essential references and input (appropriately credited and cited).
I have stored my DataStory along woth my project on the Github repository which would be accessible to everyone and can be version controlled easily
- Where do you document any required permission to use or share data and other materials?
Any required permission to use or shared material in a separate license and permission file
- Where do you document your exact protocols including all required materials and their sources, models, serial numbers, etc.? (Even if you use “the same” protocol, it might be slightly changed in each case to accommodate specific aspects of the samples or dataset, or you might use a different instrument, etc.)
It sholuld be documented in a separate digital laboratory notebook with all the protocols and models and serial numbers

## How are the integrity and traceability of my data and analyses ensured?
- How do you ensure explicit and reproducible data curation and analysis (ideally using well-documented scripts including environment(s))?
With well-documented computational scripts, preferably written in Python or R, to perform data cleaning, preprocessing, statistical analysis and visualization.
- How do you ensure the integrity of your raw data, i.e., that raw data are not modified?
Raw experimental data would be stored in a read-only folder and would never be directly modified.
Any data cleaning, normalization, transformation or removal of erroneous measurements would be performed on separate working copies.
- How do you make clear which is the current version, which are the raw data, which stage of processing is which, and so on?
I have the folder structure

DSA 103 Leaf Metabolics/
└── DSA_103_Project_Leaf_Metabolics/
    ├── sessions17-18_project/
    │   ├── code_files/
    │   ├── Data/
    │   ├── Result images/
    │   └── userfolder/
    │
    ├── 2025-11-28blackboard.jpg
    ├── DataStoryTemplate_Final.docx
    ├── DocumentationDataManagement.md
    ├── ReadingScientificPapers.md
    ├── LICENSE
    └── README.md

- When and how do others check your work for mistakes?
Others can access the publc repo of this project and contribute to it as its open suggesting corrections, chnges, modifications on this project
- When and how do you check whether someone else can reproduce your work?
Before finalizing the project, I would ask another person to reproduce selected analyses using the original raw data, metadata, documented protocols and analysis scripts. If the results are obtained I can conclude that its reproducible based on the provided information

## How do you make your data and documentation FAIR?
https://www.go-fair.org/fair-principles/

Findable: I would use the README.md to describe the project, folder contents and file naming conventions, making data in Data/, code in code_files/ and figures in Result images/ easy to locate.

Accessible: I would keep the GitHub repository accessible and clearly document any restrictions on accessing or sharing particular datasets.

Interoperable: I would use common file formats, such as CSV for tabular data and Python scripts for analysis, with consistent variable names and units.

Reusable: I would document the data, methods and analysis steps in the README.md, and use the LICENSE file to specify permitted reuse.

## How do you ensure compliance with CARE principles / equitable access and benefit-sharing?
https://www.gida-global.org/care
Collective Benefit: I would make the research results and reusable resources available to benefit other researchers, while acknowledging data contributors.

Authority to Control: I would respect the rights of data owners and collaborators and obtain permission before sharing their data.

Responsibility: I would clearly document data sources, contributions and how the data are used in the project.

Ethics: I would follow research permissions, licences and ethical requirements, and avoid sharing confidential or sensitive data without consent