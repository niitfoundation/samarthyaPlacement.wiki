## Details of SamarthyaPlacement Repo

### components
- consists of the main UI for the coordinator portal and its components have been described below

#### about-us 
- consists of the about-us section covering details of the company itself

#### admin-registration
- contains UI of the registration form for the admin

#### candidate-search
- contains UI for candidate search feature available for the coordinator portal

#### cardDialog 
- contains the UI that is available for a coordinator to view the Profile card of the candidate searched

#### centres
- contains UI that helps to add, edit and delete the centres available controlled by the admin

#### dashboard
- contains the UI for the main home page which consists of a stacked bar graph component and counts of students registered
- also gives a count of students who need to be followed up regarding their placement

#### employers
- yet to be written

#### event-post
- yet to be written

#### forget-password
- contains UI for forgot password

#### import-candidate
- contains UI for the import candidates feature of coordinator portal and allows only JSON file to import

#### job-post
- yet to be written

#### job-roles
- contains UI that helps to add, edit and delete the job-roles available controlled by the admin

#### languages
- contains UI that helps to add, edit and delete the languages available controlled by the admin

#### locations
- contains UI that helps to add, edit and delete the locations available controlled by the admin

#### login
- this component contains the UI for login into coordinator portal

#### password-reset
- this component contains UI for password reset feature

#### placementHistoryForm
- this component contains UI for the placementHistory form which opens up only when the admin searches a candidate to check his/her placement details by clicking Detailed profile view

#### postlogin-registration
- this component contains the UI for header and footer layout post login

#### prelogin-registration-layout
- this component contains the UI for login header and footer

#### professions
- contains UI that helps to add, edit and delete the professions available controlled by the admin

#### profileDetail
- contains the UI component that is displayed after clicking the Detailed Profile View where the coordinator or admin can edit the placement details of a candidate

#### qualifications
- contains UI that helps to add, edit and delete the qualifications available controlled by the admin 

#### skills
- contains UI that helps to add, edit and delete the skills available controlled by the admin

#### stackBarGraph
- contains the UI of stacked bar graph showing details of number of students placed, yet unplaced, inprogress etc.

#### verify-email
- contains the UI component that sends a verification email to verify the user

### services
- contains all the services that are required in the client end

#### auth.guard and authentication.service 
- they are the services that are responsible for authenticating the user

#### candidate-search.service
- they are the services that are responsible for search candidate feature in coordinator portal

#### customnode.service
- these services allow adding, editing and deleting any profession, jobRole etc. 

#### data.service 
- fetches data to snackbar as required that is not a valid user or unauthorized user etc.

#### email.service
- consists services for resetting the password and for sending email

#### json-data.service
- consists of services to fetch data regarding locations, centres, languages etc.

#### graphData.service
- consists of service to fetch graph data available

#### placement-register.service
- consists of services to add a user/admin after registration

### contains package.json file, tslint and tsconfig files, app.module and app-routing files