This section describes the hardware and software SANDAG uses to execute the model and its sub-sections are divided up as such:
* <a href="hardware">Hardware</a>
* <a href="software">Software</a>

It is important to note that both the software and model structure are highly configurable and flexible; depending on the analysis needs, the required computing power could vary dramatically. SANDAG currently has the model configured to run on a single machine. The hardware and software are described below.

## Hardware
* Operating system: Microsoft Windows Server 2012 Release 2 with Service Pack 1 or Win-7, 64-bit Enterprise edition; 
* Processors: Two Intel Xeon processors with 8-16 cores (i.e., two processors with hyper-threading capability); 
* Memory (RAM): 256 GB recommended (160 GB is minimum required memory)

Refer to [Specifications and Configurations of Clusters](specifications-and-configurations-of-clusters) for detailed information on all clusters.

## Software

### Emme
The travel model currently uses Version 4.3.7 64-bit Emme software. The Emme software is used to build skims, manipulate networks, manipulate matrices, perform assignments, and run the aggregate special market models. The Java software, as discussed below, needs to access matrix data in OMX format. The details of setting up and configuring the software are presented in [Setup and Configuration](setup-and-configuration). 

### Java and CT-RAMP
SANDAG’s travel model operates on the Coordinated Travel - Regional Activity-based Modeling Platform (or CT-RAMP) developed by Parsons Brinckerhoff. The software is written in the [Java](https://www.oracle.com/java/ "Oracle's Homepage") programming language and therefore requires the 64-bit Java Development Kit (version 8 or higher) to be installed on each computer running the CT-RAMP software. The Java Development Kit includes the Java Runtime Environment. The 64-bit version of the software allows CT-RAMP to take advantage of larger memory addresses. 

### Microsoft SQL Server Enterprise 2014
The output of the travel model is handled by [Microsoft SQL Server 2014](https://docs.microsoft.com/en-us/sql/getting-started/getting-started-sql-server-2014?view=sql-server-2014 "SQL Server 2014 Documentation") Enterprise products. ABM output data is loaded via SQL Server Integration Services into a SQL database for management, manipulation, storage, and reporting. It is planned to further leverage these products, along with SQL Server Analysis Services and Reporting Services, to create a full reporting suite accessible internally at SANDAG via report flat files or Microsoft Power Pivot and externally via the web.

### Microsoft Excel (optional)
The CT-RAMP software allows discrete choice models to be specified via spreadsheets, referred to as a [Utility Expression Calculator](utility-expression-calculator) or UECs. These files are [Excel](https://www.microsoft.com/en-us/microsoft-365/excel "Microsoft Excel Homepage")-based. It is helpful to have Excel installed so that the spreadsheets can be opened, though it is not essential for running the model system.

### Python
Emme comes with a [Python](https://www.python.org/ "Python Homepage") distribution which includes multiple Python libraries required by the software as well as a set of Emme Python APIs to work with Emme data and tools. The SANDAG ABM model relies on the Emme APIs and on extra Python libraries which are not distributed with Emme. In order to have a seamless workflow we make use of a virtual environment to combine the Emme Python distribution and the extra libraries required by the SANDAG model. There are two ways of doing this:

 * Create a virtual environment, install Emme APIs and extra Python libraries and use this virtual environment as the work environment for the Modeller
 * Create a virtual environment, install the extra Python libraries and include this virtual environment in the Emme installation

The following steps describe how to impelement the second option:

#### Step 1: Install the latest Emme 4.4x Version
 * Navigate to the [INRO](https://www.inrosoftware.com/en/ "INRO Homepage") website and log in to your account
 * Download the latest Windows x64 version
 * Install it on your machine (or sever) 

#### Step 2: Create a Virtual Environment
 * Add the following files to the root of the C drive:
 	* `add_python_virtualenv.bat`
 	* `requirements.txt`
 * Double click `add_python_virtualenv.bat`. Doing so will commence the following processes:
 	* Upgrade *pip* in the current Python distribution 
 	* Install *virtualenv* in the current Python distribution
 	* Create a directory `C:/python_virtualenv`
 	* Create a blank virtual environment under `C:/python_virtualenv/abm14_1_0`
 	* Activate the blank virtual environment
 	* Install all Python libraries listed under *requirements.txt*

##### Requirements.txt

The external Python libraries (and their versions) required to run the ABM 14_1_0 with Emme 4.4x are contained in the `requirements.txt` file. A preview of the file is shown below:

```
et-xmlfile==1.0.1
jdcal==1.4
numpy==1.16.2
openpyxl==2.6.0
pandas==0.24.0
pyodbc==4.0.26
pypiwin32==223
python-dateutil==2.8.0
pytz==2018.9
pywin32==224
PyYAML==3.13
six==1.12.0
omx==0.1.0
```

##### Add_python_virtualenv.bat

This file can be run from any location that has a Python version with pip available. However, the recommended option is to run it from within the installed Emme Shell.

```
REM
REM Must be run from the Emme Shell for the installed version of Emme
REM Requires administrative permissions
REM Requires the "requirements.txt" with the list of Python libraries
REM and versions on the C drive (or change the path to requirements.txt)
REM
python -m pip install --upgrade pip
python -m pip install virtualenv
cd C:\
IF NOT EXIST python_virtualenv (
mkdir python_virtualenv
)
python -m virtualenv python_virtualenv\abm14_1_0
C:\ python_virtualenv \ abm14_1_0 \ Scripts \ activate && pip install - r
python_virtualenv \ requirements.txt && deactivate
```

#### Step 3: Install the Virtual Environment into the Emme Distribution

To install the newly created virtual environment in the Emme distribution, use a PTH file that will point to its location. The PTH file must be placed in the following location:

`C:\Program Files\INRO\Emme\Emme 4\Emme-4.4.0\Python27\Lib\site-packages\python_virtualenv.pth`

The PTH file contains the following:

```
Inserts defined python_virtualenv site-packages into the python module search
path if defined
#
import sys, os; r=os.environ.get( "PYTHON_VIRTUALENV" ); t = 1 if r is None else
sys.path.insert(0, os.path.join(r, "Lib\\site-packages" ));
```

Note that this Python path file relies on an environment variable named `PYTHON_VIRTUALENV`. The SANDAG model can be run using various virtual environments, as long as this environment variable's name is updated. Next, a batch file will be set up that sets this variable's name prior to starting Emme. 

*Note that every time a new version is installed, this step must be repeated (e.g. for Emme 4.4.1)*

#### Step 4: Create a Batch File to run Emme with the Virtual Environment

Create a `start_emme_virtualenv.bat` file and place it in the *emme_project* directory. This batch file must contain the following:

```
set python_virtualenv =C:\python_virtualenv\abm14_1_0
start "%EMMEPATH%/programs/EmmeDesktop.exe" ./emme_project.emp
```

The first line sets the virtual environment variable `PYTHON_VIRTUALENV` to the virtual environment that was just created.

The second line uses the Emme Desktop application to open the emme project .emp file. Note that this will use the Emme version pointed at by the environment variable `EMMEPATH`. It is also possible to use a specific version by providing a full path to the `EmmeDesktop.exe` file. 

<a href="#top">Go To Top</a>

[Next Section: Setup and Configuration](setup-and-configuration)