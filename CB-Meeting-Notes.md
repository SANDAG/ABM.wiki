<details>
    <summary>Meeting Notes 06/10/20</summary>

1. Project Page Setup on GitHub Wiki
    - Cross Border Model (CBM) meeting notes will be hosted here in the SANDAG ABM GitHub repository
        -  Is there a need to make a separate wiki repository for the CBM?
            - Probably not given the CBM will eventually be merged into ABM3. We should leave it as is for now.
    - There is now an `asim-cross-border` branch available for the CBM
    

</details>

<details>
    <summary><strong>Meeting Notes 06/10/20</strong></summary>

1. Introductions (All)
2. Background & Objectives (Wu)
    - Cross border model created from a 2010 cross border survey
        - There was an update in 2019 to the cross-border survey
        - One of the tasks include updating the model based on this survey
    - Will be one of the first model components that will transfer over to ActivitySim
        - Goal is to make the model perform better (e.g. run time) than the java model
        - Hopefully, it will make debugging easier than the java-based model
3. 2019 Crossborder Survey (Grace)
    - Caltrans grant funded
        - True North applied and won the RFP for the cross-border survey
    - 1900 travel diaries collected
        - This has been cleaned and is ready for hand-off
    - Goal was to get 7400 intercept surveys
        - RSG would be interested in all of these and all data available
        - No analysis has been done on these intercept surveys, so it is not clear how clean or valid the data is
            - True North utilized digital surveys for 2019 survey (as opposed to paper and pencil 2010 survey data) so this provided for less missing data
            - True North is working on report for the collected data and could be done by the end of the month
                - There will be comparisons between 2019 and 2010
    - @RSG check on confidentiality agreement
    - @Grace will setup a meeting with Tim (and Rick?) to discuss the survey
    - Data file have been provided in SPSS but can have True North convert them to CSV
    - @Grace share data with RSG 
4.  Border Policies in Regional Plans (Hector)
    - Borders programs coordinates 2 groups that have bi-national coordination and participation
        - Common areas:
            - Housing balance
            - Transportation infrastructure
            - Energy supply
            - Freight
        - Currently working with Caltrans on Border Master Plan
        - California’s number 1 export market is Mexico
        - Currently working on covid-19 report, which unfortunately did not make any references to cross-border interactions
  - Border Policies in Regional Plans (Jennifer)
    - Most regional plans thus far have been focused on trolley line expansions and rapid bus services
    - New regional plans:
        - Better connectivity and transportation services
        - How to link communities to transportation network via mobility hubs
        - Heavy rail line providing connections from border to San Diego potentially grade separated (subway perhaps)
        - Airport-to-airport connection (CBX to SAN)
        - Provide second or third runway to SAN
        - CBX has been very successful 
        - Rapid services with dedicated guideways
        - Enhance Otay Mesa POE access to transit station that could enhance pedestrian infrastructure
        - Developing a system of managed lanes for highways in the region
    - @Jennifer to send a list of projects to RSG
    - There is a need for a model to determine effects of these new regional plan items
    - New regional plan is highly focused at cross-border interactions
  - SR11, Data, and Modeling (Rick)
    - Current traffic and revenue studies
        - Tier 2 traffic and revenue studies recently completed by WSP
            - Include border model, forecasts, and data
        - Investment Grade
            - Will begin July or August of 2020
            - Heavy coordination will be required between RSG and this consultant
    - Project Overview
        - Sr-11 will be constructed toward the POE with construction to begin in 2020
        - Within POE, the site is designed that multiple configurations can be built
            - Interchangeable lanes
            - Way it’s being built allows for multiple configurations of regular vehicle and commercial vehicles
    - Data
        - Value of Time info
        - Forecast and border crossing volumes
        - PoV and CV
        - Cross border surveys
        - TJ network congestion
        - Wait times
        - Throughput volumes
        - Hours of operation
        - Processing rates
        - Traveler / lane type forecast
        - Future Tijuana facilities
        - Max/min lane configurations
        - More data to come
    - Physical Innovations
        - Otay Mesa can operate at different configurations
    - T&R Model
        - Tier 2 traffic and revenue model version 2.1
            - POE choice model added
        - Model available on Github
    - Model Requirements
        - Runs on TransCAD
        - Also utilizes R
    - Model Overview
        - POEs are modeled
        - Hourly time periods
        - Demand for passenger vehicles 
        - Trucks
    - Model Flow Chart
        - 5 outer feedback loops
    - Models Inputs and Outputs
        - Inputs
            - Passenger and freight forecasts
            - Networks
            - Processing rates
            - Number of open lanes and hours of operations
            - Value of time
        - Outputs
            - Wait times
            - Lane configs
            - Queue lengths
    - Results
        - On Tableau, MS Power BI, and Excel
    - Model Overview
        - Strictly a vehicle-based model
        - How does toll of sr-11 impact POE demand?
            - ABM can help identify this
        - Overlap	
            - Border data
            - Tj network
            - Zone system
            - Demand projections
            - Socio-economic data
            - Survey analysis
            - DES
            - POE choice model
        - Issues
            - Timing and Velocity
                - Projects are well aligned but velocity of projects are very different
                - Firm will continue to use WSP model with minor enhancements (e.g. looking at weekends)
    - Questions/Comments
        - RSG would like to use all data used thus far
            - Need to verify if data is shareable 
            - There is a plan to have the data ready to share
        - Develop meta-model of disaggregate model?
            - Could reduce run time
            - This was something that had been proposed to reduce wait time portion of model
        - Is there a database of different runs with different scenarios?
            - Yes, but still building it out further
            - More scenarios will be run in the coming weeks
        - Why does it take a long time to run?
            - Largest problem is that with every little change to toll or adding a lane, really influences POE choice. Such changes really changes demand profile of model.
        - What other data will be purchased?
            - Data from INRIX on travel time and speed information in Tijuana
            - Street light data and OD information
            - All this will become clearer in the next week or so. Need to talk to consultant
            - Will probably be purchased up until January of 2021
  - Other border related data (Darlanne)
    - Border Data Acquisition Plan
        - Work in progress
        - Items in yellow are items that could be most useful to RSG; items with ‘*’ are readily available
    - @RSG to let Darlanne know what data has the most priority, @Darlanne share inventory table
    - Base year of the model still not certain
5.  ActivitySim (Ben)
    - [Presentation](https://github.com/SANDAG/ABM/wiki/cb-files/ActivitySim_SANDAG_CB_June_2020.pptx)
6. Scope of Work and Schedule (Ben/Joel)
    - [Presentation](https://github.com/SANDAG/ABM/wiki/cb-files/SANDAG_CB_June_2020.pptx)
    - Need Data as soon as possible
    - Scheduled completion by end of 2021
    - Rather than use SANDAG’s Confluence for meeting minutes, use the Wiki so other partners have access 
    - This model will not be ready for 2021 regional plan given the plan will be done by the end of year 2020 and this model will be done by end of 2021
    - After RSG proposes structure, SANDAG needs to review with planners to get go-ahead
7. Next Steps (All)
    - Create these meeting notes and a [project page](https://github.com/SANDAG/ABM/wiki/CB-Project-Page) to start managing project notes
    - @Grace to send data and data dictionary to RSG
    - @Wu to check where data is from sr-11
    - @Need to check on data sharing agreement
    - @Set up meeting with Tim from True North
    - @RSG will start looking at things to develop design

</details>