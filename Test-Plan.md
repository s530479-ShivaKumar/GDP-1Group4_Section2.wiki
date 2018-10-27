# Test Plan

## Costume design management

## Last updated: 10/26/2018

----

### Introduction

The main purpose of this document is to describe about how we are going to test our project. We are going to test and make sure that we can deliver our project error free and can run on any environment. We need to develop an plan on how we can test UI by using selenium.  

### References

* [Project Charter](https://github.com/s530479-ShivaKumar/GDP-1Group4_Section2/wiki/Project-Charter) 
* [Problem Statement](https://github.com/s530479-ShivaKumar/GDP-1Group4_Section2/wiki/Problem-Statement)
* [Functional Requirement List](https://github.com/s530479-ShivaKumar/GDP-1Group4_Section2/wiki/Functional-requirements-list)

### Features

#### To be tested


| Feature description | List of functional requirements | 
| ------------------- | ------------------------------- |
| Login | FR 1, 2, 3, 4 |  
| Sending email | FR 7 |
| Designer pull list | FR 5, 6 |
| Create show | FR 8 |
| Storing measurements and date | FR 9, 10, 13 |
| Shop pull list | FR 19, 11 |
| Provide a form for rental  | FR 17 |
| Find option | FR 14, 15, 16 |
| Sort option | FR 20 |

#### Not to be tested


| Feature description | List of functional requirements | Rationale |
| ------------------- | ------------------------------- | --------- |
| Provide a pop up for particular measurements | FR 12 | Cannot be automatically verified; requires user verification |
| Provide a page for list of items rented | FR 18 | Cannot be automatically verified; requires user verification |
| Print a page for renters | FR 21 | Cannot be automatically verified; requires user verification |

### Approach

#### Tools

* Mocha
* Selenium

#### Methods

* Unit testing (Mocha)
* UI testing (Selenium)
* Acceptance testing (User)

### Test Deliverables

#### Login

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 1      | System accepts the login credentials register | Unit | | |
| FR 2      | System SHALL accept the login credentials of employees | Unit | | |
| FR 3      | System SHALL accept the login credentials of designer | Unit | | |
| FR 4      | System SHALL authenticate the login credentials  | Unit | | |
| FR 4      | System SHALL authenticate the login credentials  | UI | | |

#### Sending email 

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 7      | Send the basic information form to performers | UI (selenium) | | |

#### Designer pull list

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 5      | Provide a list of performers on logging in | UI (selenium) | | |
| FR 6      | Collect basic information form | UI (selenium) | | |
| FR 6      | Collect basic information form | Unit | | |


#### Create show

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 8      | Create a show by an designer | Unit | | |
| FR 8      | Create a show by an designer | UI (selenium) | | |

#### Storing measurements and date 

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 9      | System provides a form or page to store the measurements of a performer by an employee | Unit | | |
| FR 9      | System provides a form or page to store the measurements of a performer by an employee | UI (selenium) | | |
| FR 10     | System stores the date of measurements taken | Unit | | |
| FR 10     | System stores the date of measurements taken | UI (selenium) | | |
| FR 13     | Provide an option to edit  measurements of a performer  | Unit | | |
| FR 13     | Provide an option to edit  measurements of a performer  | UI (selenium) | | |

#### Shop pull list

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 11      | System stores the due date for an item to be delivered before the play | Unit | | |
| FR 11      | System stores the due date for an item to be delivered before the play | UI (selenium) | | |
| FR 19      | Provide a checklist of designed costumes in shop pull list | Unit | | |
| FR 19      | Provide a checklist of designed costumes in shop pull list | UI (selenium) | | |

#### Provide rental form 

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 17      | Provide a form or page to maintain the costumes rented | Unit | | |
| FR 17      | Provide a form or page to maintain the costumes rented | UI (selenium) | | |

#### Find option

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 14      | Provide a list of performers performing on a particular day by selecting date | UI (selenium) | | |
| FR 15      | Provide a performers details by selecting performer name | UI (selenium) | | |
| FR 16      | Provide a list of performers by selecting show | UI (selenium) | | |

#### Sort option

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 20      |  Provide sort option (performers, date, shows, assigned employee) | UI (selenium) | | |