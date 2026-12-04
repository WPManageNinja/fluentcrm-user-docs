---
title: "FluentBoards integration with FluentCRM"
description: "Start FluentCRM automations when a contact is added to a FluentBoards task or a task changes stage, and create tasks or boards from templates as actions."
slug: "fluentboards-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# FluentBoards integration with FluentCRM

[**FluentBoards**](https://fluentboards.com/) is the team-collaboration and project-management plugin from the WPManageNinja family. With the [**FluentCRM**](https://fluentcrm.com/) integration, your CRM can react to project activity in FluentBoards, such as contacts added to tasks and tasks moving between stages. Your automations can also create tasks and boards for you.

In this article, you'll learn how to connect FluentBoards with FluentCRM and which automation building blocks become available once both plugins are active.

## Connecting FluentCRM with FluentBoards

The integration loads automatically whenever both plugins are active. There is no API key or third-party connector to configure.

1. Make sure **FluentCRM** (free or Pro) and **FluentBoards** are installed and activated.
2. In WordPress, go to **FluentCRM > Settings > Integrations**.
3. Confirm that **FluentBoards** appears in the list with an **Active** badge.

>[!Note]
> FluentCRM Free is enough to automate FluentBoards workflows. The **Create Board from Template** action needs **FluentBoards Pro**.

## Automation triggers for FluentBoards

To set up automation for FluentBoards, go to **FluentCRM > Automations**, click **+ New Automation**, and select the **FluentBoards** category in the trigger list.

The available triggers are:

-   **Contact Added to Task** - Starts when a contact is added to a task. In the trigger settings, choose one or more boards in **Select Board**. Use it for "you have a new task" emails or to tag the contact.
-   **Stage Changed** - Starts when a task linked to a CRM contact moves to another stage. In the trigger settings, choose the **Select Board**, then the **From stage** and **Target stage**. Use it to drive status-change notifications.

## Automation actions for FluentBoards

Click the **+** between any two automation steps and choose **FluentBoards** under **Add Action / Goal**. The available actions push CRM activity back into FluentBoards:

-   **Create Task** - Creates a task on the board and stage you pick in **Select Board & It's stage**. Set **Created by**, **Assign to**, a **Task Title**, **Due Date**, **Description**, and **Select Priority**. You can create the task from scratch or from a template.
-   **Create Board from Template** - Creates a new board from one of your board templates, with the **Board Title** you set. This action needs **FluentBoards Pro**.

## Contact profile

Open a contact in FluentCRM and look for the **FluentBoards** tab on the profile. It shows the FluentBoards data connected to that contact.

## Use cases

-   **Task assignment notice:** Trigger on **Contact Added to Task** and send an email with the task details, then apply a tag like *Active Contributor*.
-   **Stage-change update:** Trigger on **Stage Changed** with **Target stage** set to your "Done" stage, then send a thank-you or follow-up email.
-   **Kick off a project:** After a customer completes a purchase, use **Create Board from Template** to spin up their onboarding board, then **Create Task** for the first step.
