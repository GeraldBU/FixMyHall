## 1. Product Overview*
Fix My Hall is a web platform for Babcock University students and staff to book school halls for events, and report problems in a hall — such as broken doors, chairs or lights — so maintenance can fix them quickly.

Instead of going to Student Affairs to request a hall or report a fault, users can do everything in one place.

## 2. Problem Statement*
Reporting any problem with the room is very stressful. Students have to go down to the reception to file a complaint in the lodge book, they have to move from office to office, and sometimes two groups clash. Also, when something breaks in a hall, it takes weeks to fix because it is not reported properly and no one follows up.

## 3. Business Objectives*
- Reduce confusion on how to go about it
- Decrease stress of filing complaint 
- Make hall faults get fixed faster
- Help the school manage halls better and keep records of usage

## 4. Target Users*
- *Students:* To book a hall for events and report faults
- *Staff:* To easily get notified about a fault
- *Hall Admin:* To approve bookings and manage halls
- *Maintenance Team:* To view and fix reported faults

## 5. Research - Interviews
I asked a few people these questions: What was the last fault you had in your hostel? How did you report it? How long did it take to get fixed? What happened while you were waiting? What was the most annoying part of reporting it? If there was an app to report it, what would you want it to do?

Their responses were:

Person 1 - Abatan Fehintola, Saphire hall K14 
Her fault was no water and leaking tap. She told the porter and wrote it in the complaint book. It took about 4 days.

Person 2 - Osobe Temiloluwa, Samuel Akande SF01. 
His fault was leaking tap. He did not report it at all because he didn't know who to tell. Till now it has not been fixed. He said the app should let you take photo and write what the problem is.

Person 3 - Oshoke Emmanuel, Samuel Akande SF11.
His fault was broken wall socket that stopped supplying power, and leaking bathroom tap. He walked down to porter's lodge and they wrote it in a physical logbook. It took about 4 days to fix. While waiting he had to go to extension cord to charge his phone and put bucket under tap to stop floor from flooding. What annoyed him most was having to go back repeatedly to follow up because there was no way to know if message had been passed to maintenance or when they were coming. He said the app should let students upload photo and show live status - Submitted - Assigned - In Progress - Fixed, send notification when technician is on the way, and let students rate or confirm repair before the matter is closed.

## 6. Proposed Solution
So the idea is to make a small web app. A student can open, pick their hostel and room, say what is broken, add a picture if they want, and submit. The manager will see it on their own page and change the status from submitted to in progress to fixed. The student can just check and see what is happening.

## 7. MVP
For now we are only doing the basics:
- Login / Signup
- Report fault with picture
- See my reports and their status
- Manager can see all reports and update status

We are not doing chat, payment, or anything extra for now. Just the main thing.

## 8. User Stories
- Student reports a fault from his room without going to the lodge.
- Student checks back to see if it has been fixed or is still pending.
- Manager opens the dashboard and sees all the new faults.
- Manager assigns it, marks it as in progress.
- Worker sees what he has to fix and marks it done.

## 9. Success Metrics
We will know it is working if:
- People actually use it to report instead of going to the lodge.
- Reporting takes less than 2 minutes.
- Most faults get fixed within 2 days.
- At least some students in the hostel try it in the first week.

## 10. Risks
- If it is too complicated, nobody will use it. So it will be very simple since nobody likes hard or lengthy things.
- If managers don't open it, reports will pile up. We need to remind them.
- Network is not always strong, so it should not be heavy.
- Some people might send fake reports for fun. Login should help reduce that.

## 11. Functional Requirements*
- Users must be able to sign up and log in
- Users must be able to view a list of halls and their capacity
- Users must be able to check hall availability by date and time
- Users must be able to report a fault in a hall with a picture and description
- Maintenance must be able to update fault status to "In Progress" or "Fixed"
- Users must be able to see the status of their booking and fault report

## 12. Non-Functional Requirements*
- Page must load in under 3 seconds
- Must work on phone and laptop
- Must be secure — only logged-in users can book
- Must be easy to use without a tutorial

## 13. Scope and Priorities*

*In MVP (Must Have):*
- Sign up / Login
- View halls
- Book hall
- Report fault
- Update fault status

*Out of MVP (Later):*
- Payment for hall booking
- Chat between user and maintenance
- Push notifications / SMS reminders
- Hall rating and reviews

## 14. Acceptance Criteria*
- A student can check hall availability 
- Another student cannot book the same hall for the same time — the system blocks it
- A student can report a fault and admin / maintenance can see it
- Maintenance can mark a fault as "Fixed" and the student sees the update

## 15. Assumptions and Open Questions*
- *Assumption:* Students will report faults with the correct hall name and picture
- *Open Question:* How long before you are attended to?
- *Open Question:* Who is in charge of maintenance — school Works or an external company?

---

This is ready to submit as your PRD. Do you want me to also make a short version for your presentation, or keep it like this?
