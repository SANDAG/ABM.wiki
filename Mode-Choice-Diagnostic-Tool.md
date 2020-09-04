The mode choice diagnostic tool is intended to help analyze mode choice calculations in SANDAG's activity-based travel model. The tool runs a diagnostic synthetic population through the activity-based model in order to visualize their tour mode choice probabilities and utilities. The synthetic population is generated to cover several user-defined key market segment attributes (origin and destination micro-zones, auto ownership categories, income categories, autonomous vehicle availability, selected person characteristics) and uses default values for other market attributes (e.g. employment status, number of persons per household). The tool provides model users with the ability to visualize model calculations in a way that does not depend on the stochastic nature of the activity-based model. It should be noted that the tool provides a window into the calculations but the utilities and probabilities in the actual model can and will be different than what the tool shows, since the full model results are dependent on many contextual variables (household and person characteristics, origin and destination, exact departure and arrival time, etc) that are too numerous to take into account in the diagnostic population.

### Mode Choice Diagnostic Tool Implementation

A Python script reads a user-provided properties file specifying default values for the synthetic population and csv files specifying origin and destination microzones to cover. The script then generates the diagnostic population, a file of representative tours (work, shopping) for the population, along with other information required to run mode choice. The activity-based model reads in these generated household, person and tour files and outputs an individual tour file with appended mode choice probabilities and utilities for each tour. Finally, a Python-based diagnostic visualizer (Jupyter Notebook) allows users to query and map results for the diagnostic population and their tours.  The following sections describe the setup and application of this tool:

 * <a href="#process-overview">Process Overview</a>
 * <a href="#configuring-the-mode-choice-diagnostic-tool">Configuring the Mode Choice Diagnostic Tool</a>
 * <a href="#running-the-mode-choice-diagnostic-tool">Running the Mode Choice Diagnostic Tool</a>
 * <a href="#visualizing-the-mode-choice-diagnostic-results">Visualizing the Mode Choice Diagnostic Results</a>

The mode choice diagnostic tool is broken up into 2 main components: the diagnostic population creation and model run procedure is implemented as an Emme tool, and a stand-alone diagnostic visualizer implemented in a Jupyter Notebook. 

