Building and running PieR requires:

* IDE: Android Studio v3.1.1
* SDK: API 26 Android (Oreo), Build version: 27.0.3

Installation instructions:
* Navigate to the folder user/&lt;<username>&lt;/AndroidStudioProjects
* Git clone the project here
* open Android Studio and open the projects (file > open > Pier)
* The project 


Examiners only:

* Amazon Web Service credentials will not be provided in the wiki, due to security reasons. A separate email will be sent to the project supervisor containing these.
* SageMaker is disabled by default due to billing reasons. In order to start the service:
    * Log in to the AWS Console using the link and credentials provided.
    * From the top navigation bar, click Services and select SageMaker from the list.
    * If prompted, select EU(Ireland) from the list of supported regions.
    * In SageMaker, select 'Notebook' from the left-hand side navigation menu.
    * Click 'Start' from the 'PierAndroidML' list item.
* All endpoint configurations were deleted, due to billing reasons. To start a job and see its output:
    * Make sure the notebook instance is displaying 'InService'.
    * Select'Open' from PierAndroidML' list item.
    * Open 'pierandroid-prediction.ipynb'.
    * In order 


