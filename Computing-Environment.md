This section describes the hardware and software SANDAG uses to execute the model:
* <a href="#hardware">Hardware</a>
* <a href="#software">Software</a>

It is important to note that both the software and model structure are highly configurable and flexible; depending on the analysis needs, the required computing power could vary dramatically. SANDAG currently has the model configured to run on a single machine. The hardware and software are described below.

## Hardware
* Operating system: Microsoft Windows Server 2012 Release 2 with Service Pack 1 or Win-7, 64-bit Enterprise edition; 
* Processors: Two Intel Xeon processors with 8-16 cores (i.e., two processors with hyper-threading capability); 
* Memory (RAM): 256 GB recommended (160 GB is minimum required memory)

Refer to [Specifications and Configurations of Clusters](sandag-server-specifications) for detailed information on all clusters.

## Software

### Emme
The travel model currently uses Version 4.3.7 64-bit Emme software. The Emme software is used to build skims, manipulate networks, manipulate matrices, perform assignments, and run the aggregate special market models. The Java software, as discussed below, needs to access matrix data in OMX format. The details of setting up and configuring the software are presented in [Setup and Configuration](setup-and-configuration). 

### Java and CT-RAMP
SANDAG’s travel model operates on the Coordinated Travel - Regional Activity-based Modeling Platform (or CT-RAMP) developed by Parsons Brinckerhoff. The software is written in the [Java](https://www.oracle.com/java/ "Oracle's Homepage") programming language and therefore requires the 64-bit Java Development Kit (version 8 or higher) to be installed on each computer running the CT-RAMP software. The Java Development Kit includes the Java Runtime Environment. The 64-bit version of the software allows CT-RAMP to take advantage of larger memory addresses. 

How to Build the Sandag ABM Java Programs
  - Download Eclipse
  - Install Maven (m2e) if needed (check if it is already installed via Windows + Preferences)
  - File + Import + Maven + Existing Maven Projects and select pom.xml
  - Eclipse will import the SANDAG ABM maven project, which includes downloading the dependencies from SANDAG's svn server
  - Right click pom.xml and select Run As + Maven with the goal `clean package` and check "skip tests"
  - The outputs are here: target\SANDAG CT-RAMP Activity Based Model

Dependencies are download to Windows + Preferences + Maven + User Settings + Local Repository.  Make sure you have access to SANDAG's SVN and Nexus servers (via VPN with the Nexus port open).

### Microsoft SQL Server Enterprise 2014
The output of the travel model is handled by [Microsoft SQL Server 2014](https://docs.microsoft.com/en-us/sql/getting-started/getting-started-sql-server-2014?view=sql-server-2014 "SQL Server 2014 Documentation") Enterprise products. ABM output data is loaded via SQL Server Integration Services into a SQL database for management, manipulation, storage, and reporting. It is planned to further leverage these products, along with SQL Server Analysis Services and Reporting Services, to create a full reporting suite accessible internally at SANDAG via report flat files or Microsoft Power Pivot and externally via the web.

### Microsoft Excel (optional)
The CT-RAMP software allows discrete choice models to be specified via spreadsheets, referred to as a [Utility Expression Calculator](utility-expression-calculator) or UECs. These files are [Excel](https://www.microsoft.com/en-us/microsoft-365/excel "Microsoft Excel Homepage")-based. It is helpful to have Excel installed so that the spreadsheets can be opened, though it is not essential for running the model system.

### Python
A [Python](https://www.python.org/ "Python Homepage") [virtual environment](https://docs.python.org/3/library/venv.html) is a setup for a Python environment such that the Python interpreter, libraries and scripts installed into it are separated from other Python environments, and (by default) any libraries installed in a “system” Python, i.e., one which is installed as part of your operating system.

Using a virtual environment allows users to specify which library and their respective versions are required to run the SANDAG ABM model (including Emme APIs). It improves reproducibility of results as a version of the SANDAG ABM model is tied to a specific environment: the model is controlled for AND the environment on which to run the model.

The following steps describe how to create a Python virtual environment properly set up to run the SANDAG ABM model and how to install this virtual environment in Emme.

#### Step 1: Create a Virtual Environment

Virtual environments for the SANDAG ABM model are stored on the server under `C:\python_virtualenv`

From the ABM repository (and desired branch), copy the following files into `C:\python_virtual_env`
 * <a href="https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/add_python_virtualenv.bat"><code>add_python_virtual_env.bat</code></a>
 * <a href="https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/requirements.txt"><code>requirements.txt</code></a>

Check `add_python_virtualenv.bat` to be similar to the example shown below. Verify that the batch file refers to the proper ABM version (e.g. abm_14_2_0). 

![](wiki_images/python_add_virtual_env_batch.PNG)

Open an Emme Shell in admin mode and run `add_python_virtualenv.bat`

Upon completion, you should now see a new directory:
 * `C:\python_virtualenv\<ABM_VERSION_HERE:abm14_2_0>` with subdirectories *Lib* and *Scripts*

The following libraries and their respective versions described in `requirements.txt` are installed in this virtual environment:

![](wiki_images/python_requirements_txt.PNG)

#### Step 2: Install the Virtual Environment in Emme

Copy the `python_virtualenv.pth` in the Emme distribution (file may be found under <a href="https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/emme/python_virtualenv.pth"><code>src/main/emme/python_virtualenv.pth</code></a> in the GitHub repository) at:

`C:\Program Files\INRO\Emme\Emme 4\Emme-4.4.X\Python27\Lib\site-packages\python_virtualenv.pth`

The PTH file contains the following:

![](wiki_images/python_pth.PNG)

*Note that every time a new Emme version is installed, this step needs to be reproduced on every machine (computer/server) where the new version is installed.*

#### Step 3: Start Emme with the Virtual Environment

When creating a new scenario from the PythonGUI, it will contain the file:

`%SCENARIO_FOLDER%\emme_project\start_emme_with_virtualenv.bat`

This file makes sure that:
 * The virtual environment selected at scenario creation will always be used
 * The Emme version selected at scenario creation will always be used

Here is an example of the file content:

![](wiki_images/python_start_emme_virtual_env_batch.PNG)

#### Step 4: New Emme Version

When a new Emme version is installed on a machine, step 2 needs to be completed again (i.e. install the virtual environment in this new Emme distribution). 

The Scenario generation GUI also needs to be updated to include the new Emme version:

 * <a href="https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/python/pythonGUI/createStudyAndScenario.py"><code>src/main/python/pythonGUI/createStudyAndScernario.py</code></a> 
 * Update the `CreateScenarioGUI.emme_version` default value
 * Update the `optionList` to include the new Emme version number

<a href="#top">Go To Top</a>

[Next Section: Setup and Configuration](setup-and-configuration)