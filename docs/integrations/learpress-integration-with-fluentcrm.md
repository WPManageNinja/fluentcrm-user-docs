---
title: "LearnPress integration with FluentCRM"
description: "Import LearnPress students into FluentCRM by course, tag them on enrollment, course or lesson completion, and filter contacts by completed lessons."
slug: "learpress-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# LearnPress integration with FluentCRM

LearnPress is one of the most popular LMS plugins for WordPress. If you have created an eLearning course platform on WordPress using LearnPress, FluentCRM can help you automate your course marketing with activity monitoring contact segmentation, email marketing, and many more. Follow this simple guide to learn how to automate these tasks with FluentCRM!

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

### Importing LearnPress Contacts

Importing your LearnPress students is easier with FluentCRM’s contact importing system.

First, go to your **FluentCRM dashboard > Contact** section and hit the **Import** button. This brings up a contact import pop-up from where you can choose **LearnPress** as the source of your import and click **Next**.

![learnpress contact import](/integrations/learpress-integration-with-fluentcrm/importing-contact-1.webp)

In the next step, map your courses and associate **FluentCRM tags**. From the dropdown options, select the **LearnPress courses** and assign the corresponding **FluentCRM tags** to segment and manage your contacts effectively.

![learnpress contact import](/integrations/learpress-integration-with-fluentcrm/importing-conatct-2.webp)

In the next step, FluentCRM will import all your LearnPress contacts. You can also Apply Lists and set the subscription status of these contacts. If you have any automation running for the tags you applied to the new contacts you can also disable any list/tag-based automation by keeping the **Do Not Trigger Automations (Tag and List Events)** checkbox checked.

### Contact Segmentation

FluentCRM lets you capture your LearnPress students as leads and lets you tag contacts based on course enrollment and course completion.

#### Setting up tags on LearnPress course enrollment and course completion

In order to capture and apply tags based on course enrollment and course completion, go to edit your LearnPress course and scroll down to **FluentCRM Settings**. Then, select the tags you want to apply when course enrollments and course completions happen.

![learnpress course enrollment and course completion tagging on fluentcrm](/integrations/learpress-integration-with-fluentcrm/conatct-segment-3.webp)

#### Setting up tags on LearnPress lesson completion 

You can also tag students as they finish individual lessons. Edit a LearnPress lesson and scroll down to the **FluentCRM Settings** metabox, as shown below:

![learnpress lesson completion tagging on fluentcrm](/integrations/learpress-integration-with-fluentcrm/image-6.webp)

On this metabox, select the tags in **Apply Tags on Lesson Completion** to apply when a student completes the lesson.

Essentially, such flexible tagging means you can start creating email campaigns and [set up email marketing automation funnels](/introduction-to-fluentcrm-automation) for your LearnPress students by selecting FluentCRM’s tag applied and tag removed [triggers](/fluentcrm-automation-triggers).

### Filter by Completed Lessons

>[!Note]
> This filter requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

To reach students who finished a particular LearnPress lesson, or the ones who haven't, choose **Completed Lessons** in the LearnPress group of the Advanced Filter. Select one or more lessons, then choose whether contacts must have completed any of them, all of them, or none of them. The results come straight from LearnPress's own progress records, so they stay current without a re-sync. Read [Completed Lessons (LMS Filter)](/advanced-filter#completed-lessons-lms-filter) for every condition and its behavior.
