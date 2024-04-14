### Prepared by: Caleb Roe, Nickolas Ford, Travis Johnson
<br>

# Abstract

In the realm of educational technology, particularly within the mathematics and geometry sectors, innovative tools are increasingly pivotal in enhancing learning experiences and comprehension. Among these innovations, Spherical Easel emerges as a standout web application designed to facilitate a deep exploration of spherical geometry. This field, characterized by its unique properties and divergent from traditional Euclidean geometry, presents learners with concepts that challenge conventional understanding, making a tool like "Spherical Easel" not just novel but essential.

Spherical Easel is engineered to serve both the educational community and geometry enthusiasts, offering a platform where spherical geometry can be visualized, manipulated, and understood in an interactive environment. Built upon the modern and robust frameworks of Vue.js and TypeScript, the application provides an intuitive and responsive user interface that allows for the creation and interaction with spherical geometric constructions. This interface is complemented by a comprehensive suite of tools, enabling users to construct diverse geometric figures directly on a virtual sphere, thereby bridging the gap between abstract concepts and tangible understanding.

At its core, Spherical Easel is supported by a Firebase backend infrastructure, which plays a critical role in user management, including secure authentication processes and cloud-based data storage and retrieval. This system underpins the functionality for both private and public sharing of geometric constructions, fostering a collaborative educational environment. Additionally, the application incorporates an enhanced database schema designed for efficient data management, categorizing user constructions to facilitate easy access and organization.

A significant aspect of Spherical Easel is its emphasis on user engagement and interactivity. The platform enables users to 'star' constructions, promoting a communal and interactive learning experience. Moreover, it introduces the capability to export constructions in multiple formats, expanding the avenues through which users can share and present their work. This feature is particularly noteworthy for educators and students alike, providing a versatile tool for instructional purposes.
<br>
# Introduction
<br>
The pursuit of knowledge, particularly in the field of spherical geometry, often begins with a simple curiosity – a desire to understand the shapes and forms that exist beyond the flat surfaces of our conventional experience. Spherical Easel, an innovative web application, offers a gateway to this exploration, beckoning students and researchers to engage with an interactive and visually rich environment. Users commence their journey through the application's interface, which acts as a conduit between abstract mathematical theories and their tangible manifestations. Here, they are greeted by a suite of intuitive tools, inviting them to craft and delve into the properties of spherical constructs.

The user experience is meticulously orchestrated, beginning with an authentication process that ensures a secure and personalized workspace within the Firebase-powered ecosystem. Once logged in, users can freely create, view, and interact with their spherical models. These models, or constructions, are more than mere digital representations; they are a dynamic canvas for users to visualize and grapple with complex geometrical concepts.

Upon the completion of each session, the user's constructions are seamlessly stored within the cloud-based database, awaiting their next visit. The data journey then unfolds, as the constructions are processed through an intricate system designed for categorization, retrieval, and communal sharing. It's during this phase that the application's database schema shines, methodically organizing constructions into accessible and navigable collections.

Simultaneously, the application beckons users to contribute to a growing repository of shared knowledge. With the facility to 'star' or endorse the constructions of their peers, users partake in an ever-evolving dialogue of geometrical discovery. This communal interplay is further enhanced by the application's capacity to export constructions, allowing users to externalize and disseminate their work in various formats, thereby extending the reach of their scholarly and educational contributions.

The system's organization – an architectural marvel in its own right – can be encapsulated in a schematic overview, akin to the provided example (Figure 1). It delineates the flow of interaction from the initial user engagement to the sophisticated backend processes that support the application's multifaceted functionalities.

