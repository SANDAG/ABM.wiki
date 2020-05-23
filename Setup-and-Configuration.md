This section provides details on setting up the travel model to run on a cluster of computers, including descriptions of the necessary configuration files. 

## Setup

The following sections describes how to set up and configure the SANDAG travel model prior to running it.

### Step 1: Create Networks

Follow the steps below to create a new network:

1. Navigate to `T:\ABM\release\version_14xxxx\dist` and click on `createStudyAndScenario.exe`
2. Click *Yes* and fill in the new study location and where to copy initial networks from.
3. Click *Create*.
4. If you want the latest TCOV, run `copytcovnew 14` in your new **covs** directory from an arcinfo server (if you will be making changes to networks that you want carried forth for all future modeling, edit `master tcov` first and run `postarc`).
5. If there are any base AT network changes, please see Data Solutions group to scope out the edits needed. 
6. Make any necessary changes to highway and transit network in local `tcov`, `hwyproj.prn`, `hwyproj.col`, `headways` files, etc.
7. Address any unique tolling, capacity, transit fare policies, etc that can be done pre-network generation (ie. `Special_fares.txt`, `timexfer` files).
8. Run `tchc` and `tctr` amls (or specialty amls) to build highway and transit networks.
9. Address any unique tolling, capacity, transit frequencies, transit fare policies, etc that have to be done post-network generation (ie. `trrt.csv`)
10. Timed Transfer files must match transit network for routes, configurations, and time periods. If any of those changed for Coaster or routes connecting to Coaster, the time `xfer` files must be changed too. 
11. `Special_fares.txt` must be updated if Coaster configuration changed. Change configuration IDs and, if necessary, the station names at the mid-point (usually around Sorrento Valley station).
12. Check networks, emphasizing any areas that have changed.
13. If base AT network changed, wait for DS group to finish changes and add to local `AT_files/bike_editing_sr14.gdb` and re-create centroid connectors. If any TAPs were added, deleted, or changed locations from the time the last AT shapefiles were created, re-create the AT network by following steps outlined in `T:\ABM\docs\final\Active Transportation Network Quick Guide.docx`.
14. If highway, transit, and AT networks and supporting files are built and look good proceed to running the model steps. 

### Step 2: Create Scenario Folder

Follow the steps below to create a model scenario folder using SANDAG’s tool:

1. Check for an open server using the DOS tool mascot-abm.
2. Log into server
3. Using the *show hidden icons* arrow on the task bar, click the *INRO Software Manager* to check if EMME license is operating. If it's not, log into license server on Mustang by typing in the Host box: `mustang.sandag.org:5170 (automatic)`
4. Using the server’s Windows Explorer, navigate to `T:\ABM\release\ABM\version_14_0_1\dist`
5. Double click on `createStudyAndScenario.exe` and click *Run*.
6. On pop-up, enter fields in *Create an ABM scenario*. Make sure to enter the correct version and year and know your *Scenario Folder* (where you will run model from; typically `study area/abm_runs`) and your *Network Folder* (input networks). Browse to an existing folder or copy (*ctrl + c*) and paste (*ctrl + v*) paths to minimize chance of typos. After fields are entered, click *Create*. 

![](wiki_images/create_abm_scenario_gui.png) 

7. A DOS window will open and necessary files will be copied. If you have a server with a valid license, it will pause for about 30-45 seconds on *init emme folder*. You will get a pop-up window that says you have successfully created the scenario. Click *Quit*. Exit the GUI by clicking on *Quit*.
8. Go to your newly created **abm_run** folder and double check on input files/date stamps to verify they match expected date stamps. Make any modifications to input files (ie `parametersByYears.csv` for adjusting auto operating costs, or `mgra_based_inputXXX.csv` file for adjusting parking costs). Refer to [confluence page](confluence-page) to know how and where to make changes.

### Step 3: Configure the CT-RAMP and JPPF Services

*If Maven was set up correctly, users do not need to edit any of the files mentioned in this subsection.*

As described previously, to execute a model run, the files controlling the CT-RAMP and JPPF services must be configured. The <a href="#hh_matrix">Household Manager and Matrix Manager</a> section provides a broad overview of these services. When executing the travel model, the user first executes the `bin/runMtxMgr.cmd` file which sets the project drive, directory, kills existing java processes, and specifies the location of the **conf** directory and the `sandag_abm.jar` file. The `runDriver.cmd` file sets the java driver properties.

