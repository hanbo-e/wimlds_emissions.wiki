# 2021_07_01
<details>
<summary>Minutes</summary>

Feedback on E's presentation<br>
* Use more visuals and less text
* Problem and solution tied together well
* Too detailed background information given length of talk
* Add 'my contributions' slide
* Usually don't show code, but in this case choice to show was OK
* More of a summary at the end needed
* Good explanation of Decision Tree
* Slides could be formatted better
* Better flagposting
* Mix in a few client oriented slides with the tech oriented slides
* Be prepared for "what you learned" questions
* Careful with hammering in on data quality, be more positive about it
* If you don't want to be asked about something, don't mention it (like the package)
* For mixed audience say a word about precision and recall
* It is possible to turn the question on the questioner, e.g. would you have used XGboost?
* Prepare questions for the interviewers upfront


</details>

# 2021_06_10
<details>
<summary>Minutes</summary>

Questions from Nisha
* What information goes into the score?
* Can I communicate this to people?
* Maybe zip-code data should not be included because of the sensitivity of SES
* How would we split the evaluation groups
<br>

Comments from Holly
* Presentation very clear and customer centric
* The simulation of 'had we implemented solution in 2020' very good
* The ides of an evaluation is good
* Good contextualization (knowing about mechanical vs. electronic odometers causing data anomalies inspires confidence)
<br>

Comments from Kat
* Good presentation in general
* Good choice to focus on solution being implemented before summer
* Presentation flag-posts on the left are a good choice
* Solution slide too crowded - better to split into two
* Graph might be too complex for non-data people
* Using full data set to project the number of cars failing the test
* Be consistent between using full sentences and fragments (summary slide inconsistent)
<br>

Comments from Noa
* From perspective of client very clear presentation
* 44% reduction in pollution might be a lot to promise
* Switch the order of presentation - first show infographic with how many cars pulled of road, then show graph
* Using slide animation can enhance the story telling and reduce information overload for viewer
* Advise client that zip-code data not be ignored since the data already potentially has bias in the form of 'MAKE'
* Suggesting using a drop-down good and understandable for non tech people
* Define what we mean by 'failed car' at least for a tech audience
<br>

Comments from Holly
* The A/B testing not so clear
* A/B testing might not be the most practical solution, consider instead a pilot test station, quarterly analysis compared to previous year
* Think about how much to tell the client about why the solution needs to be changed within two years
* Emphasize to client that things like change in policies and unexpected human behavior might influence how good the system works and that is why it needs to be reevaluated
<br>

General Presentation Tips<br>
Structuring
* Use flag posts either visual or auditory
* Consider that the visuals compete with the auditory information for audiences attention - don't overload
<br>

Tone
* Wording can suggest being on client level or being an expert above client level
<br>

Strategy
* Choosing what to say to whom, when
* If there is a mixed tech none-tech audience send technical report after presentation
<br>

For Technical Handover
* Slides might be useful
* Talk more about the process than the implementation (why we did this more than the how)
* Kat advises against going through a github repo as your audience can easily derail you

</details>

# 2021_05_27
<details>
<summary>Minutes</summary>

* Generating all the possible trees is similar to the random forest
* Good job presenting someone else's work
* Good visualizations
* Concern that 2020 is not a good year to test our model on due to potential covid factors
* Our car policy needs to take into account any cars not handled by our model
* Ordering the cars and discovering the fails faster is a very clever approach
* Why is the precision/recall tradeoff our choice, not the clients? - Because precision will minimize the pollution, and with the priority queue not much change for client
* What are we doing next? -Random Forest, -Explainer Dashboard, -Redo comparison on 2019
* Consider getting data on if car is getting tested for change of ownership
* Can gain of priority queue be held over years?
* Testing sites in particular areas might be overloaded with our system early in the year
* Testing sites might be overloaded with more re-tests early in the year
* Alternative: A system in which a certain group of cars comes in more often
* Expect push back from client if policy needs to be changed frequently

</details>

# 2021_05_25
<details>
<summary>Minutes</summary>

* Find the makes to convert to other on training data only, then use that list of makes on the test data to avoid data leakage issue
* From now on working on branches with pull requests. Exception to this is working on our own notebook
* Ir ran over 500 trees, how to pick the best?
* Try increasing max-depth
* Min-depth set to 2

</details>

# 2021_05_20
<details>
<summary>Minutes</summary>

