_(This repository is a demo project for students in CSD 297 at Lake Washington Tech.)_

# School and Gym Customer Resources Management (CRM) System and Client Front-End
An MVC servlet that provides an interface for schools or gyms to host teachers, instructors and coaches, as well as manage student members and allow them to sign up for classes

### So, what is it?
Let's say you're a gym.
Or let's say you're a school.
Or let's say you're just a stay-at-home parent trying to part-time tutor but have trouble keeping track of everybody and their classes.

We've got you covered! For the low low price of free you can have your very own all-in-one, custom-built Customer Resources Manager (CRM) system that allows you to easily manage ever-increasing scales of student members and teachers or coaches, and what's the catch? There is none. It works well, it's super easy to use, and the feedback from all our clients is that they are absolutely enchanted by it.

# Student Convenience
- Students will have easy access to view and update their own account information
- Students can see what appointments they've already attended and easily obtain any feedback from them
- Students can easily charge money to their account and schedule classes to have with coaches/teachers
- Students will get timely reminders of upcoming appointments

# Member Management
- Admin staff have all the necessary tools to easily contact student members by multiple means
- Sales can easily track customer relations and keep track of promises and customized requests
- Coaches/teachers can share notes on students as well as provide per-class individualized feedback
- Schools and gyms can view macro-level statistics and trends on student member participation in courses

# Instructor Centric Design
- Teachers can add and remove classes cleanly and efficiently
- Members and staff can easily view what time what classes are available
- Teachers can easily modify their own profiles and course descriptions
- Schools can easily view macro-level statistics on teacher student attendance ratings and other performance indices

# Safe and Effective Administration
- Various staff can be authorized to assist in course creation and deletion
- All user are fully customizable
- Certain users can be prevented from modifying past records
- All records can be outputted into easily-parsed formats such as CSV or JSON

## High-Level Architecture (Preliminary)

- The system will follow the Model-View-Controller (MVC) architectural design pattern.
- The system will run on cloud-based resources in the Amazon Web Services (AWS) cloud.
- The system will use MySQL as its back-end database technology.
- The system will use a Java-based servlet running on Apache Tomcat as its "Controller" layer.

## High-Level Release Roadmap (Preliminary)

- v0.1 - a "proof of concept" release with very basic functionality.  Memory DAO used.
- v0.5 - the first release with all pages and navigation links
- v0.6 - the first release with secure login capabilities
- v0.7 - the first database-enabled release.  SQL DAO used.
- v0.8 - includes all administration functions and features
- v0.9 - the first production-ready release
- v1.0 - the first professional-looking release with advertising