The [StartHHandNodes.cmd](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/StartHHAndNodes.cmd) file kills all java processes currently running, starts the household manager ([runHHMgr.cmd](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/runHhMgr.cmd)) and specifies the nodes to be used for the model run ([runSandag01.cmd](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/runSandag01.cmd), [runSandag02.cmd](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/runSandag02.cmd), [runSandag03.cmd](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/runSandag03.cmd)). The `sandag_abm.properties` file specifies the location of all the inputs, outputs, UEC files, and other tokens that need to be set. It also specifies which model components to run.

The [CTRampEnv.bat](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/CTRampEnv.bat) file sets the ports, the machine names, IP addresses, drive letters to be used for machines, account settings (user name and password), and location of JAVA used for the model run. Variables in [CTRampEnv.bat](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/CTRampEnv.bat) are described in the table below, with the SANDAG setup provided as an example. 

| Statement | Purpose  |
|---|---|
| set MATRIX_MANAGER_PORT = 1991 <br> set HH_MANAGER_PORT = 1129 | set ports |
| set SNODE = yes <br> set MAIN = AZTEC <br> set NODE1 = HAWKEYE <br> set NODE3 = AGGIE <br> set NODE3 = MUSTANG | set machine names, which vary depending on cluster |
| set MAIN_IP = 172.16.34.40 <br> set HHMGR_IP = 172.16.34.30 |set main IP addresses, which vary depending on cluster | 
| set MEMORY_MTXMGR_MIN  =  90000m <br> set MEMORY_MTXMGR_MAX = 100000m <br> set MEMORY_HHMGR_MIN = 1000m <br> set MEMORY_HHMGR_MAX = 15000m <br> set MEMORY_CLIENT_MIN = 30000m <br> set MEMORY_CLIENT_MAX = 70000m <br> set MEMORY_SPMARKET_MIN = 30000m <br> set MEMORY_SPMARKET_MAX = 120000m <br> set MEMORY_BIKELOGSUM_MIN = 26000m <br> set MEMORY_BIKELOGSUM_MAX = 26000m <br> set MEMORY_WALKLOGSUM_MIN = 26000m <br> set MEMORY_WALKLOGSUM_MAX = 26000m <br> set MEMORY_BIKEROUTE_MIN = 26000m <br> set MEMORY_BIKEROUTE_MAX = 26000m <br> set MEMORY_DATAEXPORT_MIN = 30000m <br> set MEMORY_DATAEXPORT_MAX = 120000m <br> set MEMORY_EMFAC_MIN = 10000m <br> set MEMORY_EMFAC_MAX = 10000m <br> set MEMORY_VALIDATE_MIN = 10000m <br> set MEMORY_VALIDATE_MAX = 10000m | set JVM allocations |
| set PROPERTIES_NAME = sandag_abm | set main property file name |
| set MAPDRIVE = T: | all nodes need to map the scenario drive, currently mapped as T: |
| set MAPDRIVEFOLDER = \\\\sandag<i></i>.org\transdata | set MAPDRIVEFOLDER |
| set USERNAME = XX <br> set PASSWORD = XX  | set account for remote access using psexec |
| set MAPANDRUN = mapAndRun.bat | location of mapAndRun.bat on remote machines |
| set JAVA_64_PATH = c:\\\\program files\\\\java\\\\jre7 | specity the 64-bit Java path |

After preparing the computing environment by setting paths, [runDriver.cmd](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/runDriver.cmd), [runHhMgr.cmd](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/runHhMgr.cmd), and [runMtxMgr.cmd](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/runMtxMgr.cmd) then start up three separate Java programs, which need to be initiated prior to the travel model being executed. These three programs are called using the following commands: 

