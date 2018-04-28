Requirements:

* IDE: Android Studio v3.1.1
* SDK: API 26 Android (Oreo), Build version: 27.0.3

Installation instructions:

* Navigate to the folder user/&lt;username&gt;/AndroidStudioProjects
* Git clone the project here
* open Android Studio and open the projects (file > open > Pier)
* The project will take some time to build.
* You may be prompted to choose an SDK, choose Setup SDK and choose API 26
* Then if the Gradle build has failed select try again.
* If prompted to import Gradle Projects click OK.
* The app should now be ready to run.
* On the tool bar select Run> Run 'app' or click the green green arrow on the tool bar.
* Choose the deployment target. Either set up an emulator or run the app on an emulator.
* The app will now be ready to use.


Examiners Instructions:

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
    * Select one of the preloaded user csv files by replacing the file name in the following block of code:
    ```python
    # Select from user-a, user-b, or user-c for testing purposes
    # All csv files already preloaded onto notebook instance
    expenses = pd.read_csv('user-a.csv', header=None, names=['daily_exp'])
    display(expenses.head())
    plt.plot(expenses)
    plt.show()
    ```
    * Run the code.
    * Make sure to click 'Stop' on the SageMaker dashboard, and delete all created models/endpoint configurations, after you're done.

