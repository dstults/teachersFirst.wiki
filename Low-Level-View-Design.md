# Key Pages:

### Services
  Lists services, this should be publicly visible and acts more like an advertisement:
* page=services
* page=services&id=11111111111
* page=services_month (if we have time)
* page=services_monthly&id=11111111111 (if we have time)
* page=edit_classes (teachers and admin access)
* page=edit_classes&id=1111111111 (admin access only)
* action=edit_classes&{updated fields} (put)
* page=confirm_class_cancel_success&transaction=1111111111

### Openings
  Lists openings filtered by dates, should show multiple teachers per day, eventually will feature multiple weeks, clicking on links lets make appointments:
* page=openings
* page=openings&id=11111111111
* page=openings_month (if we have time)
* page=openings_monthly&id=11111111111 (if we have time)

### Appointments
  List of appointments of current teacher/student. Should have option to show past vs future appointments, should show any current appointments at top of page as banner, should have option to delete, should tell all fields given by model. Will be in a list-table format:
* page=appointments
* page=confirm_appointment_cancel
* action=confirm_appointment_cancel&class=111111 (put)
* page=confirm_appointment (appointment confirmation)

### Calendar
  A calendar view for appointments. Should look like a calendar:
* page=calendar
* page=confirm_appointment_cancel
* action=confirm_appointment_cancel&class=111111 (put)

### Profile
  A page to show info, or for admin to edit student info. Displayed in a full-page grid, featuring a large picture on the left:
* page=profile&id=11111111111
* page=edit_profile
* page=edit_profile&id=11111111111 (admin access only) -action=update_profile&{updated fields} (put)

### Members
  An admin-visible-only page that aids admin in editing students information. Displayed in a list-table.

## Helper Pages:
Make Appointment: clearly displays earliest time for teacher in a given timespan, and latest time, lets student select length of appointment and specific start time;
Cancel Appointment: clearly displays debited credits and appointment information

## Registration page:
* page=register
* action=new_student&{created fields} (put)
* Registration Successful:
* page=register_success ("success" and link back to main page)

## Main Page:
* default: redirect to page=main
* page=main
* action=log_in&login_name=abcdefghi&password=**********
