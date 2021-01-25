The mode choice diagnostic tool is intended to help analyze SANDAG's activity-based travel model mode choice results. The tool runs a diagnostic synthetic population covering user-defined origin MAZs (i.e. MGRAs) through the activity-based model in order to visualize tour mode choice probabilities and utilities for a target market population. The synthetic population is generated to cover several user-defined key market segment attributes (e.g. auto ownership, income, educational attainment) and uses default values for other market attributes (e.g. employment statuses, number of persons per household). A file of representative tours (work, shopping) is generated for the synthetic population with pre-determined schedules and destinations. The destination MAZs of interest are user-defined. The activity-based model reads in these generated household, person and tour files and outputs tour mode choice probabilities and utilities for each tour and destination. Finally, a Jupyter Notebook based Python diagnostic visualizer plots, maps and charts results and allows users to query results for sample households, persons, tours and destinations. The following sections describe the setup and application of this tool:

 * <a href="#process-overview">Process Overview</a>
 * <a href="#configuring-the-mode-choice-diagnostic-tool">Configuring the Mode Choice Diagnostic Tool</a>
 * <a href="#running-the-mode-choice-diagnostic-tool">Running the Mode Choice Diagnostic Tool</a>
 * <a href="#visualizing-the-mode-choice-diagnostic-results">Visualizing the Mode Choice Diagnostic Results</a>

### Mode Choice Diagnostic Tool Implementation

The mode choice diagnostic tool is broken up into two main components: a stand-alone mode choice diagnostic Emme tool and a stand-alone diagnostic visualizer. 

