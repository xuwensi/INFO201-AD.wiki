### **Code Name:**  
Fast and Furious [superscript(1)]

### **Working Title:**  
Formula 1 Safety

### **Team Member Names**  
Wensi Xu  
Kelvin Kam  
Chris Yee  
Hannah Shin  

### **Affiliation**  
Info-201: Technical Foundations of Informatics  
The Information School  
University of Washington  
Autumn 2019  

###  **1.0 Introduction**
  * **1.1 Problem Situation:**  
     * **Direct stakeholders:** The F1 drivers and the workers on their teams, their companies, and manufacturers of the cars and the parts.   
     * **Indirect stakeholders:** Viewers and families of racers.   

     * **What values and tensions are in play for societies and individual people?**   
        Choose Desired Values: There are specific parts of the cars designed to protect the drivers from extensive damage 
Elicit Stakeholder Views and Values: The producers of the shows (direct stakeholders) affect the safety of the drivers but in doing so may deter fans from watching the shows due to the sacrificed aesthetic for safety.       

     * **What are the general issues at stake?**   
         * The lives of the drivers    
         * The ethical argument between money, aesthetics, and safety when it comes to buying safer parts for the car   
   
     * **What policy and ethical elements bear on the problem?**    
         * Is sacrificing safety worth the financial costs and program aesthetics?   

     * **How are you building on this work?**   
         * By visually showcasing the overview comparisons and the condensed data all on one centralized source   

     * **Why do you care about this problem and what motivates you to work on it?**   
         * Everyone’s life is important, therefore we should always strive to improve safety in any dangerous situation. There are countless accounts of companies sacrificing the safety of their clients for the sake of saving money or for visual purposes.   

     * **Representation over time:** As time went on, more and more information about certain car parts and new safety protocols have had immensely decreased the number of crashed in the past few decades.
Work of the future: Changing the current system by introducing new tests and new materials may decrease the racing speed times, however, it also decreases the risks of the driver’s life.
 
  * **1.2 What is the problem?**   
What variables caused the decrease in the number of car crashes in the F1 races over the years?          

  * **1.3 What does it matter?**   
This is important because Formula 1 is one of the top racing shows in the country, which means that there are thousands of viewers. People watch these shows but seldom think about the risks associated with racing going hundreds of miles per hour. Every piece of the car and passing every protocol counts. It is extremely distressing to see a racer lose their life on live television, therefore having a website that condenses and presents all of the previous data and trends to hopefully help the direct stakeholders understand how to continuously prevent accidents from occurring.   

  * **1.4 How it will be addressed?**  
We will be addressing the problem by visualizing the trends of car accidents throughout the decades of F1. By showcasing the trend and providing a universal point for all of the data, the direct workers for F1 can look into this data and see where their new measures were effective and ineffective for increasing safety for drivers.   
We will also be data wrangling the different datasets from each decade of F1 and join them by their ID column to compare the data.    

### **2.0 Research Questions**    
  * How many lives were impacted or sacrificed purely for the sake of aesthetics and/or money?   
  * How has the number of crashes and deaths decreased throughout the decades?      
  * What caused the increase or decrease in deaths and risk in the F1 races?      
  
### **3.0 The data set**   

* Name: Formula 1 Race Data    
* This dataset was updated to Kaggle.com by Chris G. on Nov 28th, 2017. It contains data about Formula one from 1950 through the 2017 season, consisting of tables describing constructors, race drivers, lap times, races, results of each race, and seasons.    
* https://www.kaggle.com/cjgdev/formula-1-race-data-19502017     
* Number of observations: 23781    
* Number of attributes: 68     
* Source cleanliness: High. Data preparation is not needed.   
* Used Appropriate collection methods: Unknown    
* Appropriate provenance and curation: Unknown. Chris G. declared that the dataset was downloaded from ergast.com at the conclusion of the 2017 season and was originally gathered and published by Chris Newell.   
* Algorithmic bias: None   
* Data weaponization potential: None  
* The envisioning cards we used for our stakeholders were automotive manufacturers, government departments that are responsible for global warming, and environmental associations.   
* The strength of our dataset is that we were able to find datasets that we thought could have related to the increase of safety in certain vehicles and which manufacturer was responsible for making those vehicles.
* The weakness of our dataset is that we were not able to find data on exactly how safe the vehicles we were looking at are and what aspect of those vehicles made the vehicle safer than others.
* We organized our data by separating our information to a different CSV file in our GitHub.
* We did not reshape our data.
* We did not use the missing values.
  
