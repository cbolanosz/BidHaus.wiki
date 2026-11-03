# Weeklys

## Weekly 1 - 2026-07-20

### Cristian Bolaños

**What did you do last week?**  
Analyzed existing secure escrow tools to see how payments can be held safely until the buyer receives the item.

**What are you going to do this week?**  
Outline the step-by-step rules for our buyer-first dispute resolution process.

**Are there any obstacles in the way?**  
No, everything went smoothly this week.

---

### Juan Bedoya

**What did you do last week?**  
Defined our target audience (buyers who fear scams and honest private sellers) and outlined the core product vision.

**What are you going to do this week?**  
Draft the initial features for the marketplace, such as seller badges and buyer ratings.

**Are there any obstacles in the way?**  
I think the biggest trouble was trying to clearly separate our product features from traditional peer-to-peer auction sites.

---

### Miguel Marín

**What did you do last week?**  
Researched how private auction fraud happens and identified the main security needs for our platform.

**What are you going to do this week?**  
Define how the seller identity verification process will work to prevent fake accounts.

**Are there any obstacles in the way?**  
No, everything was done without any issues.

---

## Weekly 2 - 2026-07-27

### Cristian Bolaños

**What did you do last week?**  
Defined the step-by-step rules for our buyer-first dispute resolution process and reviewed how disputes could be handled fairly between buyers and sellers.

**What are you going to do this week?**  
Work on prioritising the main requirements for the platform and help organize them according to their importance for the users.

**Are there any obstacles in the way?**  
One challenge was deciding which features should be considered essential for the first version of the application.

---

### Juan Bedoya

**What did you do last week?**  
Drafted the initial features for the marketplace, including seller badges and buyer ratings, based on the needs of our target users.

**What are you going to do this week?**  
Organize the project in GitHub and help create the requirements specification for the main features of the application.

**Are there any obstacles in the way?**  
We had some difficulty deciding how to organize the requirements clearly and avoid including features that are not necessary for the first version.

---

### Miguel Marín

**What did you do last week?**  
Defined how the seller identity verification process could work to prevent fake accounts and make the marketplace safer.

**What are you going to do this week?**  
Write and organize the requirements for the identity verification and security features using the requirements specification template.

**Are there any obstacles in the way?**  
No major obstacles. The main challenge was making the security requirements clear and simple enough to understand.

## Weekly 3 - 2026-08-03

## Cristian Bolaños

**What did you do last week?**  
Created the GitHub repository and set up the basic project management structure for the team, including the initial configuration needed to start working on the project.

**What are you going to do this week?**  
Start working on the first project issues and contribute to the development of the main features of the application.

**Are there any obstacles in the way?**  
We had some small difficulties while setting up the repository and deciding how to organize the project, but they were solved as a team.

---

## Juan Bedoya

**What did you do last week?**  
Helped organize the initial project structure and reviewed the GitHub setup to make sure the team could work together on the project.

**What are you going to do this week?**  
Start working on the first issues of the project and help develop the initial features of the auction platform.

**Are there any obstacles in the way?**  
No major obstacles. The main challenge was getting familiar with the project structure and the way we are going to organize the work in GitHub.

---

## Miguel Marín

**What did you do last week?**  
Set up the initial Django project structure and prepared the basic configuration needed to start developing the application.

**What are you going to do this week?**  
Start working on the first development issues and build the initial functionality of the application using the Django structure.

**Are there any obstacles in the way?**  
We had some minor configuration issues while setting up Django, but they were resolved and the project is now ready for development.

## Weekly 6 - 2026-08-17

### Cristian Bolaños

**What did you do last week?**
Analyzed the new functional requirements that we needed to address and participated in discussions about which features should be prioritized for the next stage of the project.

**What are you going to do this week?**
Analyze the technologies that could be used to implement the main requirements and continue refining the functional requirements based on the project's needs.

