The following page provides information regarding installation and basic use of the Secondary Malignancy Calculator MATLAB tool. For information on MATLAB version and/or package dependencies, see [[Software Compatibility]].

## Contents

* [Installation](#installation)
   * [Git-based installation](#git-based-installation)
   * [App-based installation](#app-based-installation)
   * [Compiled installation](#compiled-installation)
* [Getting Started](#getting-started)

## Installation

There are three common methods for installation: git-based, app-based, and compiled. The first two require the user to have MATLAB installed with the Image Processing toolbox. For a full list of operating system and software pre-requisites, see [[Software Compatibility]].

### Git-based installation

This installation modality is best suited for people looking to customize this application. From a git-enabled terminal, navigate to the directory you intend to download this application into and then enter the command `git clone --recursive https://github.com/mwgeurts/secondary_risk`. The `--recursive` flag is important as this application uses submodules to pull code from other projects. Once downloaded, you can edit the `config.txt` as you choose (note, if you want to prevent future syncs from overwriting the config.txt file, simply add it to your `.gitignore` list. 

Alternatively, if you plan to add new features to the tool, you can fork this application (and submodules) to your own account, clone it locally, navigate inside the repository, then add this project as an upstream source using the command `git remote add upstream https://github.com/mwgeurts/secondary_risk.git`. If you'd like to contribute your improvements to this project, file a pull request.

### App-based installation

This tool can be installed as a MATLAB App by downloading and executing the file [Secondary Malignancy Risk Calculator.mlappinstall](https://github.com/mwgeurts/secondary_risk.git/blob/master/Secondary%20Malignancy%20Risk%20Calculator.mlappinstall) from this repository. MATLAB will prompt you to install an app (or update your existing App if previously downloaded), then add an icon to the Apps tab. Note, if you edit the `config.txt` file, updating the App will overwrite it each time, requiring you to go back and re-customize it.

The MATLAB App installer will be updated for all stable releases as well as works-in-progress that have been reasonably tested. If you notice that the App is not up to date with the latest master version, contact the author.

### Compiled installation

For users that do not have MATLAB, contact the author to request a compiled version of this application. Compiled versions can generally be created for Windows 64-bit and Mac. The MATLAB Component Runtime (MCR) will not be compiled with the tool and must be downloaded from https://www.mathworks.com/products/compiler/matlab-runtime.html. The MCR version will generally be within the last one or two releases.

## Getting Started

To run the application, open MATLAB and either click on the Secondary Malignancy Risk Calculator App (if installed as an App) or navigate to the downloaded directory and execute `SecondaryRiskCalculator.m`. Once the user interface loads, click **Browse** to open a patient plan. A folder selection dialog box will appear. Within the dialog box, navigate to a folder containing one DICOM plan set (CT, RT Struct, Dose, and Plan), and click **Open**. The dialog box will then close, and the tool will search the selected folder for all DICOM data. **Note, the folder must contain only ONE plan set; an error will be displayed if multiple patients are found**. Progress bars will appear while the CT and structure sets load. 

If the DICOM dataset contains gender information, the gender dropdown menu will automatically update to the plan gender. Similarly, if the DICOM date of birth and study date exist, the exposed age will be computed based on the difference and populated on the UI (see [[Exposed Age]] for more information).

Once loading completes, a transverse view of the loaded plan with dose overlay will appear in the bottom left panel of the tool user interface. The plan MU will also be populated. The tool will attempt to match the structure names to risk model sites using a Levenshtein distance threshold. If matched, the risk will be computed and displayed according to the [[selected model|UNSCEAR LQ]].