Regarding communicating precision and recall to client:
* Anchor numbers in scale familiar to client
* Compare to current practice precision and recall (93% cars passing)
* Use a table or waffle chart to visualize this for client
* Name the options in terms of analogy e.g. 'Big Net Option' vs. 'Small Trap Option'
<br>Question from mentors:
* What are we trying to get by comparing features in pairs?
* - See which features are best
* Why optimize for recall?
* - Seems fitting for the client
* Why do we think the model is underfitting?
* - Low train and test score
<br>Comments from mentors:
* If model is not overfitting, but we are not happy with model performance, then by definition we are underfitting.
* We might have too high expectations, 75% recall is not so bad in business
<br>How to fix underfitting:
* More features
* More complex model, or model better suited to data
* Less regularization
<br>How to fix overfitting:
* More data points
* Regularization
* (For trees max_depth could be thought of as a type of regularization)
* Pruning (for trees)
<br>Regarding dirty data:
* In real-life, we might end up buying the metadata of the cars and filling it in to improve our model
* Get used to the feeling of dread of training models on bad data
<br>What next:
* Add more features to tree
* Run a random forest
* Visualization for client
* Think about what will happen to the data once we change the system

</details>

# 2021_05_13

<details>
<summary>Minutes</summary>

* Use test data instead of training data for calculating precision and recall
* Depth of 86 with only two features is excessive
* It is probably too early for cost complexity pruning
* Keep adding features to model
* Add a sense of scale to the client question, e.g. "If there was a 10% chance that cars are pulled in but pass the test [...]"
* Tell client there is always a trade off between precision and recall
* Frame client question in terms of "what would be better" not "what would be worse"
* Keep track of model versions in a spreadsheet for example
* Sometimes a even a small improvement in predicition is meaningful for a business
* In worse case one can suggest to the client how they can improve their data collection
* Ask yourself "What data do I wish I had?"
* It is important to interview the people who collect and use the data
* Ask to go to testing station
* For next week add features weight and make
* Look at the top makes, group the others as 'other'
* Use dummy variables for encoding categorical data
* Why add features to the same model instead of trying a different type of model?
* Look at learning curve to identify overfitting
* Compare models on same set of features
* A baseline model is a combination of the model type + initial choice of features

</details>

# 2021_05_11

<details>
<summary>Minutes</summary>


* E presented 2 heuristics and Decision Tree
* Heuristic 2 doing better than DT as far as precision
* G suggested switching the positive class in calculating the recall
* There are strange repeating number values in ODOMETER
* I going to research a good cut-off value for ODOMETER reading
* I going to check reliability of testing sites
* All missing values in WEIGHT are from first weight class
* Any additional data cleaning can be added to G's data.py file
* G going to take another look at features of the failing class

</details>


# 2021_05_06

<details>
<summary>Minutes</summary>

* Meet next Thursday as planned
Feedback on I's presentation:
* Nice use of plots
* Q: Were there a lot of missing values?
* A: For WEIGHT ~11000, down to 8000, for ODOMETER ~800
* Consider using WEIGHT_CLASS instead of WEIGHT
* Q: What is VIF?
* A: Test for multicolinearity
* MAKE_MODEL_YEAR might be overwhelming for the model and too time consuming, consider using CAR_TYPE instead
* Or work with the major models and group the minor models into 'other' category
* Or engineer a feature that would capture the feature we are after (brand quality), but do this later in process
* Q: What is a baseline model?
* A: A BL model is a way of finding errors along the way and can consist of: <br>
1. Create a simple heuristic to predict pass/fail and calculate the accuracy/precision/recall
2. Use a very simple machine learning model, like a Decision Tree or Logistic Regression with a minimum amount of features and get accuracy/precision/recall 
3. Compare the performance of more complex models to these values <br>
* A Decision Tree is K's favorite choice for a baseline model
* K suggests starting with as few features as possible and adding features progressively
* G concerned about taking care of bias
* K skeptical about data balancing algorithms
* Logistic Regression more sensitive to imbalance than Decision Tree
* Q: What is a three way split?
* A: Split data into Train, Validation, and Test portions

Tasks:
1. Write out in clients words whether they are more concerned about precision or recall
2. Create Decision Tree baseline model
3. Convert ODOMETER to miles per year
4. Check and clean WEIGHT and WEIGHT_CLASS to see if we can use this feature

</details>


# 2021_05_04

<details>
<summary>Minutes</summary>



Notes Tuesday Team-Meeting <br>
- We only look at OVERALL_RESULT == 'P' or 'F'
- Open questions, what is VEHICLE_TYPE and ESC
- Weight might not be so important
- VEHICLE_AGE seems very important
- Concern regarding cleanliness of data -> iterate over exploring and cleaning data
- Engine Size more informative than CYL
- ODOMETER and AGE not as correlated as expected
- Two possible strategies, focus on existing features (faster) focus on engineering new features (slower)
- Question raised about which features are fixed? Vehicle weight is fixed
- G would like to look at ZIP_CODE at some point
- Ask mentors how much time to spend on feature engineering
- Decision made on which features to keep and drop for now