| Statement | Purpose |
|---|---|
| `start %JAVA_64_PATH%\bin\java -server -Xmx16m -cp "%CLASSPATH%" -Dlog4j.configuration=log4j-driver.properties -Djppf.config=jppf-driver.properties org.jppf.server.DriverLauncher` | Starts the Java `DriverLauncher` class using a Java virtual machine with no more than 16 MB of memory (`Xmx16m`); using the log4j logging service as configured by [log4j-driver.properties](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/log4j-driver.properties); using the JPPF configuration file [jppf-driver.properties](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/jppf-driver.properties). This program starts up the JPPF manager, as described in [System Design](system-design). |
| `start %JAVA_64_PATH%/bin/java -server -Xms%MEMORY_HHMGR_MIN% -Xmx%MEMORY_HHMGR_MAX% -cp "%CLASSPATH%" -Dlog4j.configuration=log4j_hh.xml org.sandag.abm.application.SandagHouseholdDataManager2 -hostname %HOST_IP_ADDRESS% -port %HOST_PORT%` | Starts the Java `SANDAGHouseholdDataManager` class using a Java virtual machine using the log4j logging service as configured by [log4j_hh.xml](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/log4j_hh.xml); defining the host as the machine with the IP address in `HOST_IP`. This program starts up the Household manager, as described in [System Design](system-design). |
| `start %JAVA_64_PATH%\bin\java -server -Xms%MEMORY_MTXMGR_MIN% -Xmx%MEMORY_MTXMGR_MAX% -Dlog4j.configuration=log4j_mtx.xml -Djava.library.path=%JAR_LOCATION% org.sandag.abm.ctramp.MatrixDataServer -hostname %HOST_IP_ADDRESS% -port %MATRIX_MANAGER_PORT% -ram 1500 -label "SANDAG Matrix Server"` | Starts the Java `MatrixDataServer` class using a Java virtual machine using the log4j logging service as configured by [log4j_mtx.xml](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/log4j_mtx.xml). |

After preparing the computing environment by setting paths, the `runSandagXX.cmd` (where XX is 01, 02, 03, or 04 in SANDAG’s application) instructions then start up a Java program, which needs to be initiated prior to the travel model being executed. Note that these scripts need to be called from each machine on the cluster individually. The following command is used to start the CT-RAMP nodes: 

| Statement | Purpose |
|---|---|
| `start %JAVA_64_PATH%\bin\java -server -Xms16m -Xmx16m -cp "%CLASSPATH%" -Dlog4j.configuration=log4j-sandag{X}.properties -Djppf.config=jppf-sandag{X}.properties org.jppf.node.NodeLauncher` | Starts the `psExec` program that starts the node on machine {X}, where {X} is 01, 02, 03, or 04 in SANDAG’s application. |

Most of the JPPF-related configuration parameters have been optimized for the SANDAG travel model application and, as such, need not be modified. There are, however, a handful of parameters described in the table below that may need to be modified to meet the specifications of the computing environment upon which the model is being executed. Each of the files listed below can be found in the **conf** directory.

<table>
	<tr>
		<th>File Name</th>
		<th>File Function</th>
		<th>Statement</th>
		<th>Purpose</th>
	</tr>
	<tr>
		<td><code>jppf-clientDistributed.properties</code></td>
		<td>JPPF Client Driver Control file</td>
		<td><code>driver1.jppf.server.host = 172.16.34.40</code></td>
		<td>IP address of the main computer (<b>MUSTANG</b>, <b>CHARGER</b>, <b>AZTEC</b>, or <b>GAUCHO</b>)</td>
	</tr>
	<tr>
		<td><code>jppf-driver.properties</code></td>
		<td>JPPF Driver Control file</td>
		<td><code>jppf.server.host = 172.16.34.40</code></td>
		<td>IP address of the main computer (<b>MUSTANG</b>, <b>CHARGER</b>, <b>AZTEC</b>, or <b>GAUCHO</b>)</td>
	</tr>
	<tr>
		<td rowspan="3"><code>jppf-node{x}.properties</code></td>
	  	<td rowspan="3">Remote JPPF Node Control file</td>
	  	<td><code>jppf.server.host = 172.16.34.40</code></td>
	  	<td>IP address of the main computer (<b>MUSTANG</b>, <b>CHARGER</b>, <b>AZTEC</b>, or <b>GAUCHO</b>)</td>
	</tr>
	<tr>
		<td><code>processing.threads = 18</code></td>
		<td>Number of computing cores on node {X}</td>
	</tr>
	<tr>
		<td><code>other.jvm.options = -Xms45000m -Xmx50000m -Dlog4j.configuration=log4j-sandag{X}.xml -Dnode.name=sandag02</code></td>
		<td>Maximum amount of memory, in MB, to allocate to node {X}</td>
	</tr>