**Are there any obstacles in the way?**
One challenge was deciding which technologies would be the most appropriate for the project while keeping the implementation feasible and consistent with the requirements.

---

### Juan Bedoya

**What did you do last week?**
Reviewed the new functional requirements and participated in discussions about the technologies that could be used for the application. We also listened to recommendations from the student assigned from later semesters, who shared advice based on their previous experience.

**What are you going to do this week?**
Help define the technology stack and continue organizing the new functional requirements according to their importance and complexity.

**Are there any obstacles in the way?**
The main challenge was comparing different technological alternatives and determining which ones were the best fit for the project's scope.

---

### Miguel Marín

**What did you do last week?**
Analyzed the new functional requirements, particularly those related to the platform's security and core functionality. We also received feedback and recommendations from the student assigned from later semesters, which helped us identify possible improvements.

**What are you going to do this week?**
Continue refining the requirements and investigate how the selected technologies can support the main functionality and security needs of the application.

**Are there any obstacles in the way?**
No major obstacles. The main challenge was incorporating the feedback received while keeping the project focused on the requirements and scope of the current version.

## Weekly 7 - 2026-08-31

### Cristian Bolaños

**What did you do last week?**
Implemented the account side of the platform: creating an account, logging in with email and password, logging out, and the administrator flow to approve or reject a verification request. Also reworked the header of the site so that the session state and the account options are visible on every page.

**What are you going to do this week?**
Review the work of the team, close the remaining details of the sprint and prepare the component, data and deployment diagrams for the delivery.

**Are there any obstacles in the way?**
Approving a request has to update the role and the verification state of the user at the same time, and keeping both consistent took an extra iteration before it worked properly.

---

### Juan Bedoya

**What did you do last week?**
Implemented the submission of the identity document for seller verification and the badge that marks a verified seller on the auction pages, including the deletion of the document once the request is resolved.

**What are you going to do this week?**
Test the verification flow end to end with real accounts and help review the notification work once it is finished.

**Are there any obstacles in the way?**
Identity documents cannot be stored in the public media folder, because only an administrator is allowed to read them. Solving it required a separate private storage and a view that checks the role before serving the file.

---

### Miguel Marín

**What did you do last week?**
Started the email notifications of the platform: the result sent to the winning bidder, and the notice sent to a bidder whose bid has been surpassed.

**What are you going to do this week?**
Finish the three notifications, add their tests and integrate them with the auction closing command so that they are sent automatically.

**Are there any obstacles in the way?**
Sending email requires SMTP configuration that is not part of the code, so the notifications the console backend until the credentials are ready.

## Weekly 10 - 2026-09-21

### Cristian Bolaños

**What did you do last week?**
Presented the account requirements and the component, data and deployment diagrams. Attended the session on ways to implement AI agents in projects, and met with the managers and their professor to discuss the differentiating factor of BidHaus and the plan to finish the second delivery inside the third one.

**What are you going to do this week?**
Work with the team on narrowing the platform to a single auction sector, most likely automobiles, and rewrite the parts of the requirements and the diagrams that the change affects.

**Are there any obstacles in the way?**
Focusing on one sector this late means revisiting decisions that were already documented, and the work of finishing the second delivery does not count towards a grade, so we have to fit it in alongside the third one.

---

### Juan Bedoya

**What did you do last week?**
Tested the identity verification flow end to end with real accounts. Attended the session on implementing AI agents in projects and the meeting with the managers, where we discussed specialising the platform in one sector and how to close the second delivery.

**What are you going to do this week?**
Study what specialising in vehicle auctions implies for the data we ask a seller for, and help close the pending points of the second delivery.

**Are there any obstacles in the way?**
A vehicle needs information that a generic article does not, so it is not yet clear how much of what is already built has to change.

---

### Miguel Marín

**What did you do last week?**
Finished the email notifications and integrated them with the auction closing command. Attended the session on implementing AI agents in projects and the meeting with the managers and their professor about the direction of the project.

