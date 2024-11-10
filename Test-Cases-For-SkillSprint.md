# Test Cases for SkillSprint : Learning Management System

This page provides detailed test cases for the SkillSprint - LMS Portal, covering key functionalities including user registration, login, course filtering, enrollment, and instructor features. These test cases ensure the proper functioning of all core features and help maintain a robust application.

***
# Test Case 1: User Registration
##  Test Case ID: TC-SkillSprint-01
###  Verify that a new user can register successfully.
### Prerequisites if any:

* Project opened in VS Code.
* Client and server are set up correctly and ready to run.
### Test Steps

* Open VS Code.
* Open the terminal and split it into two sections.
* On one side of the terminal, navigate to the client folder: cd client.
* On the other side of the terminal, navigate to the server folder: cd server.
* Run the React application by executing npm run dev in the client terminal.
* Run the server by executing npm run dev in the server terminal.
* Confirm both client and server are running. The application should display the login page if not authenticated.
* Navigate to the "Register" tab on the login page.
* Fill in the required information for registration (username, password, etc.).
* Click the "Register" button.

### Expected/Intended Results :

* User is redirected to the login page after successful registration.
* A confirmation message (e.g., "Registration successful") is displayed, if applicable.

### Actual Results :

* User is redirected to the login page after successful registration.
* A confirmation message (e.g., "Registration successful") is displayed.

### Test Case:

Passed


# Test Case 2: User Registration
##  Test Case ID: TC-SkillSprint-02
###  Verify that a user can log in successfully and access the student page.
### Prerequisites if any:

*  User is registered in the system with a valid email and password.
*  Client and server are running.
### Test Steps

1. Open the application and navigate to the login page.
2. Enter the registered email and password.
3. Click the "Login" button.

### Expected/Intended Results :

1. User is authenticated and logged in.
2. User is assigned the role of "student" by default.
3. User is redirected to the student page.
4. The student page displays a list of available courses.
5. The user can use filtering options to sort or search through courses based on preferences.

### Actual Results :

1. User is authenticated and logged in.
2. User is assigned the role of "student" by default.
3. User is redirected to the student page.
4. The student page displays a list of available courses.
5. The user can use filtering options to sort or search through courses based on preferences.

### Test Case:

Passed

# Test Case 3: Course Filtering and Enrollment
##  Test Case ID: TC-SkillSprint-03
###  Verify that a student can filter available courses and enroll in a selected course successfully.
### Prerequisites if any:

1. User Status: User is registered and logged in as a "student."
2. Environment: Both client and server applications are running.
3. Data Setup:
4. Multiple courses are available in the system with varying categories, difficulty levels, and other relevant attributes.
5. The student has not already enrolled in the course they intend to enroll in.

### Test Steps

1. On the student page, locate the course filtering options.
2. Use filters to narrow down courses by category, level, instructor, or other available criteria.
3. Review the filtered list to ensure it matches the selected criteria.
4. Select a specific course from the filtered list by clicking on it.

### Expected/Intended Results :

Student remains on the course details page, ready for enrollment.

### Actual Results :

Student remains on the course details page, ready for enrollment.

### Test Case:

Passed

# Test Case 4: Course Enrollment with PayPal Payment
##  Test Case ID: TC-SkillSprint-04
###  Verify that a student can enroll in a course by completing a payment via PayPal.
### Prerequisites if any:

1. User is logged in as a "student" and has selected a specific course to enroll in.
2. PayPal payment gateway integration is active and configured.

### Test Steps

1. On the course details page, click the "Enroll" button.
2. Verify that the payment process initiates and displays the course fee.
3. Select "Pay with PayPal" as the payment method.
4. Complete the payment by following the PayPal login and transaction steps.
5. Confirm that the payment is successful.

### Expected/Intended Results :

1. User is redirected back to the application after completing payment.
2. Enrollment confirmation message is displayed, confirming that the student is now enrolled in the course.
3. The course content is unlocked and accessible for the student.

### Actual Results :

1. User is redirected back to the application after completing payment.
2. Enrollment confirmation message is displayed, confirming that the student is now enrolled in the course.
3. The course content is unlocked and accessible for the student.

### Test Case:

Passed

# Test Case 5:  Instructor Course Creation
##  Test Case ID: TC-SkillSprint-05
###  Verify that an instructor can create a new course from the dashboard.
### Prerequisites if any:

1. User is logged in with the "instructor" role.
2. Instructor has access to their dashboard.

### Test Steps

1. On the instructor dashboard, locate and click the "New Course" button.
2. Verify that a course creation form appears with fields for course title, description, category, pricing, and other relevant details.
3. Fill in the required fields for the new course.
4. Click the "Create" button to submit the course.

### Expected/Intended Results :

1. The new course is saved and added to the instructor’s list of courses.
2. The course appears on the student course list.

### Actual Results :

