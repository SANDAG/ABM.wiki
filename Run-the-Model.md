This section provides instructions for executing the travel model. For a description of the underlying computing environment, see [Computing Environment](computing-environment); for a general description of the underlying system design, see [System Design](system-design); for a description of the configuration files likely needing to be modified before executing the model, see [Setup and Configuration](setup-and-configuration). 

## Execute Entire Model Stream via Emme

One can run though the entire model stream from the CT-RAMP java-based models through assignment from within Emme. This starts the household manager, matrix manager, JPPF driver, builds skims, runs all model components, and performs highway and transit assignments. The current SANDAG implementation runs three full iterations of the models (i.e. the model starts with assignment of base-year trip tables, and speeds from previous assignments are fed back through the entire model stream). 

The SANDAG travel demand model is executed via the Master run tool, which can be run from Emme Modeller. To access the Master run tool, start from a project configured as described under [Setup and Configuration](setup-and-configuration).

1. Open **Emme Desktop** using the `emme_project/emme_project.emp` file. Double click on the file, see figure below.

![](wiki_images/emme_project_emp.jpg)

2. Highlight “Scen. 100 (-- --): Empty Scenario” and click *OK*.
3. Open the **Emme Modeller** window, from the ![](wiki_images/emme_modeller_icon.png) icon in the toolbar, or from the menu under Tools -> Modeller. If the icon is greyed out, it’s likely due to unsuccessful creation of emmp_project due to invalid Emme license.
4. From the **Modeller** window, open the SANDAG toolbox in the left-hand pane, and double-click on the **Master run** tool as shown in the figure below.

![](wiki_images/emme_modeller_window.png)

5. The **Master run** tool operates the SANDAG travel demand model. To operate the model, configure the inputs by providing *Scenario ID*, *Scenario title* and *Emmebank title*, and keeping *Number of Processors* to default. *Select main ABM directory* will automatically be set to the current project directory and does not require change. The **Master run** tool UI is shown in in the figure below. 