**What are you going to do this week?**
Look into where an AI agent could add real value to the platform, and support the team in adapting the project to a single auction sector.

**Are there any obstacles in the way?**
The notifications still depend on SMTP credentials that are not configured yet, so they keep running against the console backend.

## Weekly 11 - 2026-09-28

### Cristian Bolaños

**What did you do last week?**
Held meetings about the direction of the project and concluded that the application does not need to focus on a single auction sector, so it keeps its general scope. Also reviewed the Sprint 3 issues and divided them among the team.

**What are you going to do this week?**
Build the escrow flow and the seller's view of their auctions: retain the winner's payment in escrow (FR14), confirm that an item was received (FR15), release the escrow funds to the seller (FR16) and let sellers consult their own published auctions (FR12).

**Are there any obstacles in the way?**
The escrow issues depend on each other. Funds can only be released once the reception is confirmed, so they have to be built in that order, and the payment states must stay consistent across all three.

---

### Juan Bedoya

**What did you do last week?**
Reviewed the requirements we had already documented to check that they still hold now that the application keeps its general scope, and helped close the pending points of the second delivery.

**What are you going to do this week?**
Work on the trust score and commission features: calculate a trust score per auction (FR25), approve or reject identity-verification requests (FR23) and deduct the application commission (FR20).

**Are there any obstacles in the way?**
It is not yet clear which signals should count in the trust score or how much weight each one should get, especially because the score has to work for any type of item. FR25 also has to be ready before the score can be displayed.

---

### Miguel Marín

**What did you do last week?**
Looked into where an AI agent could add real value to the application and supported the team in keeping the project's general scope after those meetings.

**What are you going to do this week?**
Work on the administrator review of auctions and the trust score display: approve or reject auction publication requests (FR36) and display the trust score of an auction (FR26).

**Are there any obstacles in the way?**
Displaying the score depends on the calculation Juan is building in FR25, so I will coordinate with him on the format of the score. The email notifications also still depend on SMTP credentials that are not configured yet.

## Weekly 13 - 2026-10-19

### Cristian Bolaños

**What did you do last week?**
Closed the third delivery: the escrow money flow, the commission charged to the seller when the funds are released, the trust score of each auction and the page where a seller consults everything they have published. Prepared the component, data and deployment diagrams of the sprint, the brand identity, the interface captures and the retrospective, and demonstrated the platform to the professor.

**What are you going to do this week?**
Plan the fourth and last sprint around two goals: finishing the requirements that are still open and deploying the application on AWS, which is the topic of this week in the schedule. On the development side, start the dispute flow so that a buyer who does not receive the item as described can open a case and attach evidence.

**Are there any obstacles in the way?**
The deployment diagram we drew assumes a single server holding the database file and the uploaded photographs, so we have to confirm which AWS service gives us that without changing the database engine, and the application still has to be served over HTTPS, which is a requirement we have not had to satisfy while working locally.

---

### Juan Bedoya

**What did you do last week?**
Finished the administrator flow to approve or reject an identity-verification rw pages with real accounts, checking that only the buyer, the seller and anadministrator can open a transaction.

**What are you going to do this week?**
Study what the deployment on AWS needs from the configuration of the project, ay by email together with the review of how the passwords are stored, so thatthey follow the standard the security requirement asks for.

**Are there any obstacles in the way?**
The recovery link travels by email and the email credentials live outside the cnot versioned, so the flow cannot be tested end to end until those values existin the server environment.

---

### Miguel Marín

**What did you do last week?**
Implemented the moderation of publication requests, so that an auction a selleran administrator approves it, and the panel that shows the trust score of anauction with the factors that produced it.

**What are you going to do this week?**
Support the deployment on AWS and build the page where a bidder consults all th

**Are there any obstacles in the way?**
Closing an auction and sending its notifications still happens inside the web request, which works on our machines but has to be moved to a scheduled task before the application runs on a
server with real users.