</table>

The final configuration file that needs to be edited prior to executing a model run is the `sandag_abm.properties` file located in **conf**. This file serves as the general control module for the entire model application. Descriptions of the properties can be found in [Properties File](properties-file).

## Scenario Directory

A travel model scenario consists of both application and data files organized in a specific directory structure. A SANDAG travel model scenario contains 12 directories: **application**, **bin**, **conf**, **emme_project**, **input**, **input_truck**, **logFiles**, **output**, **sql**, **python**, **uec**, and **report** (as shown in the figure below).

![](wiki_images/abm_scenario_directory.png)

* The **application** directory contains ABM model jar file `sandag_abm.jar` and third-party libraries. 
* The **bin** directory contains command line batch files to run ABM from DOS, a batch file to set environmental variables, and the stand-alone executables like psexec and pskill.  
* The **conf** directory contains the model configuration files, Java instructions and properties files, and the Java logging files. 
* The <a href="#emme_project_directory"><strong>emme_project</strong></a> directory contains the Emme-related data and settings, as well as the scripts to run the model, including highway, transit skims, and assignment, as well as commercial vehicle model, the external model, and the truck model.  
* The **uec** directory contains the [Utility Expression Calculator](utility-expression-calculator) (UEC) files that specify the choice models.  
* The **input** directory contains the input files required to run the specific scenario. 
* The **input_truck** directory contains all truck model input files. 
* The **logFiles** contains all logging files created during a model run, including logging from the client, logging for each computing node, and logging for specific ABM modules.  These files will contain debugging information in case of an error; the same information is also logged in the Modeller Logbook.
* The **output** directory contains all ABM outputs, including both intermediate and final outputs, such as trip lists, trip tables by mode, highway, transit and bike assignment results, highway and transit skimming results, and EMFAC summaries. 
* The **sql** directory contains all SQL scripts for creating ABM database structure and data loading.  At the end of each model run, results in the output directory are loaded into a SQL database, which serves as the foundation for system performance summary and statistical analysis. 
* The **python** directory contains all Python scripts for creating EMFAC2011 and EMFAC2014 input files. 
* The **report** directory contains the network and matrix results at the end of the model run for processing by the data loader. 

<a id="emme_project_directory"></a>
### Emme Project Directory