The [mode choice diagnostic](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/emme/toolbox/diagnostic/mode_choice_diagnostic.py) Emme tool was created using [Python](https://www.python.org/) and utilizes the [pandas](http://pandas.pydata.org) and [yaml](https://yaml.org/) packages to generate the synthetic population. There are 3 main inputs to stand-alone Emme tool: a list of [origin MAZs](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mode_choice_diagnostic/origin_mgra.csv), a list of [destination MAZs](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mode_choice_diagnostic/destination_mgra.csv) and a [configuration file](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mode_choice_diagnostic/syn_pop_attributes.yaml). 

When [[creating a scenario folder | setup-and-configuration#create-a-scenario-folder]], a mode choice diagnostic (**mcd**) directory is created within the scenario directory's **input** directory. The **input/mcd** directory will contain the 3 input files (listed above), which users can edit. After a successful mode choice diagnostic run, an **mcd** directory will be created within the scenario directory's **output** directory. The **output/mcd** directory will be populated with the output synthetic population files and the final tour output file containing utilities and probabilities along with other tour attributes (origin, destination, purpose, etc.).

[comment]: <> (DIAGNOSTIC VISUALIZER TEXT)

## Process Overview

The mode choice diagnostic tool consists of the following procedures:

#### 1. Generate Synthetic Population:

First, the mode choice diagnostic tool generates a synthetic population using the specified target market attributes from the configuration file along with the list of specified origin and destination MAZs. The resulting synthetic population files are output to the **output/mcd** directory.

#### 2. Copy and Edit Properties File:

Next, the mode choice diagnostic tool reads the main [SANDAG AB Model properties](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/sandag_abm.properties) file, modifies a number of property tokens so that it is compatible with the mode choice diagnostic tool, and then saves a copy of the properties file as `sandag_abm_mcd.properties`. The new properties file is saved in the same directory as the original properties file (**conf** directory).

#### 3. Run Mode Choice:

Next, the activity-based model reads in the newly generated synthetic population files and outputs tour mode choice probabilities and utilities for each tour and destination. The resulting tour file, along with other mode choice outputs, are output to the **output/mcd** directory.

#### 4. Diagnostic Visualizer:

Finally, the results of the tool may be queried, visualized, and explored using the [SANDAG Mode Choice Diagnostic Visualizer Notebook](https://github.com/SANDAG/ABM/blob/revert_mtx_mgr/validation/python/mode_choice_visualizer.ipynb). Filter the output data by purpose, mode, income, autos, etc. and superimpose the probability and/or utility results over a map of the region.

## Configuring the Mode Choice Diagnostic Tool

Configuring the mode choice diagnostic tool involves specifying target market attributes along with desired origin and destination MAZs.

### Specifying Target Market Attributes

Users may specify attributes for household, person and tour files that will be used to create synthetic population files for target market segments. The target market attributes are set via the `input/mcd/syn_pop_attributes.yaml` configuration file. Upon scenario creation, the configuration file is populated with default attributes for the mentioned files. 

*It should be noted that not all synthetic population file attributes may be set. Attributes such as total number of household members or employment statuses are kept as pre-defined fixed values.* 

#### Household Attributes

The resulting target households will be generated using all possible combinations of the household attribute values listed in the table below. For each household attribute, users must specify all desired category values of said attribute so that they are included in the output household files.

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hinc</td>
		<td>Household income(s)</td>
	</tr>
	<tr>
		<td>veh</td>
		<td>Number of vehicles in household(s)</td>
	</tr>
	<tr>
		<td>hht</td>
		<td>
			Household/family type(s):<br>
            0 = Not in universe (vacant or GQ)<br>
            1 = Family household: married-couple<br>
            2 = Family household: male householder, no wife present<br>
            3 = Family household: female householder, no husband present<br>
            4 = Nonfamily household: male householder, living alone<br>
            5 = Nonfamily household: male householder, not living alone<br>
            6 = Nonfamily household: female householder, living alone<br>
            7 = Nonfamily household: female householder, not living alone
		</td>
	</tr>
	<tr>
        <td>bldgsz</td>
        <td>
            Building size(s) - Number of Units in Structure & Quality:<br>
            1 = Mobile home or trailer<br>
            2 = One-family house detached<br>
            3 = One-family house attached<br>
            4 = 2 Apartments<br>
            5 = 3-4 Apartments<br>
            6 = 5-9 Apartments<br>
            7 = 10-19 Apartments<br>
            8 = 20-49 Apartments<br>
            9 = 50 or more apartments<br>
            10 = Boad, RV, van, etc.
        </td>
    </tr>
    <tr>
        <td>unittype</td>
        <td>Household unit type(s):<br>
            0 = Non-GQ Household<br>
            1 = GQ Household
        </td>
    </tr>
</table>

#### Person Attributes

Each household has a fixed number of persons (2) where the first person is a worker and the second a non-worker. Therefore, person attributes must contain exactly 2 values (1 for each household member) where the first value corresponds to the worker and the second to the non-worker.

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
        <td>age</td>
        <td>Age of person</td>
    </tr>
    <tr>
        <td>sex</td>
        <td>
            Gender of person<br>
            1 = Male<br>
            2 = Female
        </td>
    </tr>
    <tr>
        <td>miltary</td>
        <td>
            Military status of person:<br>
            0 = N/A Less than 17 Years Old<br>
            1 = Yes, Now on Active Duty<br>
            2 = Yes, on Active Duty in Past, but Not Now<br>
            3 = No, Training for Reserves/National Guard Only<br>
            4 = No, Never Served in the Military
        </td>
    </tr>
    <tr>
        <td>grade</td>
        <td>
            School grade of person:<br>
            0 = N/A (not attending school)<br>
            1 = Nursery school/preschool<br>
            2 = Kindergarten<br>
            3 = Grade 1 to grade 4<br>
            4 = Grade 5 to grade 8<br>
            5 = Grade 9 to grade 12<br>
            6 = College undergraduate<br>
            7 = Graduate or professional school
        </td>
    </tr>
    <tr>
        <td>educ</td>
        <td>
            Educational attainment:<br>
            0 = N/A (Under 3 years)<br>
            1 = No schooling completed<br>
            2 = Nursery school to 4th grade<br>
            3 = 5th grade or 6th grade<br>
            4 = 7th grade or 8th grade<br>
            5 = 9th grade<br>
            6 = 10th grade<br>
            7 = 11th grade<br>
            8 = 12th grade no diploma<br>
            9 = High school graduate<br>
            10 = Some college but less than 1 year<br>
            11 = One or more years of college no degree<br>
            12 = Associate degree<br>
            13 = Bacehlor's degree<br>
            14 = Master's degree<br>
            15 = Professional degree<br>
            16 = Doctorate degree
        </td>
    </tr>
</table>

#### Tour Attributes

Like person attributes, tour attributes must contain exactly 2 values (1 for each household member) where the first value corresponds to the worker and the second to the non-worker.

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>start_period</td>
		<td>
			Start Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>end_period</td>
		<td>
			End Period:<br>
			1 = Before 5:00AM<br>
			2 = 5:00AM-5:30AM<br>
			3 through 39 is every half hour time slots<br>
			40 = After 12:00AM
		</td>
	</tr>
	<tr>
		<td>av_avail</td>
		<td>
			Autonomous vehicle availability for the tour:<br>
			0 = No<br>
			1 = Yes
		</td>
	</tr>
</table>

### Specifying Origin and Destination MAZs

In addition to target market synthetic population attributes, users may specify both the desired origin and destination MAZs via the `input/mcd/origin_mgra.csv` and `input/mcd/destination_mgra.csv` files, respectively. All specified origin MAZs will be populated with the target market households and persons. Every household worker will have a mandatory work tour destined to each of the specified destination MAZs. Similarly, every non-worker will have a non-mandatory shop tour destined to the same MAZ as the worker.

## Running the Mode Choice Diagnostic Tool

Users may launch the stand-alone mode choice diagnostic Emme tool via the **Emme Modeller** interface (as described in [Run the Model](run-the-model)). Within the **Emme Modeller**, the mode choice diagnostic GUI may be accessed via *SANDAG toolbox > Diagnostic > Mode choice diagnostic*. To commence the tool, users simply need to click on *Run*, as is shown in the figure below.

![](wiki_images/mode_choice_diagnostic_tool.PNG)

## Visualizing the Mode Choice Diagnostic Results

Launch the [MC Visualizer Jupyter Notebook](https://github.com/SANDAG/ABM/blob/revert_mtx_mgr/validation/python/mode_choice_visualizer.ipynb) and configure using the Diagnostic Tool outputs. Users must ensure [Jupyter](https://jupyter.org/install) is installed on their system. The [mc_utils.py](https://github.com/SANDAG/ABM/blob/revert_mtx_mgr/validation/python/mc_utils.py) helper file must be in the same directory as the notebook. Users will also need a MGRA shapefile of the study region in addition to the Diagnostic Tool outputs.

<a href="#top">Go To Top</a>

[Next Section: Properties File](properties-file)