## Weekly 14 - 2026-10-26

### Cristian Bolaños

**What did you do last week?**
Planned the fourth sprint with the team and wrote the whole remaining backlog as issues on the project board, assigned and ordered, so that each of us knows what is ours. Also fixed a gap left by the third delivery: a seller who had sold a lot could not reach the retained payment from their own page, only by typing the address by hand.

**What are you going to do this week?**
Start the dispute flow, which is the largest piece of the sprint: opening a case over a transaction, attaching evidence to it and resolving it as an administrator. In parallel, study what the deployment on AWS requires and begin updating the component, data and deployment diagrams, because the disputes add tables that none of the three diagrams show yet.

**Are there any obstacles in the way?**
A dispute has to block the release of the funds while it is open, so it touches the part of the system that already moves money and that we closed last sprint. It has to be built without breaking what is already working, and the diagrams cannot be updated until the shape of the new tables is settled.

---

### Juan Bedoya

**What did you do last week?**
Reviewed the state of the requirements that are still open and agreed with the team on which ones are mine for this sprint. Went over the account flows again to see what the password recovery can reuse from what already exists.

**What are you going to do this week?**
Build the recovery of a forgotten password through a link sent by email, and review how the passwords are stored so that they follow the OWASP standard the security requirement asks for.

**Are there any obstacles in the way?**
The recovery link travels by email, and the email credentials are kept outside the repository, in a local file. Until the server environment has them, the flow can only be tested against the console, not with a real inbox.

---

### Miguel Marín

**What did you do last week?**
Closed the requirements that were mine in the third delivery: the moderation of publication requests and the panel that shows the trust score of an auction.

**What are you going to do this week?**
Build the page where a bidder consults all the bids they have placed, and prepare the measurement of twenty concurrent bidders that the performance requirement asks for.

**Are there any obstacles in the way?**
The database we use serialises the writes, so measuring twenty simultaneous bids may show locking errors that do not appear when a single person is bidding. We have to decide how many times a bid is retried before it is reported as failed.

## Weekly 15 - 2026-11-02

### Cristian Bolaños

**What did you do last week?**
Built the dispute flow end to end: opening a claim over a retained payment, attaching evidence to it, and resolving it as an administrator, which is what finally moves the money one way or the other. Added the mutual rating between the two sides of a completed sale, in a component of its own so that no dependency between modules points backwards. Completed the search filter by seller rating, which the specification had asked for since the first sprint and could not be built until ratings existed. Deployed the application on an Amazon EC2 instance and wrote the deployment validation and the system design of the delivery.

**What are you going to do this week?**
Present the sprint review with the team, record the video of the delivery, and close the sections of the wiki that are still open: the usability analysis and the weekly reports that are missing.

**Are there any obstacles in the way?**
The deployment runs over HTTP and not HTTPS, which the specification asks for: a certificate needs a domain name, and the laboratory only gives a public IP that changes every time the instance restarts. Each restart also means updating the configuration of the server and the address written in the wiki.

---

### Juan Bedoya

**What did you do last week?**
Implemented the recovery of a forgotten password through a link sent by email: the link works once, expires on its own, and the form answers the same whether or not the address belongs to an account, so it cannot be used to find out who is registered. Reviewed how the passwords are stored against the OWASP standard and left the algorithm written down as a decision of the project instead of inheriting it from the framework.

**What are you going to do this week?**
Test the recovery flow against a real mailbox now that the server sends through a mail provider, and help close the delivery.

**Are there any obstacles in the way?**
Sending real email needed credentials that cannot live in the repository, so the flow could only be tested against the console until the server had them configured.

---

### Miguel Marín

**What did you do last week?**
Built the page where a bidder consults every bid they have placed, with an index so that ttabase once per row. Measured the registration of twenty concurrent bids against the twoseconds the performance requirement asks for, and serialised the writers so the measurement holds.

