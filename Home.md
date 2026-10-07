# Introduction

The main goal of this plugin is to facilitate the work of learning plan managers. It provides an overview of user learning plan, without leaving the page to get information related to this learning plan (such as rating in courses, user evidence, etc.) It also offers statistics by learning plans and competencies. For learning plan templates with a very large number of learning plans (generated from cohorts), this plugin is the best solution, with its advanced filters, it allows you to filter the learning plans by several criterias.

# Plugin configuration

## Role and permissions

This plugin can be used in system or category context. The user using this plugin in the category must have these permissions:

*   moodle/competency:competencyview
*   moodle/competency:coursecompetencyview
*   moodle/competency:usercompetencyview
*   moodle/competency:competencygrade
*   moodle/competency:planview
*   moodle/competency:planmanage
*   moodle/competency:templateview

Note that planview is always set in user context level. Thus, we must assign a user to a cohort using `Site administration/Users/Permissions/Assign user roles to cohort` so he will have the "moodle/competency:planview" of every member of that specific cohort (must wait for the next cron execution to take effect).

## Color configuration

To fully benefit from the reports, a color must be associated to each value of the scale. To set the scale values colors, you must have "moodle/competency:competencymanage" permission. Here are the steps :

*   Go on "Home / - Site administration / - Competencies / - Competencies scale colors"
*   Choose a framework competency
*   Choose a scale from framework competency
*   Set the colors values using the ColorPicker
*   Save the changes

<img alt="scale_color" src="https://github.com/user-attachments/assets/7ae47014-18e7-4379-858f-ecdedfe5fd46" />

That's it, now the colors are set and ready to be used in the reports pages.

# Monitoring of learning plans page

In a category context or system context go on `Reports / - Monitoring of learning plans`

## Filter

Filtering helps us find a user's learning plan. Here are the steps:

### By learning plan template

From a learning plan template, we can filter learning plans.

*   Select a template
*   From "Student using this template", select a user
*   click on "Apply"

You will see the learning plan of the student selected, and you can navigate between learning plan based on that template. If there is no student selected, the first student from the template will be displayed.

<img alt="student_using_template" src="https://github.com/user-attachments/assets/30a99b66-b56c-4776-b294-42721b8fd9eb" />

By clicking on "show more...", you can have more options to filter learning plans by scales values.

There are two options for using scales values filter

*   Filtering learning plans by scale values from competencies rated at course level
*   Filtering learning plans by scales values from competencies rated in the plan (Final rating)

When filtering by scales values, the number of rating in the student list will be displayed:

<img alt="more_filter" src="https://github.com/user-attachments/assets/24f86c26-af7d-41b1-8636-42b8a4a4cc6f" />

### By user

We can choose a particular student by typing his name in the user picker field in order to retrieve his learning plans

<img alt="filter_by_student" src="https://github.com/user-attachments/assets/98e0e57e-80af-4b93-b461-ba45c53fae2b" />

## Learning plan detail

The details of the learning plan is divided into three blocks:

<img alt="filter_by_student" src="https://github.com/user-attachments/assets/b9f591db-84ce-40df-8930-b9791d6ed3db" />

### 1.User navigation

This block contain the following informations:

*   The learning plan name: link to the learning plan page
*   The user full name and a profile picture: link to the user profile page
*   The navigation between users that belong to the selected template.

<img alt="user_selection" src="https://github.com/user-attachments/assets/48fd3a99-f669-405b-aa71-49cef5089dd0" />

### 2.Learning plan competencies informations

This block displays the following informations:

*   The plan's status and the number of competencies that are rated proficient on the total number of competencies of the plan
*   The number competencies that are rated not proficient
*   The number of competencies that are not rated

![Learning plan competencies informations](@@PLUGINFILE@@/report_lpmonitoringplancompetenciesinfo.PNG)

### 3.List competencies details

This part has three blocks

![Details for a competency with three blocks of information](@@PLUGINFILE@@/report_lpmonitoringplancompetencydetail.PNG)

**Total number of rating**

It display the number of courses linked to the competency and wherein the user is enrolled. Clicking on the number will trigger a popup containing the list of courses linked to the competency and if the competency was rated in this course or not.

<img alt="rating_2" src="https://github.com/user-attachments/assets/165e6375-1bb6-4fe6-8022-ce745faca9a7" />

Also, this block displays the number of evidences of prior learning. You can have more details on the list of evidences by clicking on this number

![Evidence of prior learning](@@PLUGINFILE@@/report_lpmonitoringplancompetencypopupevidence.PNG)

**Rating**

