
# Guidelines for writing better pull request descriptions for features.
As we know the description written for the pull request is all you have got to explain. It also helps the reviewer while reviewing your Pull Request. Writing a better description may take time but it is essential. This is the template recommended to follow.

<hr>

TODO:
- [x] Development.
- [x] Test cases.
- [ ] Documentation (If required). 

> The Todo/Status/State of your development helps the reviewer to start review. The review will start only when everything is done.

<h3>Settings (optional)</h3>
This is one line introduction (If required).

--screenshot--

> This section of the description will contain the settings(like HR Settings, Stock Settings) created/changed. It is optional but put this section on top if you have defined any.

<h3>Masters Document Type</h3>

<h4>DocType 1</h4>
This is one line introduction (If required).

--screenshot--

<h4>DocType 2</h4>
This is one line introduction (If required).

--screenshot--

> Master Document Type(DocType) is a BluePrint of Document that is created and linked to other Master or Transactional documents. Ex: Like Employee is a master DocType that is linked with other DocType like Attendance, Check-ins, etc.

<h3>Transactional Document Type</h3>

<h4>DocType 1</h4>
This is one line introduction (If required).

--screenshot--

<h4>DocType 2</h4>
This is one line introduction (If required).

--screenshot--

> Transactional Document Type is a BluePrint of Document which is used frequently like Attendance, Sales Invoice, etc.


<h3>Section 1 (If Required)</h3>
This is one line introduction (If required).

--screenshot--

<h3>Section 2 (If Required)</h3>
This is one line introduction (If required).

--screenshot--

> You can add another section to showcase other developments like reports, dashboards, etc.

<h3>Workflow:</h3>

- Step 1
- Step 2
    - Step 2.1
    - Step 2.2
- Step 3

> It will help the Reviewer to test the feature locally and he can also point out if any changes are required in the workflow.


<h3>Validation: (optional)</h3>

Example:
- User having **Interviewer Role** will only be able to submit **Interview Round, Interview, and Interview Feedback**.

> Most of the time some validation is got missed by the reviewer maybe it is valid or not. It will contain only validations apart from the Standard one.

<hr>

**Advantages:**

* Developer interaction will be reduced during code review.
* Better Description will help the testing team while testing the feature.
* Person from the community will also be able to understand the feature. 

**NOTE:** 

* Pull request only with better description will be reviewed.
* Always try to add as many as screenshots you can for a better review.
* Workflow and DocType(With Screenshot) definition is mandatory.
* Always use Document Type in place of DocType, as per non-developer perspective. 


