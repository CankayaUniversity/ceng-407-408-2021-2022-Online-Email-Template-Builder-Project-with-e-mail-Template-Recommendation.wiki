### Cankaya University
 
## Software Requirements Specification
 
# Online Email Template Builder Project with email Template Recommendation System
 
### Deniz ŞENER - 201611221
### Hüseyin GÜLER - 201711030
### Mehmet Can ABİDİNOĞLU - 201611001
### İlyas Buğra ASLAN - 201511002
 
 
 
 
 
 
 
# Introduction
## Purpose
## Road Map
## Definitions
## Overview
# Overall Description
## Product Perspective
### Development Methodology
## User Requirements
### All Users
## Rules
## Problems
# Requirements Definition
## External Interface Requirements
### System Interfaces
### User Interfaces
### Hardware Interfaces
### Software Interfaces
## Functional Requirements
### Register
### Login
### Reset Password
### Change Password
### Create Marketing Email
### Create Email Template
### Delete Email Template
### Buy Email Template
### Use Email Template
## Performance Requirements
## Software System Attributes
### Reliability
### Availability
### Security
### Maintainability
# References
 

# Introduction
## Purpose
Email Template Builder aims to enable users to create email templates without knowing any coding. For companies, this software is very important and valuable because it is very difficult for companies to add images, videos or create a dynamic design to e-mails, and it is also very costly. For this reason, companies needed Email Template Builder software. With the help of Email Template Builder, companies can create fast, well-designed, and interesting email templates. For companies, it is both very laborious and costly to create them with HTML. We offer a drag-and-drop mechanism and ready-made elements to users with the application on our site. Thus, we aim to design a system where users will create a simple, fast, effective, and creative Email template.

## Road Map
Our project will consist of five key elements:
First, we will create a list of basic HTML elements. As an example, we will create a list of components such as row structures, slider, image, video, title, text, etc.
Secondly, we will make these components usable with a drag and drop mechanism. Thus, users coming to our system will be able to easily create email template designs.
Third, users will be able to download the templates they have created.
Fourthly, users will be able to keep their own Email templates in panels unique to them. In addition, they will be able to make changes to the templates they have prepared before, through this panel.
Finally, users will be able to view sample templates suggested by the artificial intelligence system according to the industry they specify.
 
## Definitions 
The HyperText Markup Language or HTML is the standard markup language for documents designed to be displayed in a web browser
An email template is an HTML file composed of reusable code modules, making it as easy as copying and pasting your copy, links, and image URLs to create an email.
Drag and drop is a functionality by which users can select an object or a section of text and can move it to the desired location and "drop" it there.
 
## Overview 
This document has been prepared to determine the details, technical information, and necessary features for the purpose of the project.
 
# Overall Description
## Product Perspective
This product aims to enable our users to create Email templates as they wish, but our priority will be for users who do not know HTML to be able to easily create a template via a drag and drop mechanism. Because it is necessary to know graphic design and web programming in order to create Email marketing mails. It is very difficult for users who do not have any knowledge in these two fields to create a dynamic mail for marketing. We think that users who do not have any coding knowledge in our project can easily make an effective design. Therefore, we think that our project will appeal to a wide audience. Our users will be able to easily design an Email template as they want, just like creating a word document.
### Development Methodology
We will enable users to integrate HTML elements into the system and use them as a whole system to create email templates (image, video, menu, layout, etc.). Templates should include order and a hierarchy while being prepared. Each HTML element must have a certain order so that we can see it correctly. The code we will create should produce the same image on all devices. We need a user-specific panel so that users can store their designs. Therefore, the system should have a registration and login system. We will add useful ready-made templates that we have prepared before into our project. These templates will automatically suggest templates based on the industry selected by the user with our recommendation system. We will make an export system to transfer the designs prepared by the users to the mail environment.
 
## User Requirements
### All Users
All users must know how to use a computer.
All users must have internet access.
All users must be fluent in English.
All users must be registered in the system.
 
## Rules
To use this system, users only need to register to the system.
 
## Problems
The most important part of our project is the drag and drop system. Therefore, it is very important that this system works quickly and clearly. Since it is a system that can be used by many users at once, the system may become slow after a while.
 
 
# Requirements Definition
Although a lot of work has been done on the Email builder, there are many deficiencies in the system. Other projects have inspired us in many ways. We have seen the gaps in this area with our team and we can fill the gaps in this area. 
 
