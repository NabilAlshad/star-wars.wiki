# QA/ Test Plan

## 1.1 Project Overview
This project is a web-based user interface built to explore characters from the Star Wars universe using data from the [SWAPI (Star Wars API)](https://swapi.tech/). It allows users to:

* View a paginated list of characters.

* Search characters by name.

* View detailed character information in a modal.

* Customize how many characters appear per page.

## 1.2 Objective
The objective of this test plan is to ensure that the UI is functional, user-friendly, and bug-free. It verifies the core functionalities including data rendering, character detail modal, pagination, items-per-page controls, and search.

## 2. Test Scope
### 2.1 In Scope
* Data fetching from SWAPI

* Display of character list

* Modal with detailed character info

* Search functionality by name

* Pagination (next/previous and direct page access)

* Items per page selection

* UI responsiveness and design adherence
### 2.2 Out of Scope
* Testing the backend SWAPI itself (assumed stable)

* API performance or rate limit testing

## 3. Test Strategy
* Manual Testing: For UI/UX validation, edge cases, and modal interactions.

* Automated Testing (Optional): For regression tests on search, pagination, and data rendering.

* Cross-Browser and Responsive Testing: To ensure functionality on major browsers and device types.

## 4. Test Environment
* Browsers: Chrome, Firefox, Safari, Edge

* Devices: Desktop, Tablet, Mobile

* Operating Systems: Windows, macOS, Android, iOS

* Tools: DevTools, Postman (for SWAPI validation), Jest/React Testing Library (if automated)

## 5. Test Scenarios & Test Cases
### 5.1 Data Fetching

| TC ID | Test Case                  | Steps                        | Expected Result                                 |
|-------|----------------------------|------------------------------|-------------------------------------------------|
| TC01  | Validate data fetch        | Load the UI                  | Character list should be rendered from SWAPI    |
| TC02  | Handle failed data fetch   | Simulate network/API failure | Show error message or fallback UI               |


### 5.2 Character List Display
| TC ID | Test Case                     | Steps           | Expected Result                                     |
|-------|-------------------------------|------------------|-----------------------------------------------------|
| TC03  | Characters are listed         | Load the UI      | Character names should appear in the list           |
| TC04  | Character card layout         | Inspect the list | Each card follows the UI design layout and spacing  |


### 5.3 Character Detail Modal
| TC ID | Test Case                        | Steps                          | Expected Result                                                    |
|-------|----------------------------------|--------------------------------|--------------------------------------------------------------------|
| TC05  | Open modal on character click    | Click on a character           | Modal opens with correct character details. |
| TC06  | Close modal functionality        | close button                   | Modal closes properly                                              |
| TC07  | Verify modal content accuracy    | Open modals for various names  | Each modal shows accurate data for the selected character          |


### 5.4 Search Functionality
| TC ID | Test Case                       | Steps                          | Expected Result                                               |
|-------|---------------------------------|--------------------------------|---------------------------------------------------------------|
| TC08  | Search for existing character   | Type e.g., "Luke"              | Only "Luke Skywalker" and matches are shown                   |
| TC09  | Search for non-existent name    | Type gibberish (e.g., "xyz123")| "No results found" message appears                            |
| TC10  | Case-insensitive search         | Search with mixed case input   | Matching results shown regardless of case                     |


### 5.5 Pagination
| TC ID | Test Case                         | Steps                              | Expected Result                                                  |
|-------|-----------------------------------|------------------------------------|------------------------------------------------------------------|
| TC11  | Next/Previous buttons             | Click pagination button next/previous            | New character list loads for next/previous page                 |
| TC12  | Direct page number click          | Click specific page number         | Correct page’s characters are shown                             |
| TC13  | Pagination after search           | Search and use pagination controls | Paginated results only reflect the search result subset         |


### 5.6 Items Per Page Functionality
| TC ID | Test Case                         | Steps                                     | Expected Result                                             |
|-------|-----------------------------------|-------------------------------------------|-------------------------------------------------------------|
| TC14  | Change items per page             | Select 12, 16,20,30,50 per page              | Character count per page updates accordingly                |
| TC15  | Items per page with pagination    | Change per-page count on a paginated view | Pagination resets or updates correctly                      |


### 5.7 UI and Responsiveness
| TC ID | Test Case               | Steps                         | Expected Result                                        |
|-------|-------------------------|-------------------------------|--------------------------------------------------------|
| TC16  | Responsive design       | Test on various screen sizes  | Layout adjusts without breaking                        |
| TC17  | UI consistency          | Review all screens/components | Font, spacing, color, and element alignment consistent |


### 5.8 Edge Cases
| TC ID | Test Case                        | Steps                                | Expected Result                                                |
|-------|----------------------------------|--------------------------------------|----------------------------------------------------------------|
| TC18  | Empty API result                 | Simulate no characters returned      | Display "No characters found" or empty state UI               |
| TC19  | Fast repeated pagination clicks  | Rapidly click pagination controls    | App stays responsive; no crashes, errors, or duplicate calls  |



## 6. Conclusion
This test plan ensures thorough testing of the Star Wars Character Explorer UI to validate functionality, user experience, and data accuracy. A successful test cycle will confirm that users can browse, search, and view character details reliably and efficiently.



