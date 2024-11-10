# SkillSprint - Learning Management Portal

## Final Project Report

### Name of the Educator:
Pramendra Shukla

### Project Title:
SkillSprint - Learning Management Portal

### Tools / Platforms Used:
- **Frontend**: React, Next.js
- **Backend**: Node.js, Express
- **Database**: MongoDB
- **Authentication**: Clerk
- **APIs**: GetStream API (for video conferencing)
- **Payment Integration**: PayPal
- **Media Storage**: Cloudinary (for video and image storage)
- **Deployment**: Vercel

---

### About the Project

SkillSprint is a comprehensive Learning Management System (LMS) designed to enhance the educational experience for both students and educators. Students can browse, filter, and enroll in various courses, gaining access to exclusive content upon enrollment. Instructors can create and publish detailed courses, upload lectures and course images, and monitor student enrollment and earnings. This platform aims to bridge the gap between learners and educators, enabling seamless access to knowledge through a user-friendly interface with secure, reliable systems for content delivery and payment. 

SkillSprint integrates PayPal for secure payments and Cloudinary for efficient media storage and retrieval, making it easy for educators to manage course content. The LMS also includes robust filtering and role-based access features, providing students with a tailored learning experience and instructors with tools to track course success.

---

### System Requirements

- **Software Requirements**:
  - Operating System: Windows, macOS, or Linux
  - Web Browser: Latest version of Chrome, Firefox, Safari, or Edge
  - Node.js and npm
  - MongoDB Atlas or local MongoDB installation

- **Hardware Requirements**:
  - Minimum RAM: 4 GB
  - Processor: Intel i3 or equivalent
  - Storage: Minimum 10 GB free space

---

### Functional Requirements

1. **User Registration and Authentication**:
   - Users can register and log in with role-based access (student or instructor).
   - Admins can promote students to instructor status.

2. **Course Creation and Management**:
   - Instructors can create courses, upload course images, and manage content with Cloudinary integration.

3. **Student Enrollment and Payment**:
   - Students can enroll in courses through PayPal, granting immediate access to locked course content.

4. **Dashboard for Instructors**:
   - Instructors have a dashboard for tracking enrollments and earnings in real-time.

---

### User Interface Requirements

- Intuitive layout with separate pages for registration, login, dashboard, course browsing, and enrollment.
- Responsive design for optimal user experience across desktop, tablet, and mobile.

---

### Inputs and Outputs

- **Inputs**:
  - User information during registration.
  - Course details and lectures uploaded by instructors.
  - Enrollment selections and payment details from students.

- **Outputs**:
  - Confirmation of registration, login, and enrollment.
  - Access to course content and real-time updates on instructor dashboards.

---

### List of Subsystems

1. **User Management**: Registration, authentication, and role-based access control.
2. **Course Management**: Course creation, content upload, and Cloudinary integration.
3. **Payment Gateway**: PayPal integration for handling secure payments.
4. **Content Storage and Retrieval**: Cloudinary API integration for media management.
5. **Analytics and Reporting**: Instructor dashboards for enrollment and revenue tracking.

---

### Other Applications Relevant to the Project

SkillSprint can be adapted for various learning environments, including corporate training programs, school or university course management, and online certification platforms. This LMS can also be extended to support live tutoring or collaborative study environments with video conferencing capabilities using the GetStream API.

---

### Designing of Test Cases

1. **User Registration**: Verifies successful user account creation and redirection to login.
2. **User Login**: Checks the login functionality and default user role assignment as "student."
3. **Course Filtering**: Ensures students can filter and browse courses effectively.
4. **Course Enrollment with PayPal**: Confirms payment and access to course content.
5. **Instructor Course Creation**: Verifies that instructors can create courses from their dashboard.
6. **Course Content Management**: Tests uploading, viewing, and managing course content via Cloudinary.
7. **Instructor Earnings and Enrollment Tracking**: Checks the accuracy of enrollment numbers and earnings displayed on the instructor dashboard.

---

### Future Work

1. **Enhanced Reporting**: Detailed analytics for course performance, including student progress.
2. **Interactive Features**: Integration of discussion forums, quizzes, and assignments.
3. **Mobile App Development**: A dedicated mobile app for seamless learning on-the-go.
4. **Multi-language Support**: Localization features to make SkillSprint accessible to a global audience.

---

### References

- **Cloudinary Documentation**: https://cloudinary.com/documentation
- **GetStream API Documentation**: https://getstream.io/docs/
- **PayPal Developer Documentation**: https://developer.paypal.com/docs/

---

### Reflection on Project Creation

- **Technical Challenges**:
  - Integrating Cloudinary for media storage and retrieval required careful API management to handle secure access and optimize performance.
  - Ensuring secure and reliable PayPal payments presented challenges with token management and redirection handling.

- **Application of Software Engineering Knowledge**:
  - Understanding RESTful API design facilitated the integration of external services like Cloudinary and PayPal.
  - Knowledge of role-based access control enabled smooth implementation of different user roles and permissions.

- **Benefits Experienced**:
  - Gained hands-on experience in integrating third-party APIs and deploying a project on Vercel.
  - Developed skills in managing media content dynamically and securely.

- **Additional Knowledge Areas**:
  - Further expertise in security and token management would be beneficial for managing payment gateways.
  - Deeper knowledge of data analytics and reporting would improve the functionality of the instructor dashboard.