## External Interface Requirements
System Interfaces
This part is explained in 3.2 Functional Requirements.
 
### User Interfaces
Since the software language will be based on javascript, it will work on all platforms. They only need a web browser to use the software.
 
### Hardware Interfaces
It can be used on all systems that can run the Web Browser.
 
### Software Interfaces
The minimum requirement is to have a web browser. It should also have an operating system to run the web browser.

## Functional Requirements
### Register
Introduction
A user can create an account on the system
Inputs
Email of the user
Username of the user
A password of the user
A password of the user for confirming
Outputs
Errors
Unfilled fields
Password and Password confirmation are not match
Not available Email.
Success Message
Email Verification Mail
Process
The user enters his/her personal information as well as the email address, user name, password, and password confirmation. If the user enters all the information and the password and password confirmation matches the account creation would be successful.
 
### Login
Introduction
Existing users can sign in to the system
Inputs
Email of the user
Password
Outputs
Errors
Username and Password not matches
Success Message
Process
The user enters his/her email or username and password to the necessary fields. If email or username, and password match user would be successfully logged in to the page.
 
### Reset Password
Introduction
Users can reset his/her password in case it's forgotten
Inputs
Email of the user
New password
New password confirmation
Outputs
Errors
The email can not be found on the database message
New password and new password confirmation does not match the message
Success Message
Process
The user will enter his/her email address and the system will send a password reset link. When the user clicks the link system will open up a new password page. Then the user will enter a new password and new password confirmation. If the two field inputs matches system will show a success message.
 
### Change Password
Introduction
Users can change his/her password
Inputs
Old password
New password
New password confirm
Outputs
Errors
Wrong old password
New passwords do not match
Success Message
Process
The user will enter his/her old password, new password, and new password confirmation. If the old password field entry matches with the current password, and the new password and new password confirmation match system will update the current password as the new password.
 
### Create Marketing Email
Introduction
Users can create a marketing email
Inputs
None
Outputs
Sendable email template as created with our tool
Process
The user will open up the email creator and create his/her design in the creator. Users can download the email template and send this to his/her customers.
 
### Create Email Template
Introduction
Users can add their template to the system
Inputs
User-created email template
Outputs
Errors
System Error Message 
Success Message
Process
The user will open up the email creator and create his/her design in the creator. Instead of downloading the template user can push his/her design to the system as a template.
 
### Delete Email Template
Introduction
Users can remove their created template from the system
Inputs
None
Outputs
Errors
System Error Message
Success Message
Process
The user can delete his/her templates from the system. 
 
### Buy Email Template
Introduction
Users can buy pre-made email templates from the system
Inputs
Credit card information
Outputs
Errors
The credit card information missing
The credit card information is not correct
The credit card limit is not enough
Success Message
Process
Users can buy the pre-made templates from the system.
 
### Use Email Template
Introduction
Users can use their bought email templates
Inputs
Bought email template
Outputs
Errors
System error message
Success message
Process
Users can use the free pre-made templates from the system. Users also can use the templates that they bought. Users can customize the templates.
 
 
## Performance Requirements
Minimum sistem gereksinimleri boyutu aşağıdaki gibidir:
Processors: Intel® Core™ i3 processor or Amd Phenom X4
Disk space: ~100MB
OS: macOS, Linux and Windows 7 or later, Mobile Phone
Java versions: Java 8
Browser: Mozilla Firefox, Google Chrome, Opera Browser gibi tarayıcıya sahip olmalıdır.
 
 
## Software System Attributes
### Reliability
We will write test cases to make sure our system is running smoothly. By automating these tests, we will get a daily system report. Therefore, we will be informed as soon as there is a problem in the system. Other systems we use (Database, Hosting, etc.) give a 99% working guarantee. This increases our overall uptime to over 90% online staying performance excluding updates. 
 
### Availability
Our project will be very easy to use. Users will only need to connect to the website with a web browser. 
 
### Security
Each user will need to create an account for himself in order to prevent anyone from interfering with the templates that users have created. We will use well-known, well-known trusted frameworks for the security of these accounts. 
 
### Maintainability
No changes will be made to the interface of the project. Therefore, it will be a stable platform as an interface. Updates will be made to add new HTML elements to the system or to improve performance.
 
# References 
SOPAOĞLU, U. (2018, May 15). Templates – CENG 407-408 Senior Projects. CENG 407-408 Senior Projects. Retrieved December 18, 2021, from https://cengproject.cankaya.edu.tr/templates/
 
 
