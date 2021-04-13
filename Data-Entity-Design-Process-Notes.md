#### Notes from the process that determined what the Data Entities would be:

### Nouns from the High-Level Project Description:
- Members
- Openings (Class availabilities)
- Appointments
- Reviews
- Transaction Log Items

### Implied Nouns
- Students/Instructors/Admin, login credentials, personal info
- Scoped openings, finite openings, typed openings, group openings, appointment creation
- Date, start time, end time, credits spent, participants (student and instructor)
- Date_time, reviewer, reviewee, score, text
- date_time, actor_uid, subject_uid, object_uid, log_text 
- Unit tests

----

## Nouns that need tracking:
- User ticket in cookie. Cookie must be checked for validity.
- If multiple servers, session data will need to be refresh IAW user cookie.

----

## Attributes
We expect these to change a lot. The initial planned attributes can be found in here:
- https://github.com/lwtech-csd297-w21/mercer/wiki/High-Level-Controller-Design
- https://github.com/lwtech-csd297-w21/mercer/wiki/High-Level-Model-Design
- https://github.com/lwtech-csd297-w21/mercer/wiki/Low-Level-Controller-Design
- https://github.com/lwtech-csd297-w21/mercer/wiki/Low-Level-Model-Design
- https://github.com/lwtech-csd297-w21/mercer/wiki/High-Level-View-Design
- https://github.com/lwtech-csd297-w21/mercer/wiki/Low-Level-View-Design
