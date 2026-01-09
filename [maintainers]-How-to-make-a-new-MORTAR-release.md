* Adjust the MORTAR version number in the following Files:
    * gradle.properties
    * build-logic/src/main/resources/messages/MortarBundle.properties
    * Update property "app.version"
        * This will trigger an automatic workflow that generates a new App ID for the InnoSetup script (in build-logic/src/main/resources/inno_setup/app-ids.yml when the localWinDeploy task is executed)
    * CITATION.cff (leave the DOI, adjust the release date and the version)
        * DOI points to all archived versions on Zenodo
    * README.md (especially all the links to the latest release!)
    * BasicDefinitions class
    * deployment.yml (multiple places!)
    * Tutorial PDF document
        * draft: [MORTAR_Tutorial_Draft](https://docs.google.com/document/d/1dbpSZfdmOYaQqdYTDZj0NfKuy9TMp6T4SF6lCBB7bFo/edit?usp=sharing)
        * The Google doc is named "*_Draft" but this addition has to be removed when replacing the tutorial file in the GitHub repo
        * Check especially the links pointing to the latest release (there are three)!
        * The figure of the About view needs to be updated because it displays the version number
        * Think about what functionalities and GUI elements have been updated since the last release and update the tutorial accordingly
        * Refresh the table of contents at the end
        * Download the document as a PDF file and place it in the "Tutorial" folder of the repository
* Before pushing these changes, execute Gradle "clean" and then Gradle "build" to see whether everything is working fine
* Push the changes and merge them into main
* After a push to production or main, the deployment.yml workflow creates all the distribution/deployment packages which can be downloaded as artifacts at the Summary page of the respective workflow run (if they are not listed in the artifacts on the summary page, check the respective workflow runs for download links to the respective artifact)
* Execute the Gradle tasks "fatJar" and "fatJarAarch64" locally to generate the two JARs with all runtime dependencies included (will be in build -> libs and need to be attached to the release, see below)
* You can also create the deployment packages locally for testing purposes (Gradle tasks "localLinuxDeb", "localLinuxRpm", "localMacDmgArm", "localMacDmgIntel", "localWinDeploy")
        * Note that these tasks have to be executed on a machine running the respective OS!
* Mark a new release on GitHub with change notes and attach to it:
    * The Windows installer .exe
    * The two fat JARs for x64 and AArch64 
    * The two .dmg  packages for x64 and AArch64 
    * The .deb package
    * The .rpm package
* Merge branch main into the ghpages branch to update the MORTAR GitHub page (note that this branch only contains the Image folder, License-header folder, Tutorial folder, .gitignore, CITATION.cff, LICENSE.txt, and README.md; changes to all other files must *not* be committed)
* Merge main into production (if necessary, depends on where the final version alterations have been done, on production or on main)
* Check that Zenodo archiving and GitHub pages publishing worked