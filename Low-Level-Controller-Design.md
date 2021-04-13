This document covers the basic logic process on page query.

# Page Gets:

### Handling GET URLs
For get requests, the URLs listed in the high-level document can be parsed in any of several ways, with the ultimate goal being in this format:
//[domain]/[page_name]
These formats will be accepted but will not be the official format of links:
//[domain]/page/[page_name]
//[domain]/?page=[page_name]

All navigation for teachers and students will be handled via a navbar at the top with basically the entire site, and buttons in the middle of the page.

### Page Get Navigation and their key variables

These will be handled via delegate-like interfaced classes. They will have Page appended to the name, so "main" will be a class named "PageMain", "edit_profile" will be "PageEditProfile" etc.:
- main
  - Offers login at top if not logged in.
  - Says please log in to use this site.
  - Login offered as XHR-enabled pop-out
- register
  - Very standard stuff, see new user action inputs for more info.
- register_success (eventually will be a verification email sent notification page)
  - Very simple sentence.
- profile
  - no arguments = self
  - member=[uid] (requires _**PRIVILEGE(S): canViewOthers canViewProfileFull**_)
- edit_profile
  - _**PRIVILEGE(S): canEditProfile**_
  - no arguments = self
  - member=[uid] (requires _**PRIVILEGE(S): canViewOthers canEditOthersProfiles canViewProfileFull canEditProfileFull**_)
- classes
  - no arguments = self, all teachers, current week
  - arguments: instructor=UID; weeks=1 (max: 8); weekoffset=0;
- edit_classes
  - _**PRIVILEGE(S): canEditClasses**_
  - no arguments = self, current week
  - arguments: instructor=[uid]; weeks=1 (max: 8); weekoffset=0;
  - instructor=[uid] (requires _**PRIVILEGE(S): canEditOthersClasses**_)
- confirm_appointment
  - _**PRIVILEGE(S): canBookAppointments canBookOthersAppointments**_
  - attendee (pays for transaction)
  - booked_teacher
  - start_date_time
  - end_date_time
- appointments
  - no arguments = self, current week
  - arguments: member=[uid]; weeks=1 (max: 8); weekoffset=0;
  - member=[uid] (requires _**PRIVILEGE(S): canViewOthers canViewOthersAppointments**_)
- confirm_appointment_cancel
  - _**PRIVILEGE(S): canCancelAppointmentsOutside14hours canCancelAppointmentsInside14hours canCancelOthersAppointments canEditPastAppointments**_
  - no "member" argument = self
  - required argument = appointment=[appointment_id]
  - member=[UID] (requires _**PRIVILEGE(S): canEditOthersAppointments**_)

# Page Puts:

### Action Put Navigation and their Key Variables
These will be handled via delegate-like interfaced classes. They will have Action appended to the name, so "log_in" will be a class named "ActionLogIn", "new_student" will be "ActionNewStudent" etc.:
- log_in --> Forwards to: main | JS XHR = noaction (on fail)
  - _**PRIVILEGE(S): canLogIn**_
  - login_id (must be valid email or phone number)
  - password_hash
- new_student --> Forwards to: register_success | new_student (on fail)
  - _**PRIVILEGE(S): (n/a)**_
  - login_id (must be unique + must be valid email or phone number)
  - password_hash
  - public_id (must be unique)
  - gender_identifier (optional - radio button - unselected/he/she)
  - study_goals (optional, multiline text field, limit 400 chars)
- new_admin + new_instructor --> Forwards to: register_success | new_admin/new_instructor (on fail)
  - _**PRIVILEGE(S): canAddUser**_
  - login_id (unique)
  - password_hash
  - public_id (unique)
  - gender_identifier (required)
- edit_profile --> Forwards to: profile | edit_profile (on fail)
  - _**PRIVILEGE(S): canEditProfile canEditOthersProfiles**_
  - essentially all changed fields
- edit_classes --> Forwards to: classes | edit_classes (on fail)
  - _**PRIVILEGE(S): canEditClasses canEditOthersClasses**_
  - essentially all changed fields
- confirm_appointment
  - _**PRIVILEGE(S): canBookAppointments canBookOthersAppointments**_
  - attendee (pays for transaction)
  - booked_teacher
  - start_date_time
  - end_date_time
- confirm_appointment_cancel
  - _**PRIVILEGE(S): canCancelAppointmentsOutside14hours canCancelAppointmentsInside14hours canCancelOthersAppointments canEditPastAppointments**_
  - appointment_id

### Handling PUT URLs
Put requests will be handled based off of what they are. Depending on the result of said action, a different page will then be redirected to. This is so as to ensure that the user's back button on their browser never uploads redundant data and additionally to make them not get that annoying warning pop-up prior potentially doing so.

# Access Control & Security

Lots of emphasis has been placed on permissions and privileges, and there's too many cases to list, but the gist of it has already been specified. A bigger question will be main threats and how to alleviate the issues.

The main issue is, I entirely plan on having internal UIDs visible publicly. That means if you have a student with a UID of 6 and another with a UID of 9 theoretically they could just manually see each others' user profiles by manually changing the URL until they come across one another. Even if privileges block certain data from appearing, they can at least know of each others' existence and then there's the question of static images.

### Personal images mustn't be static.

Plain and simple, any user uploaded images will need to be access-checked on every query and we might have to store the images in the database as blobs. If we do that, the process to retrieve them is basically: Declare receive image as data object (image will be stored as byte[] array), then transmit the image as direct data transfer after setting the header with the appropriate MIME info.

Because it is dynamic content, esp. if it's stored in the database, we mustn't use files above say, 80 kB. Another option would be to have an image server that is centralized between all the web servers and then correlate a hashed image link to the user's query, but that is more work and I want to keep things within the scope of our project.

### Input Validation and Sanitization on all user inputs!

This goes without saying, but I'm saying it again as a reminder.

### Static vs. Dynamic error handling in low security vs. high security settings

Static content is configured by the web.xml file in the WEB-INF folder. It has directory listings disabled. Directories will not be given indexes for the static folders, namely /images /scripts /css. Those related file types cannot be explicitly whitelisted so it's important to not put any additional files in those folders. The default of showing a 404 page behavior is ideal but ideally we ant to change the page from a Tomcat signature to spoof any other webserver to throw off hackers that may be ill-intentioned.

Doing this with dynamic pages would actually be a piece of cake, we'd just be showing a stored template instead of the default one, but ideally I should research how to change the default one so as to minimize actual programming details and leverage Tomcat's I'm sure highly optimize built-in code.

# Simplified design philosophy

This is getting into model territory, but the control must keep in mind what to avoid in its design so as to optimize database queries.

### Avoid dynamic tables - Teacher Reviews sample case

Try not to have too many arrays within data types. There will be the few, specified many-to-one relationships (namely teacher reviews). Those "manys" (the teacher reviews) will be stored in the same table for everyone so that implies the primary key will be unique to the data type with a UID to link back to the posting student. By having them be "anonymous" it's actually possible to never have to join tables too -- just ensure they're unique by having the UID unique for the column and if someone tries to double-post either give an error or overwrite the original posting (for now). Editing might be possible later down the line.

### Avoid arrays by letting users manage data in solitary fields:

CRM notes will generally speaking just be a single multiline text field where everyone commenting on the student/customer can edit and delete and add new information.