### **4.0 Information Visualizations**   
First, we visualized the data set by giving the user a general sense of where F1 races occur around the world by creating an interactive map showing the exact locations of where each race track is around the world. Clicking on the location will allow the user to get more detailed information such as the track’s name.  
![](https://github.com/xuwensi/INFO201-AD/blob/master/map.png)       
Second, we created a bar chart to compare the injury and collisions that occurred from 1970-2017, allowing the users to get a general sense of how safety has improved in formula one, with incidents decreasing over the years.
![](https://github.com/xuwensi/INFO201-AD/blob/master/barChart.png)   

### **5.0 Technical description of Shiny application**  
We downloaded our data as CSV files from Kaggle. The packages we used in this project are “dplyr”, “knitr”, “ggplot2”, “leaflet” and “shiny”. We created a data folder and stored all the CSV files in the folder. We created “my_ui.R” and “my_server.R” to store the codes of the user interface and server. Two graphs were created: a geographical map and a bar chart. The geographical map shows the number of injuries in different locations, providing our users with a more detailed and easily understandable visualization. The bar chart compared the total number of injuries and collisions by years, showing the users how safety has been improved in formula one.

### **6.0 Conclusion**  
* **Strengths:**   
Our data and evidence showcase a strong trend, which means that we have a strong correlation case for determining what factors may have led to increased safety.    
* **Weaknesses:**    
Although there are a lot of viewers watching F1, the problem we are discussing does not tackle hot issues such as homelessness or environmental disturbances. Therefore, we were pretty limited to legitimate and relatable data sources. The F1 data on the website mainly just provided a list of differences made, but no evidence of the solid data backing up how those changes decreased safety risks.
Learned lessons: We learned that even though we get data straight from reliable sources, we still need to be cautious with what we are wrangling from the data set to prevent unnecessary overload of information that does not pertain to our topic. We also learned that certain parts of the dataset can be “spotty”, which caused us to look for different column relationships.   
* **Future work:**   
Maybe people who have the desire to look further into the data about safety for F1 can go more in-depth with their research to not only find the correlation between safety changes and the number of accidents but also find a correlation to specific changes such as maybe engine sizes to present a more detailed case.

### **7.0 References**    
* 2017 DHL Fastest Pit Stop Award. (2017, March 26). Retrieved from https://www.formula1.com/en/results/awards/dhl-fastest-pit-stop-2017.html.      
* (n.d.). Retrieved from https://www.f1technical.net/forum/viewtopic.php?t=25999&start=15.       
* History of F1 Safety. (n.d.). Retrieved from https://www.formula1.com/en/championship/inside-f1/safety/history-of-F1-safety.html.     
* 1970s and 1980s. (2015, January 13). Retrieved from https://www.formula1.com/en/championship/inside-f1/safety/history-of-F1-safety/1970s_and_1980s.html.    

### **Appendix 1: DataDictionary**
| Variable Name | Description | Data Type | Measurement Type|
| --- | --- | ---| ---|
| circuitRef | The name of the circuit | String | Nominal |
| location | The name of the location | String | Nominal |
| country | Country name | String | Nominal |
| lat | Latitude of the location | Float | Ordinal |
| lng | Longitude of the location | Float | Ordinal |
| num_accident | The total number of accident happened | Integer | Ratio |
| year | Year of the race | Integer | Ordinal |
| n | Count of number of collision and injuries | Integer | Ratio |

### **Appendix 2: Reflections**
* Hannah: Even though this class is mainly based around helping us code, I have come to the realization that I am a terrible coder. Therefore, when deciding how to split up the work, I found myself to be more useful on the side of research and articulating our findings in written form. We definitely struggled a bit in the beginning when we were establishing the foundations of our project and the problem we were trying to solve; it felt as though we were on different pages regarding the direction of our project. I did not really understand the data and foolishly failed to make an effort to understand it until we met up again to clarify the goals of our project. It took some time but after discussing the project again, we successfully established our foundation. This clarification meeting definitely needed to happen earlier, so that is something that we will be pushing for in the future as our project comes to a finish.

* Wensi: Over the course of doing the project, since I am bad at writing, I was mostly responsible for coding the user interface, server, and graphs. I practiced markdown by reformatting the Wiki in our GitHub repository and learned to use shiny by coding the UI and server. One thing that I found frustrating was that the topic of our first project proposal did not have any matched dataset we could use. Therefore, my group had to shift out focus and redo the entire project. However, we were able to use the same datasets because the status column enables us to focus on how safety had been increasing in formula one. For the projects in the future, I will consider more carefully how I will address the problem and if the topic is suitable. This project also developed my identity as a coder and an innovator. In sum, these are the things that I learned from this project.  
 
* Kelvin: In this project, I am mostly responsible for researching the data and presented the direction we should go in our project. Currently, I am mainly responsible for data researching, data visualization, and data manipulation. One of the frustration is that I have noticed that the data we are using is missing some data from the earlier years of formula 1 possibly due to the lack of sophisticated instruments at the time. Therefore we are using our data beginning in 1970. While the data is not exactly complete, we are able to give the audience a general idea of how safety has been improved. Towards the beginning of the project, we had trouble sticking to one idea as some of the data is really not there for us to use, and there are some details that are hard to understand for most people. I would do differently by really nailing down one criterion where it is easy to understand and where the data exists, such as our transition to technical details to safety.  

* Chris: In this project, I was mostly filling in wherever needed support. The main thing I have worked on was the writing portions because we already have two of our members working on the code. The most frustrating part of the project for sure was the beginning when we were figuring out what problem area we wanted to figure out and what question we wanted to tackle. In the future, I think I would have started by finding graphs that have solids datasets and figuring out a problem question from those, instead of thinking of a question and trying to find the datasets that fit that problem area. I think this project got me to develop my thinking side as it provided me with experience on how to see questions from a different perspective and relate the topic to other questions. One thing I found satisfying while working in a group is that having groups allows you to focus on certain areas that fit your abilities better and allows you to learn how to collaborate and split up work to allow other teammates to succeed.    

### **Appendix 3: Use of Envisioning Cards**
We mainly referred to the envisioning cards during the discussion of our stakeholders and the future implications of our research. The envisioning cards gave us a great starting point to develop research questions and to establish our goals with the project.