1. The new course is saved and added to the instructor’s list of courses.
2. The course appears on the student course list.

### Test Case:

Passed

# Test Case 6:  Instructor Course Setup and Content Upload
##  Test Case ID: TC-SkillSprint-06
###  Verify that an instructor can complete course setup by uploading an image, adding lectures, and filling out course details.
### Prerequisites if any:

1. User is logged in with the "instructor" role.
2. Instructor has an existing course or has created a new course.

### Test Steps

**A. Upload Course Image**

1. Navigate to the "Course Settings" section on the instructor dashboard.
2. Click on the "Upload Image" option and select an image file.
3. Verify that the course image uploads successfully and displays in the course preview.

**B. Upload Lectures**

1. Go to the "Course Curriculum" page.
2. Choose the option to upload a single lecture or bulk upload multiple lectures.
3. For single upload: Click "Add Lecture," select a file, and upload.
4. For bulk upload: Click "Bulk Upload," select multiple lecture files, and upload all at once.
5. Confirm that all uploaded lectures appear in the course curriculum with appropriate file names and order.

**C. Fill Course Details**

1. Go to the "Course Landing Page" section.
2. Enter all required course details, including course description, objectives, prerequisites, and any additional information.
3. Click "Save" or "Publish" to update the course landing page.

### Expected/Intended Results :

1. The course image is successfully uploaded and visible in the course preview.
2. All lectures appear in the course curriculum, either as individual uploads or in bulk.
3. The course landing page displays complete and accurate course information.

### Actual Results :

1. The course image is successfully uploaded and visible in the course preview.
2. All lectures appear in the course curriculum, either as individual uploads or in bulk.
3. The course landing page displays complete and accurate course information.

### Test Case:

Passed

# Test Case 7:  Instructor Video/Image Upload, View, and Manage
##  Test Case ID: TC-SkillSprint-07
###  Verify that an instructor can upload videos/images, view them, and manage (delete or replace) them.
### Prerequisites if any:

1. User is logged in with the "instructor" role.
2. Cloudinary integration is active for storing videos and images.
3. Instructor has access to the course they are managing.

### Test Steps

**A. Upload Video/Image**

1. Navigate to the "Course Curriculum" page on the instructor dashboard.
2. Click the option to upload a video or image.
3. Select a video/image file and upload it.
4. Confirm that the file is successfully uploaded to Cloudinary and a link is generated to access it.

**B. View and Play Uploaded Video**

1. After the upload is complete, navigate to the uploaded video section on the course curriculum page.
2. Click on the video to play it and verify that it plays correctly.
3. Ensure that the video is fetched from the Cloudinary link and plays without issue.

**C. Manage Uploaded Video/Image (Delete/Replace)**

1. Click the "Delete" button next to the uploaded video or image.
2. Confirm that the video/image is successfully deleted and removed from both the course curriculum and Cloudinary storage.
3. Alternatively, click the "Replace" button next to the uploaded file.
4. Select a new video/image to replace the existing one and verify that it uploads correctly, with the link updated to the new file from Cloudinary.

### Expected/Intended Results :

1. Videos/images are uploaded successfully to Cloudinary, with access links displayed.
2. The uploaded video plays correctly from Cloudinary.
3. The instructor is able to delete or replace videos/images, and these changes are reflected both on the course curriculum page and in Cloudinary storage.

### Actual Results :

1. Videos/images are uploaded successfully to Cloudinary, with access links displayed.
2. The uploaded video plays correctly from Cloudinary.
3. The instructor is able to delete or replace videos/images, and these changes are reflected both on the course curriculum page and in Cloudinary storage.

### Test Case:

Passed

# Test Case 8:  Instructor Check Enrollments and Earnings
##  Test Case ID: TC-SkillSprint-08
###  Verify that an instructor can view student enrollments and earnings for their courses.
### Prerequisites if any:

1. User is logged in with the "instructor" role. 2. The instructor has at least one course with enrolled students.

### Test Steps

1. Navigate to the instructor dashboard.
2. Locate and select a specific course from the list of courses.
3. Check for a section displaying the number of students who have enrolled in the course.
4. Verify that the number of students is accurate and matches the enrollments in the system.
5. Locate the section displaying the total earnings from the course.
6. Confirm that the earnings are correctly calculated based on the number of enrollments and the course fee.

### Expected/Intended Results :

1. The instructor can view the accurate number of students enrolled in each of their courses.
2. The earnings from each course are correctly displayed, showing the total amount earned up to that point.

### Actual Results :

1. The instructor can view the accurate number of students enrolled in each of their courses.
2. The earnings from each course are correctly displayed, showing the total amount earned up to that point.

### Test Case:

Passed


[Test Cases Excel Sheet](https://docs.google.com/spreadsheets/d/1-IfLT52o9G6cl8XwQA4YSSJmH2kTxowa/edit?usp=sharing&ouid=115525506970144159501&rtpof=true&sd=true)