Prior to a model run, the **emme_project** directory is a template project with a pre-configured Emme database and project settings, but not yet populated with data. This template Emme project, configured for use with the SANDAG model, can be generated using the [init_emme_project.py](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/emme/init_emme_project.py) script found under the [emme directory](https://github.com/SANDAG/ABM/tree/ABM2_TRUNK/src/main/emme) in the SANDAG ABM github repository. This script can be run from a command line with the Emme libraries installed under python. Use `python init_emme_project.py –h` or `--help` for usage instructions.

Below is a complete list of the Emme project directories and a description of their contents. Note that most of the content and structure is standard for an Emme project, except the **Database_transit** directory which is a custom for the SANDAG model. 

* The **Database** directory contains the main Emme data (Emmebank, matrix files, network attribute and shape files) with both traffic and transit input data, and the traffic results and matrices.  
* The **Database_transit** directory contains the transit results and matrix data (using the TAP zone system). Created during a model run (not present in template project).
* The **Logbook** directory contains the Modeller Logbook and associated files. 
* The **Media** directory contains image files, shapefiles and DBF files. 
* The **Network_builds** directory contains the saved build files from the Network editor.
* The **Scripts** directory contains the sandag_toolbox.mtbx script and Emme Notebook scripts. 
* The **Specifications** directory contains project specific tool specifications.
* The **Views** directory contains network views created with Emme.
* The **Worksheets** directory contains links to General worksheets and tables, plus any saved worksheets or tables. Custom worksheet files can be added here to be available in the Emme Desktop. 
* The **data_tables.db** file is the data tables database.
* The **emme_project.emp** file is the main Emme project settings file. Open (*double-click*) to launch the Emme Desktop with this project.

The `sandag_toolbox.mtbx` contains the Python scripts which implement the assignments, aggregate demand models, master run and other auxiliary model steps. The toolbox must be present under the `emme_project/Scripts` directory to run the model (this step is included in the [init_emme_project.py](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/emme/init_emme_project.py) script). A separate script,  which generates the toolbox file [build_toolbox.py](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/emme/toolbox/build_toolbox.py),  can be found under the [toolbox directory](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/emme/toolbox) in the SANDAG ABM github repository. Use `python build_toolbox.py –h` or `--help` for more.

Emme comes with a distribution of Python 2.7 that is configured to work with Emme APIs. If third-party Python libraries are required, the Python path (under *Application Options*) may be changed to use a different Python installation. The Emme libraries must also be installed in this Python installation using the *Install Modeller Package* button. For further details on configuring a custom installation see *Python path* in Emme help.

### Input Directory

The **input** directory contains the input files required to run the specific scenario, including a MGRA-based land use input file, synthetic population files, highway network files, transit network files, bike network files, network access files such as walk and bike time/logsums between MGRAs and TAZs, special market model input files, as well as warm start trip tables. More specifically, the input directory contains the following types of data (see [Input Files](input-files) for details on each file): 

* MGRA-based land use inputs 
* PopSyn data
* Network: highway
* Network: transit
* Network: bike
* Network: auxiliary
* Intermediate: calculated accessibilities data and shadow pricing files
* Special market: Airport Model data
* Special market: Commercial Vehicle Model data
* Special market: Cross Border Model data
* Special market: External Model data
* Special market: Special Event Model data
* Special market: Visitor Model data
* Warm start trip tables from previous model runs

### UEC Directory

*Under normal circumstances, users would not need to edit any of these files.*

The **uec** files are used by the CT-RAMP UEC Java package to both locate input variables and specify utility equations that describe each discrete choice. The input variables and specifications are defined and stored in a Microsoft Excel workbook. The use of Excel enhances the flexibility and transparency of the model system (utility coefficients, model structures, etc.) can be edited via Excel (rather than via difficult to follow text files or source code).  Each UEC workbook (i.e. Excel file) consists of at least two worksheets. One must be the UEC datasheet, which defines the input files used in the utility expressions, including zonal (vector) data and level-of-service "skims" (matrix data). The second, third, fourth, etc. page specifies one or more multinomial or nested logit models via a unique UEC utility sheet. The utility sheet consists of three sections, as follows: 

* The first section specifies the nesting structure of the logit model -- if omitted, a multinomial structure is assumed; 
* Next, variable names, or tokens, are defined for use in subsequent (moving down rows) utility equations; and, 
* The final section defines the utility terms, typically a variable and a coefficient for each of the logit model's alternatives.  
The CT-RAMP Java code controls model flow handles output files (e.g., trip tables, tour records), facilitates debugging, and allows for the UECs to access variables stored in memory (e.g., the results from upstream logit models). The UEC solve method returns an array of doubles dimensioned to the number of alternatives specified in the utility sheet. The array contains the sum-product of each of the formulas and coefficients for each alternative, which is the utility for each alternative. This array can then be used with a logit model object to first compute alternative probabilities and then simulate choices.

<a id="hh_matrix"></a>
### Household Manager and Matrix Manager

Before executing a model run, the travel model requires a Household Manager and a Matrix Manager to be created. In the SANDAG model application, the Matrix Manager resides on the same machine as the main CT-RAMP client process. The Matrix Manager is tasked with managing all of the skim matrices used by the choice models. When a skim is needed, a request is made to the Matrix Manager, which then reads the required skim from disk and stores it in memory. Once in memory, each matrix is available to any other JPPF node process that may need it.

The Household Manager is tasked with managing the simulated households, as well as each simulated person in each simulated household. The Household Manager provides the JPPF nodes with information regarding the households for which the JPPF nodes are applying choice models and stores the resulting information computed by the JPPF nodes. To help keep run time down, the synthetic population is read from disk and stored in memory at the beginning of the application and then continuously updated as choice models are completed and iterations are performed. When the last iteration is complete, the necessary information is written to disk.

Both the Household Manager and Matrix Manager have substantial memory footprints.

<a href="#top">Go To Top</a>

[Next Section: Input Files](input-files)