This block displays the number of rated courses by scale value. Clicking on this number triggers a popup that displays the course name, comments left by the teacher and the final course grade.

![Rated courses by scale value](https://moodle.org/pluginfile.php/50/local_plugins/plugin_screenshots/1730/report_lpmonitoringcourselistbyscalevalue.PNG)

**Final rating**

This block gives us details about the final rating (rating in learning plan) :

*   If the competency is proficient, not proficient or not rated
*   The rated scale value (if rated)
*   A button to rate the competency if the user has the permission

![Competency final rating](@@PLUGINFILE@@/report_lpmonitoringlearningcompetencyfinalrating.PNG)

# Statistics for learning plans

This page provides statistics for learning plans. It groups statistics by competency for a given template. For each competency we display the total users in template and number of users by scale value. To get this page, go on `Reports / - Statistics for learning plans`

![Stats page](https://moodle.org/pluginfile.php/50/local_plugins/plugin_screenshots/1730/report_lpmonitoringstatistics.PNG)

**Total users**

Clicking on the "Total users" number triggers a popup with the list of all the users related to this competency. It shows if each user has been rated.

![Stats nb users](https://moodle.org/pluginfile.php/50/local_plugins/plugin_screenshots/1730/report_lpmonitoringstatstotalusers.PNG)

**Number of users by scale value**

It displays the number of users rated with a given scale value for the competency.

![Stats user by scalevalue](https://moodle.org/pluginfile.php/50/local_plugins/plugin_screenshots/1730/report_lpmonitoringlearningcourselistbyscalevalue.PNG)

# Monitoring of learning plans for users (students)

This page gives the user the ability to keep track of his learning plans with all the details mentioned above. To get this page go to the user profile page and click on Monitoring of learning plans in the reports block.

<img alt="image" src="https://github.com/user-attachments/assets/37be8503-cc86-4448-9a14-630f581814d7" />

To display the report, the user must select a learning plan and click on "Apply"

<img alt="image" src="https://github.com/user-attachments/assets/cac31ddc-c186-43d8-bdad-18a1eedee019" />

# New features for lpmonitoring v1.3

### Allow tagging of learning plans

*   Manages tags for learning plans
*   Filter by tag

<img alt="image" src="https://github.com/user-attachments/assets/69479b7d-4b46-4cfc-948d-7f5a75c0afeb" />

<img alt="image" src="https://github.com/user-attachments/assets/236fbede-ca58-4cda-9316-7589223dd843" />

<img alt="image" src="https://github.com/user-attachments/assets/5558fa8d-5657-49d7-b1c4-d9a825ded3db" />

### Manage comments directly in the report page

The block comment in the learning plan page (core) is now available in the report page, and we can filter by users having at least one comment.

<img alt="image" src="https://github.com/user-attachments/assets/762aa8e8-92c8-48f3-83d2-4613f6c7ada0" />
<img alt="image" src="https://github.com/user-attachments/assets/3090ee10-6ac6-4080-bf04-350643108fff" />

### User list navigation

A collapsible block was added, containing the resulting user list from search and filters, so we can easily navigate between users. That way, we are not limited to the next/previous buttons of the main learning plan bar.

<img alt="image" src="https://github.com/user-attachments/assets/decdb49b-6f53-4f22-a13b-0d20a23f5083" />

### Resetting competencies of a learning plan

We can reset all competencies of a learning plan: this will reset the value of rating but the evidences will be kept.

We can also make a reset on single competency.
<img alt="image" src="https://github.com/user-attachments/assets/3dbbb590-7d28-47c5-ba3e-97e879b6d2d8" />
<img alt="image" src="https://github.com/user-attachments/assets/49395f3b-6b10-400d-aa95-d85290233276" />

### Bulk rating in competencies for all users learning plans of learning plan template

This feature allows to rate competencies for all users learning plan of learning plan template.A scale value can be chosen for each competency. Note that rated students won't be impacted : to force ratings, tick "Force rating of users already rated" option. The ratings will take effect in the next passage of the CRON.

<img alt="image" src="https://github.com/user-attachments/assets/c1aa44c9-6637-46b8-9677-5028db5a8916" />

### Report tab

It shows ratings in courses in a table display, that can be filtered by competency, course name or/and scale value.

<img alt="image" src="https://github.com/user-attachments/assets/bd6039d6-6bfa-4d73-907c-907540601549" />

# New features for lpmonitoring v1.4

### Summary tab

It shows ratings in courses in a summarized table display for scale values, where competencies are grouped by parent competency,

<img alt="image" src="https://github.com/user-attachments/assets/9e2776b1-12b3-4347-b1d1-7bbe2ab855f1" />