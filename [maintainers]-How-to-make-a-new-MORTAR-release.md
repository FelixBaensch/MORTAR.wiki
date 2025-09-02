* Files where the version numbers have to be adjusted:
    * build.gradle
    * CITATION.cff (leave the DOI, adjust the release date and the version)
        * DOI points to all archived versions on Zenodo
    * README.md (especially all the links to the latest release!)
    * BasicDefinitions class
    * mac-deployment.yml, mac-deployment-aarch64.yml, and linux-deployment.yml (multiple places!)
    * Tutorial pdf (draft: [MORTAR_Tutorial_Draft](https://docs.google.com/document/d/1dbpSZfdmOYaQqdYTDZj0NfKuy9TMp6T4SF6lCBB7bFo/edit?usp=sharing))
        * The Google doc is named draft but this addition has to be removed when replacing the tutorial file in the GitHub repo
        * Check especially the links pointing to the latest release (there are three)!
        * The figure of the About view needs to be updated because it displays the version number
        * Think about what functionalities and GUI elements have been updated since the last release
        * Refresh the table of contents
* Execute Gradle clean task
* Rebuild project (Gradle task: build)
* Execute Gradle installDist
* Re-build the excelsior installer with updated version numbers
    * Best case: take the installer project from last version (if you do so, move to files in the upper-left corner first)
    * from build -> install -> MORTAR take bin, lib, JDK, and tutorial folders into root folder of the installer
    * From bin, take only the .bat files
    * Into the icon folder, copy Mortar_Logo_Icon1.ico from the Images folder
    * Company name, product name = MORTAR
    * Update version number
    * Location: Program Files (64-bit)
    * Path: MORTAR\MORTARv[version]
    * Add shortcuts in the program folder for the two .bat files, use the icon as their icon
    * License path to repo root license file (LICENSE.txt)
    * Post-installation action: run MORTAR.bat
    * In the installation package name/path, update the version number manually
    * Compression: best size reduction
    * After completion, testing means running the installer
    * Save the installer project!
* Create Mac native app release (.dmg distributions for x64 and aarch64)
    * After a push to production or main, the two mac-deployment YML files will create artefacts containing .dmg files for the two Mac processor architectures that can be downloaded at the Summary page of the respective workflow run
* Create Debian packages for Linux
    * After a push to production or main, the linux-deployment YML file will create an artefact containing a .deb file that can be downloaded at the Summary page of the respective workflow run
* Mark a new release on GitHub with the Windows installer .exe, the two fat JARs for x64 and AArch64 (taken from build -> libs), the two .dmg  (MORTAR-1.2.1.dmg.zip and MORTAR-aarch64-1.2.1.dmg.zip), and the .deb attached
* Merge main into ghpages branch to update the MORTAR GitHub page (note that this branch only contains the Image folder, License-header folder, Tutorial folder, .gitignore, CITATION.cff, LICENSE.txt, and README.md; changes to all other files must *not* be committed)
* Merge main into production (if necessary, depends on where the final version alterations have been done, on production or on main)
* Check that Zenodo archiving and GitHub pages publishing worked