**What are you going to do this week?**
Support the sprint review and the recording of the video, and review what the performance ication ever runs on more than one process.
                                                                                                                                                                                                             **Are there any obstacles in the way?**
The lock that serialises concurrent bids coordinates the threads of a single process. It meets the requirement on the server we deployed, but it would not on an installation with several workers, which is written down as a known limitation.

# Retrospectives
## Retrospective Sprint 1 - 2026/08/07
 
What should we continue to do?
 
- **Writing every requirement with the specification template from the first draft.** It forced
  us to state a measurable validation criterion for each one, and that removed most of the
  ambiguity of our first version.
- **Deriving the requirements from the Product Vision Board** instead of inventing features.
  Every functional requirement can be traced back to a feature of the *Product* section or to
  a business goal.
- **Reviewing the deliverable against the evaluation rubric before submitting**, not after.
- **Recording each class activity in the Wiki on the same day it is done**, while the decisions
  are still fresh.

What should we start doing?
 
- **Prioritising by value and not by technical dependency.** Our first prioritisation placed
  sign-up, log in and password hashing as Must have because the system cannot work without
  them. The feedback we received was clear: they are prerequisites, not selling points, and
  they were pushing the real core of the MVP — the auction cycle and the escrow — out of the
  first sprint.
- **Splitting compound requirements from the start.** Several of our requirements joined two
  actions with "and", which breaks the *singular* property required by ISO/IEC/IEEE 29148 and
  makes them impossible to verify individually.
- **Delivering each artefact in the format that was asked for.** Our Product Vision Board was
  written as independent sections instead of a board, and it had to be redone.
- **Assigning a responsible member and an iteration to every issue at the moment it is
  created**, instead of leaving drafts to be completed later.  

What should we stop doing?
 
- **Starting the documentation of a deliverable a few days before the deadline.** This
  deliverable required an ISO 29148 specification, usability requirements and logical database
  requirements that we had not anticipated, and we found out too late.
- **Assuming the content of an assignment from the class slides alone.** The effort
  distribution, the sprint placement rules and the required number of requirements were only
  stated in documents we read late.
- **Letting a weekly report slip.** We missed the report of week 2 and it was noticed. The
  meeting is worth little if it is not recorded.
- **Working on a deliverable without agreeing first on who does what.** It caused duplicated
  work on the requirements table.

 ## Retrospective Sprint 3 - 2026/10/12

  ### What should we continue to do?

  - Implementing one requirement at a time and closing it with a single commit that carries its identifier. The history now reads as the list of requirements in the order they were delivered, and tracing a requirement to its code takes one `git log`.
  - Measuring every requirement against the validation criterion we wrote for it. We built a throwaway test for each one, ran it, recorded the number and deleted it: FR12 answers in 10 ms against a limit of 3 seconds, FR14 retains the payment in 13 ms against 10 seconds, FR25 scores an auction in 157 ms against a minute. The criterion stops being decoration and becomes evidence.
  - Writing a test for every service function. The suite went from 221 to 345 tests this sprint, and three of the defects we found were found by a test and not by a person clicking.
- Letting a component find out what happened through a signal instead of importing the module that caused it. `escrow` and `analytics` both hold foreign keys to `auctions`, so the reverse import would have been a real circular-import error. The dependencies point in one direction and a new component can be added without touching the old ones.
- Keeping the diagrams in step with the code in the same sprint, not at the end. When the professor asked us to rename the fraud-risk score, we changed the specification, the diagrams and the planned code in one pass.

### What should we start doing?

