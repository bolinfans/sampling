# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `1`

Describe the purpose of your survey:
```
The purpose of this survey is to determine what factors contrubute to high turnover rate in low level empolyees hired in the past 'few' months. The survey will therefor be designed to documment sources of dissatisfaction amoung this group of employees as well as document the qualities of employees belonging to groups with lower turnover rates.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population:
All individuals who have been employed with our company within the past 3 years. This includes individuals who are currently employed, and those who were hired or done any work for us within this time frame.

Sampling Frame:
The company's employee email databse. A list of emails with each individual email corresponding to an individual employee who has or had worked for our company.

Sampling Units:
Individual employees or former employees who have been employed with us in the past 3 years.

Observational Units:
Individual emloyees or former emplotees who have responded to our survey on work experience.

Sampling Strategy:
Quota Sampling. The population is divided into 2 strata; current and former employees. The survey is sent to all individuals in the sampling frame by company email, and we enforce a quota of X current and Y former employees to respond to this survey before analyzing our data. While this method is suceptable to a few sources of bias, I think the advantages outweigh them. 

The main reason I selected this sampling strategy is that it could be able to sample individuals not currently employed by the company. This avoids the coverage bias that comes with only surveying current employees since data collected from these employees cannot be used to represent the attitudes/work experiences of those who have left the company.

However, this sampling strategy is prone to non-response bias. Individuals not currently employed by our company are less likely to respond to our survey than those currently employed. Furthermore, this lower sample size could lead to measurement bias, since former employees may be dissatisfied with the company could be more likely to give negative feedback, while those who feel neutral towards the company may ignore the survey. I hope that choosing Quota sampling would give a high enough response rate to reduce non-response bias.
```

Your 5-10 question survey:
```
1. How long have you worked for this company?
- [ ] < 3 months
- [ ] 3-6 months
- [ ] 6-12 months
- [ ] 1-2 years
- [ ] 2-3 years
- [ ] > 3 years

2. Are you currently employed at this company?
- [ ] Yes
- [ ] No

3. What Department of the company is your latest role in?
- [ ] Human Resources
- [ ] Accounting
- [ ] IT
- [ ] Customer Service
- [ ] Sales
- [ ] Front-end development
- [ ] Back-end development

4. Did you work remotely or on-site?
- [ ] Completely remote work
- [ ] Hybrid work
- [ ] Completely on-site work

5. Overall, how satisfied are you about your most recent role at the company?
- [ ] Very Satisfied
- [ ] Satisfied
- [ ] Neutral
- [ ] Dissatisfied
- [ ] Very Dissatisfied

6. How would you rate your relationship with your supervisor?
- [ ] Very Possitive
- [ ] Possitive
- [ ] Neutral
- [ ] Negative
- [ ] Very Negative

7. How would managable is your current workload
- [ ] Very Managable
- [ ] Managable
- [ ] Neutral
- [ ] Unmanagable
- [ ] Very Unmanagable

8. Which of the following factors most affect your job satisfaction? (Select up to 3)
- [ ] Work-life balance
- [ ] Workplace culture
- [ ] Salary
- [ ] Benifits
- [ ] Advancement opportunities
- [ ] Job security
## This question may be a little more prone to measurement error since the answers are a bit ambiguous, and not mutually exclusive. However, I think it is valuable to include because we want more detailed feedback on what areas we should improve



```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type
- 2 stage sampling
- 1) Stratafied probability sampling: first sampling unit is one group of telephone numbers linked to one address selected from a strata defined by census area. 
- 2) Then select a telephone number associated with an individual member of the household aged 15+. These are individual sampling units 

2. Sample size
- Approximately 20,000 respondents

3. Target population
- All non-institutionalized persons in any of the 10 provinces (excludes territories) in Canada ages 15 years or older.

4. Sampling frame
- Statistics Canada’s common telephone frame. This records landline and cellular telephone numbers associated with addresses. Groups are defined by groups of phone numbers associated with one address.

5. Survey mode(s) 
- Computer assisted telephone interview
- Electronic questionaire
- respondents classified as volunteers do a longer interview, while those that do not volunteer are randomly assigned to do the same long interview, or a short interview

6. Timeline
- Data was collected from 2018-09-04 to 2018-12-28

7. Response rate
- 41.9%

8. Weights
- Respondents are stratafied by income distribution and weighted such that the income distribution of the respondents in each province matches that of the province from the 2017 CIS distribution by province
- Respondents who are not volunteers are assigned some weight because only a fraction of non-volunteers do the longer survey
- Bootstrap resampling was also done

9. Data processing
- data was validated with similar sources of data including older versions of this survey to analyze changes over time
- data was linked to personal tax reconds if respondents give permission
- linking data gives more data on income that has a higher non-response rate

10. Cleaning, imputation, etc
- Cleaning: SSPE processing steps were carried out by subject matter and survey support staff. Both automatic and manual edits were used. Respondent age was checked against respondent birth date.
- Imputation: A score function selected a 'doner' record with the most similar characteristics to a record with missing data, the 'recipient record'. The value of the doner record was used to fill in the missing data. If no single doner is selected, a group of donors are used

11. Sources of error
- Sampling error: responses may differe from sample to sample, and differ from the population mean. Bootstraping helps estimate this type of error
- Non-Sampling error: coverage error due to not including households without telephones in sampling frame and non-response bias, since non-responding individuals may be nmar. Weighting was used to try to account for this.  

12. Limitations, known biases, etc
- Terretories are excluded from this survey, may lead to coverage error if we are to use results to geenralize to all Canadians instead of those in provinces
- Coverage error: households without telephones were excluded from the survey population
- Non-response bias leading to fewer First Nations Peoples' responses. There is little survey data collected from people belonging to First Nations Peoples who live on reserve
- Questions relating in incomes have high non-response rates

13.
https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
https://www150.statcan.gc.ca/n1/pub/89f0115x/89f0115x2019001-eng.htm
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 14 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
