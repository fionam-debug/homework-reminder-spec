# Homework Reminder: one-page spec

## Problem
Students miss homework deadlines because they are announced in five different places.

## Users
Secondary school students in one class, and their teacher.

## User stories
- As a student, I want to see all my homework in one list so that I do not miss a deadline.
- As a student, I want a reminder the day before a deadline so that I have time to finish.
- As a teacher, I want to add homework in one place so that every student sees the same information.

## In scope
- One list of homework, sorted by deadline
- Teacher can add, edit and delete homework
- One reminder the day before each deadline

## Out of scope, for later
- Submitting homework through the app
- Grades
- Chat between students

## Requirements
- A teacher can add a homework task in under one minute without help.
- The list loads on a slow mobile connection.
- A reminder arrives by 18:00 the day before the deadline.

## How we will know it works
- Fewer missed deadlines after four weeks.
- Most students open the list at least twice a week.

## Release notes

### Version 1.0
- Shows all homework in one list, earliest deadline first.
- Live at https://fionam-debug.github.io/homework-reminder-spec/

### Version 1.1
- Fixed: the list now always shows the earliest deadline first, even when new homework is added at the end (closes #1).
