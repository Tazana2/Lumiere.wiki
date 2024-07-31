# Deliverable 1: Project definition and Software Requirements Specification

## Table of Contents
1. [Introduction](#1-introduction)
   1. [Purpose](#11-purpose)
   2. [Scope](#12-scope)
   3. [Product Overview](#13-product-overview)
      1. [Product perspective](#131-product-perspective)
      2. [Product functions](#132-product-functions)
      3. [User characteristics](#133-user-characteristics)
      4. [Limitations](#134-limitations)
   4. [Definitions](#14-definitions)
2. [References](#2-references)
3. [Specific requirements](#3-specific-requirements)
   1. [External interfaces](#31-external-interfaces)
   2. [Functions](#32-functions)
   3. [Usability requirements](#33-usability-requirements)
   4. [Performance requirements](#34-performance-requirements)
   5. [Logical database requirements](#35-logical-database-requirements)
   6. [Design constraints](#36-design-constraints)
4. [Video](#4-video)
5. [Project management](#5-project-management)

## 1. Introduction

### 1.1 Purpose
The purpose of Lumiere will be to provide an accessible and interactive web platform for learning Colombian Sign Language (LSC). This software will aim to bridge the communication gap between the hearing and the deaf communities by offering a comprehensive and engaging tool for learning and practicing LSC in an easy way. Lumiere will leverage computer vision and machine learning algorithms to offer real-time feedback to users, ensuring they correctly perform the signs. This will enhance the learning experience and improve the accuracy and confidence of the users in using LSC. 

### 1.2 Scope
Software Product(s):
Lumiere: Interactive Online Web Platform for Learning Colombian Sign Language (LSC)

What the Software Product(s) will Do:
Provide a user-friendly web interface for learning LSC.
Offer interactive lessons and tutorials on various LSC signs.
Utilize computer vision and machine learning algorithms to analyze user sign performance.
Give real-time feedback to users on the accuracy of their signs.
Track user progress and offer personalized learning paths.
Include a community feature for users to practice with peers and native signers.

Application of the Software Being Specified:

Relevant Benefits:

Improve accessibility to LSC learning resources.
Encourage inclusive communication between hearing and deaf communities.
Offer an engaging and interactive learning experience.
Provide accurate, real-time feedback to enhance learning outcomes.

Objectives:
To create a comprehensive learning platform for LSC.
To develop robust algorithms for accurate sign detection and feedback.
To foster a supportive community for LSC learners.
To create a quick and easy way to learn LSC

Goals:

To increase the number of proficient LSC users.
To reduce the communication barrier for deaf individuals.
To continuously improve the software through user feedback and technological advancements.

d) Consistency with Higher-Level Specifications:

The Lumiere project will align with broader educational technology goals of promoting accessibility, inclusivity, and interactive learning. It will support the objective of integrating advanced technologies like computer vision and machine learning into educational tools to enhance learning experiences and outcomes.

### 1.3 Product Overview

#### 1.3.1 Product perspective
Lumiere is a standalone educational application that integrates with external components such as a MySQL database for data storage and Django for backend processing. It also includes interfaces for computer vision and user interactions through a JavaScript framework.

#### 1.3.2 Product functions
- User registration and authentication.
- Lesson access and progress tracking.
- Real-time feedback on sign language practice.
- Interactive practice exercises.
- Storytelling mode for immersive learning.
- User profile management.
- Rewards system.

#### 1.3.3 User characteristics
The target users are beginners and enthusiasts of Colombian Sign Language, ranging from students to professionals. They are expected to have basic computer skills and an interest in learning LSC.

#### 1.3.4 Limitations
- Regulatory policies: None.
- Hardware limitations: Requires a device with a camera for computer vision feedback.
- Interfaces to other applications: May integrate with social media for progress sharing.
- Quality requirements: Must provide accurate feedback and a seamless user experience.

### 1.4 Definitions
- **LSC**: Colombian Sign Language.
- **Django**: A high-level Python web framework.
- **MySQL**: An open-source relational database management system.
- **Computer Vision**: A field of artificial intelligence that enables computers to interpret and make decisions based on visual data.

## 2. References
- ISO/IEC/IEEE 29148:2011 - Requirements specification template.
- ResearchGate document: Towards a new template for the specification of requirements in semi-structured natural language.

## 3. Specific requirements

### 3.1 External interfaces
- **Name of item**: User Registration Form
  - **Description of purpose**: Allows users to register for an account.
  - **Source of input or destination of output**: User input.
  - **Valid range, accuracy, and/or tolerance**: Accurate email and password input required.
  - **Units of measure**: Characters.
  - **Timing**: Immediate.
  - **Relationships to other inputs/outputs**: Connects to the authentication system.
  - **Screen formats/organization**: Standard registration form format.
  - **Window formats/organization**: Single-page form.
  - **Data formats**: JSON.
  - **Command formats**: HTTP POST requests.

### 3.2 Functions
1. Users must be able to create accounts and log in securely using email and password.
2. Users must be able to access and track their progress through various LSC lessons.
3. The system must provide real-time feedback on users' sign language practice using computer vision algorithms.
4. Users must be able to access interactive practice exercises to reinforce lesson content.
5. The application must include a storytelling mode where users can learn LSC through engaging stories.
6. Users should be able to manage their profile information including name, email, and profile picture.
7. The application should have a reward's system to incentivize learning and practice.
8. Users should be able to schedule lessons and set reminders for practice sessions.
9. There should be a community forum where users can discuss topics related to LSC.
10. The application should provide a comprehensive LSC dictionary for reference.
11. Users could be able to share their progress and achievements on social media platforms.
12. The application could allow users to download lessons for offline access.
13. The application could include gamification elements like leaderboards and badges.
14. The application could support multiple languages for instructions and interface.
15. Users could have the option to create and customize avatars for a more personalized experience.

### 3.3 Usability requirements
1. The interface should be intuitive and easy to navigate.
2. The system should provide clear instructions and feedback to the user.
3. The application should be accessible to users with disabilities.
4. Users should be able to easily track their learning progress.
5. The design should be visually appealing and engaging.

### 3.4 Performance requirements
1. The system should handle at least 1000 concurrent users.
2. Feedback on user performance should be provided within 2 seconds.
3. The application should load within 5 seconds on standard internet connections.
4. The system should support real-time video processing for sign language evaluation.
5. The database should be able to handle up to 1 million user records.

### 3.5 Logical database requirements
1. The database should store user profiles, including personal information and learning progress.
2. Lessons and exercises should be stored in the database with version control.
3. The database should maintain a log of user interactions for progress tracking.
4. Rewards and achievements should be recorded in the database.
5. The system should support relational data models for efficient querying.

### 3.6 Design constraints
1. The system must use Django for the backend.
2. MySQL must be used as the database management system.
3. The frontend must be developed using a modern JavaScript framework.
4. The application must support integration with computer vision APIs.
5. The design must adhere to web accessibility standards.

## 4. Video
Add the link to the video, ensuring access: YouTube, Vimeo.  
All members must appear in the video.  
Video length: minimum 5 minutes - maximum 10 minutes.  

Content of the video:
- Name of project or team.
- Problem / opportunity / need.
- Team members.
- Proposed solution (explain your value proposal).
- Top 12 functional requirements (prioritization activity must be done first).

## 5. Project management
Create the project in GitHub and record top 20 requirements.  
Record weekly meetings (each student should answer: What did you do last week? What are you going to do this week? Are there any obstacles in the way?).  
Report retrospective (the team must answer: What should we continue to do (best practices)? What should we start doing (process improvements)? What should we stop doing (process problems and bottlenecks)?).  
Develop class assignments and add them to the wiki.
