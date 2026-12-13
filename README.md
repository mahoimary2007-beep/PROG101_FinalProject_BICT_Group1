# STUDENT REGISTRATION PROCESS SYSTEM

## Introduction
The Student Registration Process System is a proposed software design aimed at making student registration more organized. It provides a structured method of collecting, checking and confirming student information.
This project focuses on system design and programming logic rather than developing a fully working application.

## Aim of the Project
To design a simple and organized Student Registration Process System that makes it easier to collect, check and confirm student registration information.

## Objectives
- Identify problems associated with manual student registration.
- Design an organized registration process.
- Collect students' personal and academic information.
- Check for missing or incomplete information.
- Display registration summaries and confirmation results.

##Main Features
- Student information collection.
- Information validation.
- Missing information feedback.
- Registration summary.
- Registration confirmation.
- Option to register another student.

## System Design
The project uses the following programming and problem-solving concepts:
- Computational Thinking
- Requirements Analysis
- Functional Module Design
- Input-Processing-Output (IPO)
- Algorithm Design
- Pseudocode
- Flowchart Development

##Scope and Limitations
The system collects student names, Student IDs, phone numbers, email addresses and selected programmes.
Limitations:
- Handles one student's registration at a time.
- Does not verify student identities.
- Does not process registration fees.
- Does not check programme eligibility.
- Does not connect to an existing school database.

## Algorithm Design Of The Student Registration Process Design
- Pseudocode
START
 DECLARE studentName, studentID, phoneNumber as STRING
 DECLARE emailAddress, selectedProgramme as STRING
 DECLARE confirmation, continueRegistration as STRING
 DISPLAY "WELCOME TO THE STUDENT REGISTRATION PROCESS SYSTEM"
 SET continueRegistration = "Yes"

 WHILE continueRegistration = "Yes"
  DISPLAY”Enter studentName”
  INPUT studentName
  DISPLAY”Enter studentID”
  INPUT studentID
  DISPLAY”Enter phoneNumber”
  INPUT “phoneNumber”
  DISPLAY”Enter Student emailAddress”
  INPUT” emailAddress”
  DISPLAY”Enter the selectedProgramme”
  INPUT “selectedProgramme”

 WHILE studentName = "" OR studentID = "" OR phoneNumber = "" OR
emailAddress = "" OR selectedProgramme = ""
  DISPLAY "Please complete all required details."
 
  DISPLAY”Enter studentName”
  INPUT studentName
  DISPLAY”Enter studentID”
  INPUT “studentID”
  DISPLAY”Enter phoneNumber”
  INPUT “phoneNumber”
  DISPLAY”Enter Student emailAddress”
  INPUT “emailAddress”
  DISPLAY”Enter the selectedProgramme”
  INPUT “selectedProgramme”
 ENDWHILE

 DISPLAY "Registration Summary"
 DISPLAY “Student Name: “ & studentName
 DISPLAY “Student ID: “ & studentID
 DISPLAY “Phone Number: “ & phoneNumber
 DISPLAY “Email Address: “ & emailAddress
 DISPLAY “Selected Programme: “ & selectedProgramme

 DISPLAY "Confirm registration? (Yes/No)"
 INPUT confirmation

 IF confirmation = "Yes" THEN
  DISPLAY "Registration Successful"
 ELSE
  DISPLAY "Registration not confirmed."
 ENDIF

 DISPLAY "Would You Like To Register another student? (Yes/No)"
  INPUT continueRegistration

 ENDWHILE
 DISPLAY "Registration Process Completed."
 DISPLAY ”THANK YOU FOR USING THE STUDENT REGISTRATION PROCESS SYSTEM”
END

- Flowchart Images
<img width="822" height="939" alt="WhatsApp Image 2026-11-23 at 04 49 51" src="https://github.com/user-attachments/assets/c979ab46-f3ab-4902-a91c-1a7eeb024895" />

<img width="968" height="766" alt="WhatsApp Image 2026-11-23 at 04 49 51 (1)" src="https://github.com/user-attachments/assets/ba94fcc1-016a-4d16-b384-7655ec58bc72" />

<img width="1194" height="994" alt="WhatsApp Image 2026-11-23 at 04 49 52 (1)" src="https://github.com/user-attachments/assets/73b11038-bbb0-44e1-98a9-ccd97bf0da18" />

<img width="960" height="1280" alt="WhatsApp Image 2026-11-23 at 04 49 52 (2)" src="https://github.com/user-attachments/assets/9571346d-35f0-49c5-9322-c12fc11ce7f4" />

<img width="1280" height="1081" alt="WhatsApp Image 2026-11-23 at 04 49 53 (1)" src="https://github.com/user-attachments/assets/cb40c807-4cfc-4243-8d91-2ebd41931062" />

<img width="1280" height="1052" alt="WhatsApp Image 2026-11-23 at 04 49 53 (2)" src="https://github.com/user-attachments/assets/93ce4947-224e-498a-a0ea-0ee1cdcf621b" />

<img width="1216" height="1046" alt="WhatsApp Image 2026-11-23 at 04 49 53 (3)" src="https://github.com/user-attachments/assets/9f10766c-19c2-41fe-9890-4cfb9b4d1588" />

## Expected Outcome
The project demonstrates how a structured registration process can reduce incomplete information, minimize errors and make student registration more organized.

## Conclusion
The project provides a logical foundation for a proposed student registration solution and demonstrates how computational thinking and programming concepts can be applied to real-life problems.

## Project Contributors
- Mary R.M. Mahoi
- Alhassan M. Kamara
- Lamin S. Mansaray
- Osman M. Bangura
