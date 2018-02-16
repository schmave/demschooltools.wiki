## Overview ##
DemSchoolTools has two attendance tracking systems. "Attendance" (the original system) allows you to manually enter students' arrival and departure times and label days that a student was absent with absence reasons. "Custodia" (new as of Fall 2017) lets students and staff sign in and out using a web interface, so there is no manual entry of arrival and departure times. Arrival and departure times can be imported from Custodia into the Attendance system.

People from DemSchoolTools show up in Attendance or Custodia if they are tagged with a tag that has the setting "Include tag members in JC & Attendance". By default, this means that people tagged "Staff" or "Current Student" show up in the attendance systems. To change someone's name in the attendance systems, change it in the People section of DemSchoolTools.

# "Attendance" system

### Editing ###

To edit attendance data for a week, click in the text field in the Attendance navigation bar and select a day in the week that you would like to edit. The week (Monday-Friday) will be shown. Click "edit" next to the heading in order to edit. 

All current students and staff are shown at the bottom of the page. To record attendance data for them, click "Add them all". If you don't want to record attendance data for a person for this week, you can click the "X" next to their name and they will be removed.

The arrival and departure times should be entered in the format "HH:MM AM/PM", for example "8:21 AM". You can type that format in directly, or use a shortcut, which is to either just enter the hour, such as "8", or enter the time without the hour/minute separator and without the am/pm indicator, for example "317". When you press the Tab key (or click outside of the box) to leave the field and go to the next one, the time will get formatted properly ("8" will change to "8:00 AM"; "317" will change to "3:17 PM"). 

Once you get used to your numeric keypad and the handwriting of the students in your school, entering attendance data using the system described above can take as little as 5-10 seconds per student. If you don't have a numeric keypad, get one!

![](http://evanmallory.com/dst_docs/numpad.jpg)

![](http://www.bypeople.com/wp-content/uploads/2016/03/airbnb-flat-404-page.jpg)


### Absence codes ###

Your state may require you to count certain absences differently, such as ones where a doctor's note was given, or ones that the school excused. You can create custom codes that meet your needs by clicking on the "Absence codes" item in the attendance navigation menu. I like to create one-letter codes, for example "f" standing for "Family-excused absence". When you enter the code as someone's arrival time, the departure time box will be hidden and will be replaced by the color that you selected for that code. The different types of absences are reported separately on the attendance home page.

### Importing from Custodia ###

If your school uses Custodia to track attendance, you can import arrival and departure times from it. To do so, first follow the first two paragraphs of instructions in the "Editing" section above, and then click the "Import from Custodia" button at the top of the page. 

For any day that is currently empty, DemSchoolTools will retrieve the sign-in information from Custodia (if there is any) and fill in the blanks. Say you have already entered data for a student, like this:

![](http://evanmallory.com/dst_docs/attendance-pre-import.png)

In this case, Monday and Tuesday's sign-in and sign-out times for Schmavey Mallroy will not be modified by the import, but there if is a sign-in and sign-out time in Custodia for Schmavey for Wednesday, that will fill in the blanks for Wednesday. Importing from Custodia will not overwrite any data in the Attendance system.

If a person has signed in and out more than once on the same day, the import sign-in time will be their first sign-in for the day, and the imported sign-out will be their last sign-out of the day.

### Exporting data

If you want to use Excel or another spreadsheet program to analyze your attendance data, you can download one year's worth of attendance data by clicking the download link on the "Attendance Summary" page. The download contains multiple files with slightly different formats so that you can pick the one that works best for you.

# "Custodia" system

## Setup

To use Custodia, navigate to DemSchoolTools settings and check the box that says "Enable the Custodia tab". While you are there, enter a password that will be needed to log in to the student sign-in dashboard and click "Save Attendance settings". Make note of the case-sensitive username listed above the password entry field.

Then go to the Custodia tab, click on "Reports" in the navbar, and then the "New Period" button to create a period that covers the entire school year. Click on "Students" and verify that all of your currently active students and staff are visible.

When you set up a computer for students to use to sign in, you will not access Custodia through DemSchoolTools. Only admins will use Custodia through the tab within DemSchoolTools. For students, visit [https://custodia.demschooltools.com/](https://custodia.demschooltools.com) and log in with the username and password that you set on the DemSchoolTools settings page.

## Students ###

A person's name is set by DemSchoolTools. To add new people, use DemSchoolTools as described in the [[Overview|Attendance-tracking#overview]] section of this page. Some aspects of a person can be edited within Custodia, however:

* Whether or not the person is a teacher. Teachers' names are shown in bold on the front page.
* The person's start date--the date after which the Student's attendance is tracked
* The person's required minutes--how many minutes the student must accumulate in a day without the day counting as "short"

## Student Page ###

Clicking a Student's name will take you to their Student Page. 

From here you can see all the attendance for the Student for the current Period
and Class. Clicking a date on the calendar will allow you to Override, Excuse,
and Delete attendance records for that day. Only days where a Student has
already Signed In are allowed to be modified to prevent accidental modification
of days like weekends or holidays.

## Reports ###

The Reports page allows you to see Students in a Class filtered by a date range.
The date range is called a Period. Each Period is saved after creation, and can
be selected again from the drop down menu on the Reports page.

Periods do no affect the student's attendance or the Sign-In Page, only the date
range shown on the Reports page.

## Types of days

A Student's attendance can be granted in several ways:

### School Days

School Days are only counted on any day that a Student in the Active Class has
Signed In. This prevents the need to define a complicated holiday calendar and
concepts like snow days and holidays. If no Student Signs In, the day isn't a
"School Day".

### Attended 

By default, a Student must Sign In and Sign Out with a range of 300 to 330
minutes a day. This is useful for schools where the Student can come and go
throughout the day.

### Unexcused

A Student who does not Sign In for a School Day is marked as "Unexcused" for the
day.

### Short

A Student who does not Sign Out or Signs Out early is marked "Short" for the
day.

This is useful for the administrator who wishes to see which Students are
leaving early and not meeting the state requirement for hours in school.

### Excused Absence

Clicking "Excuse" on a Student Page for a day will grant them an "Excused
Absence".

This is used to track how many times the parent has called out the Student for
an excused absence.

### Overrides

A Student who did attend for the day but forgot to Sign In or Out can be granted
an override (and valid) attendance by clicking "Override" on their Student Page
for the correct day. The count of this will be shown in the "Gave Attendance"
column and added to the "Attended" column. 

This is tracked separately so the administrator can see who might need training
on how to correctly use the Sign-In Page.

### Absent 

A Student who is known to be "not coming in" can be marked Absent, so other
students can see their friend isn't in today. Just click the Student's name, and
then click "Absent". This only affects what column they are shown in on the
Sign-In Page, and doesn't affect their attendance. If the Student does not come
in, they will show "Unexcused" like normal, and if they do come in then the
Absent flag is removed.
