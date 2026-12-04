---
title: "LMS Conditionals"
description: "Split FluentCRM automation paths by course and membership status in LifterLMS, LearnDash, and TutorLMS using the LMS conditionals described on this page."
slug: "lms-conditionals"
category: "automation-funnels"
order: 0
---

# LMS Conditionals

FluentCRM provides several **[Conditionals](/conditional-automation-actions)** for **LMS** (Learning Management System) platforms like **LifterLMS**, **LearnDash**, and **TutorLMS**, allowing you to create conditional checks and take alternative [Actions](/primary-automation-actions) based on those set conditions.

This article will provide detailed information about all **LMS** **Conditional Actions** of **FluentCRM Automation**. 

> **Remember**, to use these **LMS** **Conditionals** you must install and activate all the **LMS Plugins** in your website. Additionally, learn the detailed integration process of [LifterLMS](/lifterlms-integration-with-fluentcrm), [LearnDash](/learndash-integration-with-fluentcrm), and [TutorLMS](/tutorlms-integration-with-fluentcrm) with FluentCRM.

> **Note:** Conditional support is currently available for **LifterLMS**, **LearnDash**, and **TutorLMS**. [LearnPress](/learpress-integration-with-fluentcrm) and other LMS platforms do not have dedicated conditional blocks. Conditional support for additional platforms is planned for a future release.

## All LMS Conditionals

To learn how you can use all the **LMS Conditionals** in your FluentCRM, follow the steps with screenshots below –

First, go to the **Automation** section from the **FluentCRM Navbar**, and open your **desired** **Automation** by clicking on its title. Or, create a new one by clicking the **+ New Automation.** 

![Open a desired automation or create new one](/automation-funnels/lms-conditionals/lms-condition-1.webp)

> To learn the process of creating a new automation funnel, read this [Documentation](/automation-editor).

For example, I opened the **List Applied** automation funnel to explain all the **LMS Conditionals**.

Now, click the **Plus Icon** or hover over it and click the **Conditional Action** option to view all the **LMS Conditionals**.

![Click the plus icon or conditional action option](/automation-funnels/lms-conditionals/lms-condition-2.webp)

>[!Note]
> The **Check Condition** block requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

Then, the **Check Condition** settings slide in from the right side of the screen.  
The explanation of the following settings is given below:

-   **Internal Label**: Here, a **Name** for the Action will be automatically added so you can easily find it later. You can change it that suit your needs.

-   **Internal Description**: A **description** **of the action** will also be automatically added as a Subtitle. You can also change it suit to your needs.

-   **Add Property**: To add a new condition/s, always click this **Add Property** button. And, to delete any existing condition, always click the **Trash Icon**.

-   **\+ OR Button**: To add condition/s against any existing condition/s, always click the **+ OR** button. Then, the process of adding conditions here is also the same.

Once you are done, click the **Save Settings** button to save all your changes.  
You can also **Delete** the action by clicking the **Trash** **Icon** if needed.

<!-- TODO(screenshots): lms-condition-3.webp is outdated: the Check Condition settings now open in a drawer from the right, with an Internal Label field and an Add Property button. Retake. Update later. -->
![Check condition page with settings options 4.08.39 pm](/automation-funnels/lms-conditionals/lms-condition-3.webp)

Once you click the **Add Property** button, you will get all the **LMS Properties** to set the **Parameter** based on the Active LMS Plugins on your site. For example:

1.  LifterLMS
2.  LearnDash
3.  TutorLMS 

> To learn the full process of creating a conditional action, read this full [Documentation](/conditional-automation-actions).

![All LMS conditionals](/automation-funnels/lms-conditionals/lms-condition-4.webp)

**A detailed explanation of the Properties mentioned above is given below –** 

#### 1\. LifterLMS

> To get all the options for LifterLMS, **Syncing** it with **FluentCRM** is **mandatory**. Until you sync, the group reads **LifterLMS (Sync Required)**.  
> Follow the process shown in the screenshot below to learn how to Sync LifterLMS –

First, go to **Settings** from the **FluentCRM** **Dashboard**, open the **Integration** **Settings**, and click the **Sync LifterLMS Students** button under the **LifterLMS** tab.

![LifterLMS syncing process](/automation-funnels/lms-conditionals/lms-condition-5.webp)

Once you synced, you will get a wide range of **Options** based on the **LIfterLMS** property to set the desired **Parameter** for your condition. These are: 

-   Enrollment Courses
-   Course Completed
-   Enrollment Memberships
-   Last Enrollment Date
-   First Enrollment Date
-   Enrollment Categories
-   Enrollment Tags

#### 2\. LearnDash

LearnDash also needs a sync. Until your LearnDash students are synced, the group reads **LearnDash (Sync Required)** and the date, category, and tag options are disabled.

Here you will get a wide range of **Options** based on the **LearnDash** property to set the desired **Parameter** for your condition. These are:

-   Enrollment Courses
-   Course Completed
-   Enrollment Groups
-   Last Enrollment Date
-   First Enrollment Date
-   Enrollment Categories
-   Enrollment Tags

#### 3\. TutorLMS

Here you will get a wide range of **Options** based on the **TutorLMS** property to set the desired **Parameter** for your condition. These are:

-   Course Enrollment
-   Course Completed
