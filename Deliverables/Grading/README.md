# **Project: Grading**

Term: Fall 2026  
Purpose: Create an AI based software that can help make grading more efficient

# **Customer Discovery**

* We started by interviewing students, graders, and faculty to learn more about current process. This information will be passed to you privately, so please ask the professor for that information


# **Roadblocks**

* Getting buy in from both faculty and students  
* Concerns over if it is ethical to use AI to grade students and how to keep it fair  
* Desire to not need a standalone solutions and the requirements for integrating with Canvas  
* Having AI build a database for handwriting digitizing  
* Lack of consistent templates or layouts for deliverables  
* Competitors already established

# **AI Learnings:**

* Specificity Challenges \- When iterating through changes, without specifying to only change a specific aspect, and nothing else, Gemini can sometimes make changes to other areas that result in loss of function, or new formatting. This was common when requesting multiple changes at once, such as implementing the course overview page along with optimizing tab structures, leading to the inability to switch between submission items.   
* Functionality Issues \- Text recognition for handwritten documents is still struggling to produce accurate results.   
* Single Chat Usage \- When remaining in the original gemini chat where this prototype was built, as iterations run on, the time between prompt and response grows dramatically. A work around that helped was to export the .html code from a chat, move to a new chat in gemini, and begin with importing the code.   
* LMS Integration \- The prototype aims to link to resources such as canvas and gradescope. This has not yet been checked for functionality, and will need looking into for future steps. 

# **Next Steps:**

* Focus on handwriting transcription tool to digitize handwritten assignments and create better workflow for analysis  
* Look into what would be required to integrate into Canvas

# **Our Recommendation:**

* Based on feedback from current students and faculty along with the tools that are already available on campus through the center of teaching and learning, it is our team's recommendation that this product concept be sunset. The financial outcome of this product appears to be lacking since the current alternative is a more affordable option either with current available tools or student teaching assistants to help with grading. If the leadership team determines they would like to pursue the concept, the best next steps would be to focus on handwriting analysis and digitizing tools. 

# **Current Prototype:** 

* Prototype: [Most Recent Prototype](https://sites.google.com/mtu.edu/profgrade-ai-v4/home)  
* Code: [university-module-system/Deliverables/Grading/ProfGrade\_AI\_Platform.html at main · jeffreywallphd-ai/university-module-system](https://github.com/jeffreywallphd-ai/university-module-system/blob/main/Deliverables/Grading/ProfGrade_AI_Platform.html)

## **Once In the Platform**

* **Tab O**: Class roster management is where professors can add their students and
the corresponding handwriting calibration sheets for their classes. Per our
handoff document, the prototype does not yet accurately identify and extract
handwritten submissions from student work.
* **Tab 1**: Rubric and format setup allows professors to select the type of
assignment to be graded and create/upload the corresponding rubric for the
assignment. It highlights the weights for each section and an associated
description for the success criteria.
* **Tab 2**: Upload & Evaluation Studio allows professors to upload a student's work
for an assignment, and ProfGrade Ai will evaluate the work against the success
criteria. Key trust indications include ProfGrade's explanation of every
deduction against the rubric criteria, and professors must scroll through and
accept each suggested grade for the rubric sections before final grades are
released.
* **Tab 3**: Class Gradebook & Analytics shows overall student performance,
highlighting key areas that were commonly missed in an assignment, allowing
professors to revisit them as needed during lectures. The API Key is not yet
validated, but the goal is that the class gradebook could directly tie into a
Canvas course, allowing for easy release Of grades to students.