Notes Tuesday Retrospective:
- Retrospective is part of SCRUM / KANBAN / Agile workflow
- It is a way to change the way a team works
- Agreed that there is a need for an overview of tasks, notes, and decisions
- Github has such functionality
- Check how to use github with jupyter notebooks
- Reminder that G's main work day is Tuesday, let's work with this
- If possible, let's hangout
- Increase collaboration

Decisions:
- We will stay up to 20 minutes after Thursday meetings to agree on tasks for coming week
- Fixed presentation rotation (Eeva -> Guli -> Irene)
- Prepare for team meetings by previewing code
- Prepare for team meetings by posting our agenda points beforehand

Praise:
- Good communication
- Glad to hear other's perspectives
- Mentors happy with content of our presentations

</details>


# 2021_04_30

<details>
<summary>Minutes</summary>



Feedback G:

- Model year for car is often one year predated
- Consider typos in data entry especially in car make/model
- Consider that dropping data can make the failed group small
- Creation of 'Age' variable is a good idea
- Good data cleaning
- Check fail/pass distributions after data cleaning
- Good decision to drop the 'A' and 'O' rows
- Take first test of day, rather than last
- Question from mentors - how where the correlations calculated?
- Have a look at the pd.corr documentation and play around with the correlation calculation options
- Don't take the correlation plots too seriously for now - have a look at the effect of outliers
- Keep in mind that zip code (and car make) correlate with SES (socio-economic status)
- Potentiall use car previous test history to generate more features
- Consider the difference between two tests

Feedback I

- Good to keep question over the plot
- Good to understand Cylinder + ESC variables
- CO2 values interesting but check for missing values and keep that information close to plot
- The question with missing values is always, why are the missing? Randomly or due to a pattern.

Feedback E

- Repairs interesting, but largest category is 'Other', so perhaps not so much information here

What to focus on in upcoming week?

I - combine analysis with G's work <br>
G - Cleaning eg. filling missing values

Features to focus on:

Age, Odometer, Delta-Test, Engine Size, ESC

Look at which features are related.
Consider combining them.
Regarding pandas 'categorical' dtype - read documentation and update group

Other comments

- Bootstrapping problem, for new customer use one model, for returning customer second model, but keep this in mind for the future
- Have a look at the reliability of each testing center
- Keep in mind there is a fine line to walk in fixing missing values and the time one invests in this
- For our top features we should 1. Know current state of data 2. Have plan to improve the state (e.g. missing value filling)
- Reflect on teamwork for the retrospective, what works? what could work better?

</details>


# 2021_04_28

<details>
<summary>Minutes</summary>


Team meeting:

G split the table into:
1. Car Features
2. Emission Test
3. Visual Test
4. OBD
5. Repairs

G started by examining the Target, saw large bias.

Q: What your approach to EDA and why?

G:
She learnt to look at the target first.
Then for bigger data sets start by looking at related features first.
For smaller data sets explore by data type (categorical, numerical, cyclical (e.g. date/time, day using sin, cos), geographic data.

I:
She was taught that every look at the data is a comparison, thus raising the likelihood of a false positive. Take a more hypothesis driven approach to EDA, for example "Older cars pollute more".

</details>


# 2021_04_22

<details>
<summary>Minutes</summary>



Client Presentation Feedback <br>
1. Do more expectations management
-Ask client more about what exactly their concern is
-Consider scenario in which the model does not give an answer
-Consider scenario in which the model gives the wrong answer
-Find out from the client if they are more worried about a false positive or a false negative
-Give client levels of risk
2. There was not balance between the two solutions we presented
3. Ending was abrupt
4. Summary should also include a mention of next steps
5. Prototypes and mockups are gold, having the website in the presentation was great
6. Ask more specific questions from the client like "Would it be possible to go to a testing center and observe?"
7. In dealing with doubts about the feasibility of a proposed project: if there is a very specific doubt, for example "I need car tyre information, will it be available" directly ask the client. If it is more general ask yourself, "What is the most I can get out of this data?" "Is that still valuable?"

Preparation for Meeting on 29th April 2021
1. Carry out EDA
2. Useful to have a hypothesis in mind before doing visualizations
3. Think of EDA as "Interviewing your data"
4. Consider which columns to prioritize
5. Feel free to adapt the project as we learn the data
6. Think about the base line model from the eda

</details>
