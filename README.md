Booking.com Mobile App – Manual Testing Project

--Project Overview--
This repository contains the manual testing work carried out on the **Booking.com mobile application**.
The goal of the project was to evaluate major user workflows, identify functional issues, and validate the app’s usability and responsiveness on mobile devices.

--Modules Covered--
*Authentication & User Account
*Search & Filters
*Hotel Details Page
*Booking Flow
*Payments
*Usability & Mobile Responsiveness

--Test Execution Summary--
*Total Test Cases Designed: 50
*Test Cases Executed: 50
*Passed: 32
*Failed: 18
*Defects Logged: 18

--Defect Severity Breakdown--
Critical | 4     
High     | 3     
Medium   | 8     
Low      | 3     

--Key Defects Identified--
Some of the important issues found during testing:

* App allowed invalid date ranges during hotel search.
* Booking confirmation email was not triggered after successful booking.
* Expired credit card information was accepted during payment.
* Search filters were not applied correctly.
* UI overlap observed in filter panel on smaller mobile screens.
* Refund was not processed after cancellation.

--Tools & Technologies Used--
* Excel – Test scenarios, test cases, and defect reports
* Postman – API validation and response checks
* SQL – Backend data verification for booking and payment workflows
* VS Code + GitHub – Documentation and version control

--Conclusion--
Manual testing of the Booking.com mobile workflows exposed 18 functional and usability defects, including several critical and high-severity issues.
All test cases were executed with supporting evidence such as SQL query outputs and Postman responses. Documentation and reports have been uploaded to this repository for review.

