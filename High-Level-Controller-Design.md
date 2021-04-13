This page focuses on the URLs that will be used by the program as well as security information that is tracked throughout. If a page requested that does not exist, it will be responded to with a 404 error. If the user attempts to perform an action outside their privileges, they will be met with a 403 error. Certain administrative/health pages that do exist but are also outside the mission-critical privileges will be met with 404 errors.

# Tracking
Initially, most every function will require the user to be logged in save the registration.
Eventually certain pages will be displayable and customized reports can be prepared that don't require login.

### Cookies & Sessions:
Sessions will not be shared between highly availabile (HA) devices, all users will be tracked via a cookie.
- The cookie will store the user's ticket ID
- For security, no internal identifiers will ever be shared
- For convenience, all users will have external identifiers that can be selectively shared
- All data will be pushed and pulled straight to and from the database to prevent any data desyncs between servers

# Privileges:
Privileges will be followed by their default, associated group(s)

### Everyone:
- canLogin (everyone)
- canEditProfile (everyone)
- canCancelAppointmentsOutside24Hrs (everyone)
### Members:
- canSignUpForClasses (members)
### Instructors:
- canHostClasses (instructors)
### Admins:
- canEditOthersProfiles (admins)
- canScheduleOthersAppointments (admins)
- canSignUpOthersForAppointments (admins)
- canCancelAppointmentsInside24Hrs (admins)
- canViewHealth (admins)
### Disabled for everyone by default*:
- canEditChargedCredits
- canModifyPastAppointments

(*) like all privileges, can be enabled on an individual basis

#### Naturally, invalid actions will be met with 403 errors.

# Valid URLs

### Internal URL Format:
- //[domain]/?page=<page_name>&meta=...
- //[domain]/?action=<action_name>&var1=...&var2=...

#### External Notations (for page/get requests -- this will be what the user actually sees):
- //[domain]/<page_name>?meta=...

## Valid URL commands:
#### Main Page:
- default: redirect to page=main
- page=main
- action=log_in&login_name=abcdefghi&password=**********

#### Registration:
- page=register
- action=new_student&{created fields} (put)

#### Registration Successful:
- page=register_success ("success" and link back to main page)

#### View Profile Page:
- page=profile&id=11111111111

#### Edit Profile Page:
- page=edit_profile
- page=edit_profile&id=11111111111 (admin access only)
 -action=update_profile&{updated fields} (put)

#### Class view page (default shows one week):
- page=classes
- page=classes&id=11111111111
- page=classes_month (if we have time)
- page=classes_monthly&id=11111111111 (if we have time)

#### Class edit page (default shows one week):
- page=edit_classes (teachers and admin access)
- page=edit_classes&id=1111111111 (admin access only)
- action=edit_classes&{updated fields} (put)

#### Appointment create confirmation (needs its own dedicated page because involves transacting credits):
- page=confirm_appointment
- action=confirm_appointment&class=11111 (put)

#### View Appointments:
- page=appointments

#### Appointment Cancel Confirm (needs its own dedicated page because involves transacting credits):
- page=confirm_appointment_cancel
- action=confirm_appointment_cancel&class=111111 (put)

#### Class Cancel Success:
- page=confirm_class_cancel_success&transaction=1111111111

## Special pages: These display 404 errors if the user does not have access
- //[domain]/admin Defaults to the health page below
- //[domain]/admin?page=health Displays a report of the current server's health, to include RAM and CPU usage.
