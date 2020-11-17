##  Cross Borders Survey:
	* We were able to use the older 2017 cross-border survey to estimate the percent of border crossings by Mexican residents versus San Diego county residents versus non-SD county US residents by POE and lane type/mode. We then apply the share of Mexican residents who return versus who do not return to the POE in the departure day to calculate total targets by market. So now we can calculate, for each POE and lane type/mode, targets for cross-border tours, internal (SD resident) – external (POE) tours, and external (POE)-external (non-POE) trips. 
	* Now the expansion factors will be recalculated and summaries will be re-run and the memo will be updated accordingly.

## Border Wait Times:
	* Regression model will be estimated based on SR11 model runs
	* To start, we need a table of SR11 runs so each row is a scenario and columns are number of lanes, volume etc. 
	* Operational characteristics should be tied to potential future policies
	* First we will describe what data is available. Border wait times used to be static but want to make this a function of some policy (how many booths are open, processing speed).  Border wait time peak demand should be consistent with 30min time slice.
	* There should be an external property file to allow users to represent the future policy. This shouldn't get too specific as things like number of lanes by type can change throughout the day adjusted to demand. This would be something difficult to code to future scenarios.