Figure 1: System Overview (we need a systems diagram that fully covers the users, the website, and the backend data flow for the different features/firebase CRUD operations

The system overview diagram for "Spherical Easel" mirrors the clarity and systematic precision seen in the provided example. It encapsulates the user's interaction with the web interface, the subsequent data flow through the Firebase backend, and the ultimate manifestation of the user's work in both the private and shared spaces of the application. This interconnected framework not only ensures the fluid operation of the platform but also symbolizes the harmonious integration of user-centric design with advanced technological capabilities.
<br>

# Spherical Easel
<br>

## System Overview
<br>

Spherical Easel is designed as a web application leveraging Vue.js for the frontend and Firebase for backend services, including authentication and cloud-based storage. The system allows for real-time interaction with geometric constructions on a spherical model.
<br>

## Major Components
<br>

User Interface: A Vue.js-based interface offering a wide range of tools for creating and interacting with spherical geometrical constructions.
Database and Backend Services: Utilizes Firebase for user authentication, data storage, and real-time updates.
Construction Management: Features for creating, saving, sharing, and managing geometric constructions, with a focus on enhancing user engagement through public and private sharing options​
<br>

## Technical Highlights
<br>

Implemented a nuanced system for managing constructions, including public, private, and starred categorizations, enhancing the user experience in organizing and accessing geometric models​, Enhanced database schema for more efficient storage and retrieval of user constructions​.
<br>

## User Engagement and Analytics
<br>

Features were added to allow users to star (like) constructions, promoting user interaction and community engagement within the platform. The system also supports exporting constructions in various formats, including animated GIFs, extending the application's usability​
<br>

## Technical Growth Areas
<br>

The team enhanced their expertise in Vue.js, Firebase, and the application of software engineering principles to a real-world project. Challenges in understanding and expanding the existing codebase were addressed through collaborative problem-solving and incremental development​
<br>

Nick:
<br>

Travis: Travis's technical growth spanned Vue.js, Firebase, and software engineering practices, addressing challenges collaboratively. Travis mastered creating asynchronous functions using TypeScript to manage data in Firebase for Spherical Easel's backend. His contributions include implementing user management features, secure authentication, and optimizing data storage. Travis also helped enhance the database schema for better organization.

In teamwork, Travis ensured effective communication and collaboration, guiding the team to overcome challenges and meet milestones. He upheld software engineering principles, emphasizing reliability, usability, and security through thorough testing and debugging.

Reflecting on the project, Travis underscores the importance of clear communication and ethical practices. He recognizes areas for improvement, such as understanding Firebase better and enhancing documentation. Overall, the project showcases technical achievements and opportunities for future enhancements.
<br>

Caleb:
<br>

# Software Engineering Code of Ethics and Professional Practice
<br>

The project was guided by the principles of ensuring software reliability, usability, and security. The team actively worked to understand specifications, conducted thorough testing, and credited previous work, aligning with the ethical standards outlined in the prospectus​
<br>
## Principle 1: PUBLIC
### 1.01. Accept full responsibility for their own work.
We handled individual work with contributions through Github's commits and through clear delineation of work within Jira sprint tasks and issues.
<br>

## Principle 3: PRODUCT
### 3.07. Strive to fully understand the specifications for software on which they work.
we looked at publicly available tutorials, software documentation, and forums to gain knowledge of the systems and software unfamiliar to use throughout the development stages.
<br>
### 3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work.
we created UI tests and ran extensive debugging and database review to ensure new features had been thoroughly tested within the limits allowed during each sprint. we also dedicated sprint 5 to be a testing sprint to ensure proper scaling and data load would be successful.
<br>

## Principle 7: COLLEAGUES
### 7.03. Credit fully the work of others and refrain from taking undue credit.
sprint issues and commit history maintained accuracy on individual work done throughout the project ensuring each member had public credit for all work done.
<br>
### 7.04. Review the work of others in an objective, candid, and properly-documented way.
during each sprint completion, we evaluated each others code before branch merges. we also enabled secondary reviews for all commits to main and met regularly to go over individual development progress during each sprint.
<br>

## Principle 8: SELF
### 8.01. Further their knowledge of developments in the analysis, specification, design, development, maintenance and testing of software and related documents, together with the management of the development process.
this principal effected the team a lot due to restrictions on utilizing a testing framework during development. the team had to manage testing using only the debugger, expected output test, and UI components. Documentation was achieved through regular code comments and strict adherence to existing coding practices throughout the code-base.
<br>

### 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost
and within a reasonable time.
We created meaningful sprint backlogs and reflected at the end of each sprint to ensure changes and setbacks were dealt with quickly and efficiently. We found success through this in staying on target for development.
<br>

### 8.03. Improve their ability to produce accurate, informative, and well-written documentation
we created reports each sprint highlighting all changes and new features made as well as created code comments and clear documentation within the codebase.
<br>

# Teamwork Reflection
<br>
Teamwork was crucial to the project's success, with roles assigned to leverage each member's strengths effectively. Communication improvements and structured project management practices contributed to overcoming challenges and achieving project milestones​
<br>

# Conclusion
<br>
description: State here an objective assessment of lessons learned, major difficulties encountered, things you wish you had done differently, and any opportunities you see for further work to enhance and/or extend your system. What specific knowledge and/or disciplines/methodologies, etc. were key to the team’s success? E.g., scrums, project management software, frequency of meetings, a shared vision, version control, etc. What do you wish you would have known (either technical or soft skills) before tackling a project of this size and scope? In other words, how could the CS curriculum better prepare you for the capstone? What should you have pad more attention to?
<br>
The development of Spherical Easel highlighted the importance of clear communication, effective project management, and ethical considerations in software development. The project demonstrated significant technical achievements in creating an interactive tool for spherical geometry education, with opportunities for further enhancements and features​
<br><br>

### Major Challenges Encountered
During the project, we encountered several significant challenges that tested our problem-solving skills and teamwork. One of the most notable challenges was related to testing. We had initially planned to use testing as the primary method for familiarizing ourselves with the extensive codebase. However, we soon realized that integrating testing into the project proved to be more difficult than anticipated. This presented a hurdle that required careful navigation and adaptation of our approach.

In addition to testing challenges, we also faced issues with communication, particularly in the initial sprint. Effective communication is vital for any project's success, and experiencing difficulties in this area early on forced us to reevaluate our communication strategies and make necessary adjustments. Overcoming these communication barriers was essential to ensuring that everyone was on the same page and working towards common goals.

### Future Work
Looking ahead, there are several areas where we see opportunities for future work and improvement. One such area is updating the user interface (UI) to enhance the overall user experience. Additionally, we recognize the need for refining the Firebase database structure. A well-organized database is crucial for efficient data storage and retrieval, and making improvements in this area can lead to enhanced performance, understanding, and scalability for the application. Furthermore, establishing a new testing environment is a priority for future work. By creating a dedicated testing environment, we can streamline the testing process and address the challenges we encountered with testing during the project.

### Keys to Success

Reflecting on the project, we identified several key factors that contributed to our success. One of the most significant factors was developing strong communication within the group. Effective communication enabled us to collaborate efficiently, share ideas, and address challenges as they arose. Additionally, keeping our sponsors informed and up to date on any issues we encountered was crucial. By maintaining transparent communication with our sponsors, we were able to manage expectations effectively and ensure alignment between project goals and sponsor expectations.

Overall, navigating challenges, such as testing difficulties and communication issues, required a combination of problem-solving skills, adaptability, and teamwork. By addressing these challenges head-on and leveraging our strengths as a team, we were able to overcome obstacles and achieve our objectives.