The stand-alone [mode choice diagnostic](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/emme/toolbox/diagnostic/mode_choice_diagnostic.py) Emme tool was created using [Python](https://www.python.org/) and utilizes the [pandas](http://pandas.pydata.org) and [yaml](https://yaml.org/) packages to generate the synthetic population. There are 3 main inputs to stand-alone Emme tool: a list of [origin MAZs](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/origin_mgra.csv), a list of [destination MAZs](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/destination_mgra.csv) and a [configuration file](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/syn_pop_attributes.yaml). 

When [[creating a scenario folder | setup-and-configuration#create-a-scenario-folder]], a mode choice diagnostic (**mcd**) directory is created within the scenario directory's **input** directory. The **input/mcd** directory will contain the 3 input files (listed above), which users can edit. After a successful mode choice diagnostic run, an **mcd** directory will be created within the scenario directory's **output** directory. The **output/mcd** directory will be populated with the output synthetic population files and the final tour mode choice file.

## Process Overview

The mode choice diagnostic tool consists of the following procedures:

#### 1. Generate Synthetic Population:

First, the mode choice diagnostic tool generates a synthetic population using the specified target market attributes from the configuration file along with the list of specified origin and destination MAZs. The resulting synthetic population files are output to the **output/mcd** directory.

#### 2. Copy and Edit Properties File:

Next, the mode choice diagnostic tool reads the main [SANDAG AB Model properties](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/src/main/resources/sandag_abm.properties) file, modifies a number of property tokens so that it is compatible with the mode choice diagnostic tool, and then saves a copy of the properties file as `sandag_abm_mcd.properties`. The new properties file is saved in the same directory as the original properties file (**conf** directory).

#### 3. Run Mode Choice:

Next, the activity-based model reads in the newly generated synthetic population files and outputs tour mode choice probabilities and utilities for each tour and destination. The resulting tour file, along with other mode choice outputs, are output to the **output/mcd** directory.

#### 4. Diagnostic Visualizer:

Finally, the results of the tool may be queried, visualized, and explored using the [SANDAG Mode Choice Diagnostic Visualizer Notebook](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/mode_choice_visualizer.ipynb). Filter the output data by purpose, mode, income, autos, etc. and superimpose the probability and/or utility results over a map of the region.

## Configuring the Mode Choice Diagnostic Tool

Configuring the mode choice diagnostic tool involves specifying target market attributes along with desired origin and destination MAZs.

### Specifying Target Market Attributes

Users may specify attributes for household, person and tour files that will be used to create synthetic population files for target market segments. The target market attributes are set via the [`input/mcd/syn_pop_attributes.yaml`](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/syn_pop_attributes.yaml) configuration file. Upon scenario creation, the configuration file is populated with default attributes for the mentioned files.

*It should be noted that not all synthetic population file attributes may be set. Attributes such as total number of household members or employment statuses are kept as pre-defined fixed values.* 

#### Household Attributes

Target market households will be generated using the attributes listed in the <a href="#hh_table">table</a> below. The total number of household types generated will be determined by every combination of the household income (*hinc*) and number of vehicles (*veh*) household attributes. For example, in the [configuration file](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/syn_pop_attributes.yaml) snippet below, there are three values for household income and three values for number of vehicles in household, which totals to nine (3x3) household types. The specified values for the remaining household attributes (household/family type, building size, household unit type) will be applied to all households.

```
household:

  # household income
  hinc: [14000, 67000, 120000]

  # number of vehicles in household
  veh: [0, 1, 2]

  # household/family type
  hht: 1

  # building size - number of units in structure & quality
  bldgsz: 2

  # household unit type
  unittype: 0
```

Users must set values for each household attribute where values for household/family type (*hht*), buidling size (*bldgsz*) and household unit type (*unittype*) are limited to their respective attribute categories listed in the table below.

<a id="hh_table"></a>
<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>hinc</td>
		<td>Household income</td>
	</tr>
	<tr>
		<td>veh</td>
		<td>Number of vehicles in household</td>
	</tr>
	<tr>
		<td>hht</td>
		<td>
			Household/family type:<br>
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
            Building size - Number of Units in Structure & Quality:<br>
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
        <td>Household unit type:<br>
            0 = Non-GQ Household<br>
            1 = GQ Household
        </td>
    </tr>
</table>

#### Person Attributes

Each household has a fixed number of persons (two) where the first person is a worker and the second a non-worker. Therefore, person attributes must contain exactly two values (one for each household member) where the first value corresponds to the worker and the second to the non-worker. For example, in the [configuration file](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/syn_pop_attributes.yaml) snippet below, the first person (worker) is a 35 year-old male who has never served in the military, is not attending school and has a bacehlor's degree. The second person (non-worker) is a 20-year old female who has never served in the military, is a college undergradute and is a high school graduate.

```
person:

  # age of persons
  age: [55, 20]

  # gender of persons
  sex: [1, 2]

  # military status of persons
  miltary: [4, 4]   

  # school grade of persons
  grade: [0, 6]

  # educational attainment of persons
  educ: [13, 9]
```

Users must set values for each person attribute where values for gender (*sex*), military status (*miltary*), school grade (*grade*) and educational attainment (*educ*) are limited to their respective attribute categories listed in the table below.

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

Each person in the household generates exactly one tour. The first person is a worker and generates a work tour. The second person is a non-worker and generates a shop tour. The tour properties specify the start and end period and whether an autonomous vehicle is available for each tour (work and shop). For example, in the [configuration file](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/syn_pop_attributes.yaml) snippet below, the first person (worker) starts and ends their tour at time periods 6 (or between 7:00 and 7:30 A.M.) and 27 (or between 5:30 and 6:00 P.M.), respectively. The second person (non-worker) starts and ends their tour at time periods 19 (or 1:30 to 2:00 P.M.) and 23 (or 3:30 to 4:00 P.M.), respectively. Finally, there is no autonomous vehicle available for the tours.

```
tour:

  # start period
  start_period: [6, 19]
  
  # end period
  end_period: [27, 23]

  # av scenario
  av_avail: 0
```

Users must set values for each tour attribute where values are limited to their respective attribute categories listed in the table below.

<table>
	<tr>
		<th>Attribute</th>
		<th>Description</th>
	</tr>
	<tr>
		<td>start_period</td>
		<td>
			Start Period:<br>
			1 = Between 3:00 A.M. and 5:00 A.M.<br>
            2 = Between 5:00 A.M. and 5:30 A.M.<br>
            3 through 39 corresponds to each half-hour interval between 5:30 A.M. and 12:00 A.M.<br>
            40 = Between 12:00 A.M. and 3:00 A.M.
        </td>
	</tr>
	<tr>
		<td>end_period</td>
		<td>
			End Period:<br>
			1 = Between 3:00 A.M. and 5:00 A.M.<br>
			2 = Between 5:00 A.M. and 5:30 A.M.<br>
			3 through 39 corresponds to each half-hour interval between 5:30 A.M. and 12:00 A.M.<br>
			40 = Between 12:00 A.M. and 3:00 A.M.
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

In addition to target market synthetic population attributes, users must specify both the desired origin and destination MAZs via the [`input/mcd/origin_mgra.csv`](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/origin_mgra.csv) and [`input/mcd/destination_mgra.csv`](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/destination_mgra.csv) files  respectively. Households will be created for each combination of household income, auto ownership, origin MAZ, and destination MAZ, with two tours (one work and one school) run through mode choice for each household.

The user is cautioned to be selective about the number of MAZs to include in each file, as model runtime and size of the input and output files can quickly exceed resources if too many zones are specified. For testing purposes, we list all microzones in the origin file and 5 selected destinations in the destination file. Model runtime on a SANDAG server was 120 minutes and the output tour file was just under 0.7 GB. 

## Running the Mode Choice Diagnostic Tool

Users may launch the stand-alone mode choice diagnostic Emme tool via the **Emme Modeller** interface (as described in [Run the Model](run-the-model)). Within the **Emme Modeller**, the mode choice diagnostic GUI may be accessed via *SANDAG toolbox > Diagnostic > Mode choice diagnostic*. To commence the tool, users simply need to click on *Run*, as is shown in the figure below.

*It should be noted that the entire AB model must be run prior to running the Mode Choice Diagnostic Tool so that CT-RAMP inputs (e.g. congested time skims) are available.*

![](wiki_images/mode_choice_diagnostic_tool.PNG)

## Visualizing the Mode Choice Diagnostic Results

Launch the [MC Visualizer Jupyter Notebook](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/mode_choice_visualizer.ipynb) and configure using the Diagnostic Tool outputs. Users must ensure [Jupyter](https://jupyter.org/install) is installed on their system. The [mc_utils.py](https://github.com/SANDAG/ABM/blob/ABM2_TRUNK/input/mcd/mc_utils.py) helper file must be in the same directory as the notebook. Users will also need a MGRA shapefile of the study region in addition to the Diagnostic Tool outputs.

### Configuration

Configure the notebook using the outputs from the previous step. Many values can remain unchanged. Note the additional region shapefile requirement that must be sourced separately. Clicking the button will load the input files and check the configuration for accuracy — this can take several minutes depending on the size of the inputs.

<img src="wiki_images/mc_visualizer_config.png" width="500">

### Filter Selection

Choose from the available options to filter the tool results. The visualizer will plot the utility/probability between the selected zone and all other zones in the tool outputs. The **Direction** option determines whether the selected zone is an origin zone or a destination zone. The **Bins** option will automatically default to six equally-sized chunks spanning the range of the utility/probability values. Changing these breakpoints will modify how the results are shaded on the map. The remaining options can further refine the results; selecting `All` will aggregate (average) all utilities/probabilities across the data dimension.

<img src="wiki_images/mc_visualizer_selection.png" width="500">

### Results

Finally, plot the results with the `Show/Update Map` button. Depending on the size of the input data and broadness of the filter query, this can take some time to render. If the map does not appear, it may be too large to render inline in the notebook — click `Save Map` to save the HTML results to your computer. This file can be opened in your browser.

![](wiki_images/mc_visualizer_prob_plot.png)

<a href="#top">Go To Top</a>