- Reviewing a branch before merging it into `main`. A pull request was merged this sprint that added `python-dotenv` and removed the pinned versions from `requirements.txt`. The project is allowed exactly two third-party packages, and nobody read the diff before the merge button.
- Checking a change against the hard constraints of the project, not only against whether it works. The change above worked perfectly; it was still against a rule we wrote ourselves in the first sprint.
- Walking the complete path of the user after finishing a requirement. FR15 let a buyer confirm that they received an item, the service was correct and the tests passed, and the buyer had no way of reaching the page: a closed auction leaves the catalogue. We only saw it when we tried to demonstrate it.
- Agreeing where one requirement ends and the next begins before starting. FR15, FR16 and FR20 describe a single transition of the money, and we found that out while writing FR15 instead of while planning the sprint.
- Telling the team before changing shared configuration. We turned `DEBUG` off by default and the next person who pulled got the site with no styles at all, because with it off Django stops serving the stylesheet.
- Running `git pull` before starting the day's work. Two pushes were rejected this sprint for work that had been sitting on the remote since the morning.

### What should we stop doing?

- Treating a requirement as finished because its tests are green. Tests prove that the rule holds; they do not prove that a person can find the button.
- Showing information to whoever happens to be on the page. We put the breakdown of the platform commission on the payment page, and that meant every buyer could read what BidHaus charges the seller. It is a commercial term between those two, and it was corrected only because someone asked why the buyer was seeing it.
- Redoing a diagram three times for the same reason. The data diagram was rebuilt because relationships pointed at the wrong rows, then again because the lines overlapped, then again because the components were not legible. Agreeing on the notation and the layout once would have cost less than the three rounds.
- Assuming that the author of a commit is the only thing Git records. Several commits were pushed with one of us as the author and another as the committer, and GitHub displayed both names, which is exactly what we were trying to avoid.

## Retrospective Sprint 4 - 2026/11/03

### What should we continue to do?

- Implementing one requirement at a time and closing it with a single commit that carries its identifier. Four sprints in, `git log` is still the list of requirements in the order they were delivered.
- Measuring every requirement against its own validation criterion with a throwaway test: FR17 in 3.1 ms against 10 seconds, FR19 in 3.5 ms against 24 hours, FR24 in 5.2 ms against 3 seconds, FR33 in 38 ms against 2 minutes.
- Writing a test for every service function. The suite went from 345 to 566 tests.
- Deciding where a new model belongs by the direction of the dependencies. `Rating` looked like it belonged in `accounts`, but that would have made `accounts` import `escrow`, which already imports it; we created `reputation` on top of the stack instead, and the component diagram still has no cycle.
- Putting the rules of the specification in the database and not only in the services, so a script that skips the service layer still cannot write a row the specification forbids.

### What should we start doing?

- Deploying at the beginning of the sprint. On the last evening we found that the tutorial installs Python 3.11 while Django 6 needs 3.12, that it never runs `migrate`, and that `DEBUG` left on hides the error pages we built in sprint 3.
- Keeping the demonstration data in a script in the repository. We rebuilt it by hand four times, and twice reached a review with nothing to show for a requirement that worked.
- Checking the wiki against the sections of the deliverable template a week before, not the night before. Section 1.4 was empty and five weekly reports were missing, after the previous delivery already took points for that.
- Re-reading a finished requirement when a new one touches the same data. FR3 had asked for a filter by seller rating since sprint 1 and shipped without it for three sprints, because ratings did not exist until FR24 created them.
- Looking at what a new state does to pages written before it existed.hat the seller had received the money while it was frozen in a dispute.

### What should we stop doing?
                                                                                                                                                                    - Arriving at a delivery without the video. Ten points out of a hundrerything we lost on diagrams, corporate image and meetings together.
- Letting the repository show no work between deliveries. We scored 6 of 12 on the repository of delivery 3 in a sprint where we wrote seven requirements. The work existed; the evidence did not.
- Assuming a flow is consistent because each of its parts is. Signing up and recovering a password matched an email address ignoring capitalisation; logging in demandedthe exact spelling. Written in different sprints, never read side by s
- Trusting a link the framework builds for us. The admin linked identity documents through `MEDIA_URL`, where those files are deliberately not served: it looked right, reached nothing, and had it worked it would have handed the file out wg.

