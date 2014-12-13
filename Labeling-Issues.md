We always label every issue and PR that is made, for organization. Our labels are grouped by a letter and then described by a word. Those are:

A group: A stands for area. This tells us what area of code the issue addresses:
* A-frontend: HTML/CSS and client-side javascript, as well as any design or UI discussions
* A-backend: Express, Mongo, and any server-side javascript
* A-testing: Our test suites
* A-infrastructure: Our build process and general server infrastucture

I group: I stands for is. These labels describe the status of the issue
* I-assigned: This issue is assigned to someone to be fixed
* I-blocked: There is another issue that must be fixed before work can start on this one
* I-blocking: This issue needs to be fixed before another issue can be worked on
* I-documented: The changes introduced in this bug have been documented in the wiki

N Group: N is for needs. Lets us know that extra action needs to be taken.
* N-documentation: The changes in the issue/PR will need to be documented in the wiki
* N-input: The team needs to give feedback on the issue/PR
* N-review: Someone qualified to review the code needs to check for errors.

R group: R is for resolved. These are issues that we will close right away, for different reasons:
* R-duplicate: There is another issue/PR that is very similar to this one, so this adds no value.
* R-invalid: The issue/PR is not a valid one for us to worry about. It either doesn't fully describe itself, or is actually an issue with a third-party module we use, and therefore not in our power to fix. 
* R-wontfix: Marking as wontfix means that the team decided the issue/PR wasn't worth the effort to fix. 

T group: T stands for type. This group describes what the issue/PR is about.
* T-bug: Points out a part of our code which is not working as expected.
* T-enhancement: Describes a feature that could be included in our app.
* T-question: Raises a question about something related to the app.