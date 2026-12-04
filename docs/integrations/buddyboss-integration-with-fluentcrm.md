---
title: "BuddyBoss integration with FluentCRM"
description: "Import BuddyBoss members into FluentCRM by member type or group, and tag users automatically when they get a profile type or join or leave a group."
slug: "buddyboss-integration-with-fluentcrm"
category: "integrations"
order: 0
---

# BuddyBoss integration with FluentCRM
BuddyBoss is a very popular open-source solution for building online communities within no time! FluentCRM's BuddyBoss Integration allows you to import your BuddyBoss members, view people's BuddyBoss groups, and segment them by lists and tags. You can also create email campaigns, sequences, and tag-based automation to automate email marketing for your online community that's powered by BuddyBoss.

>[!Note]
> This feature requires **FluentCRM Pro**. [See what's included →](/how-to-install-upgrade-and-activate-license)

### Importing BuddyBoss members

Importing your BuddyBoss members is easier with FluentCRM’s contact importing system. First, go to your FluentCRM dashboard and hit the **Import** button. This brings up a contact import pop-up from where you can choose **BuddyBoss** as the source of your import and click **Next**.

![buddyboss contact import](/integrations/buddyboss-integration-with-fluentcrm/oYf9NveZb0DM_Plsv-cQBcrSggoL_P3C-S-DahnmT7HTwky8KgMp8B36dG5_N9ftyh89nYbbNFbwbN1yf9VpAhMBBodw6etp833knRch64HNSyOtZTeH4YK6B0fO7yh_3rgBh2QO-s1600.png)

In the next step, choose whether you want to **Import By Member Type** or **Import By Member Groups**. You’ll be also required to select **BuddyBoss Member Type**/**Group** depending on your selection. Make sure to select FluentCRM tags that you want to apply.

![buddyboss contact import](https://lh3.googleusercontent.com/UE2SWHbwUHEorW9ucmmoW_wjIhgfkS7aRNscdIc3rNyiXvPRuOYAViI7npdu8H1YyRsTwvQRfkfBZBqGVO4DO3knMuHuSDZiT3C5sklGSOixii2PZoHTQIsQeEM1Mbd4h6ytmqf_=s1600)

In the next step, FluentCRM will import all your BuddyBoss contacts. You can also Apply Lists and set the subscription status of these contacts.

![buddyboss contact import](/integrations/buddyboss-integration-with-fluentcrm/_2mpuFD0k8HuxbUnVupfjLqomXXrEeMpb_B05FN4yG2IcgUXsFke9IXxWQh49EogtN6T80tC8qh0KJUXydojDuHkey5ZbitXDSLgCUQ-Hh6cIQp9eqeeyOTI1MSTO4qG-us4go3I-s1600.png)

If you have any automation running for the tags you applied to the new contacts you can also disable any list/tag-based automation by keeping the **Do Not Trigger Automations (Tag and List Events)** radio button checked.

### **Contact Segmentation**

FluentCRM also helps you set up automated tagging for BuddyBoss **Profile Types** and **Groups**. This simply means you can set up tagging while you’re editing a BuddyBoss profile type or group and contacts will get that tag without you even doing anything!

**Pro-Tip**: You can [set up automation funnels](/introduction-to-fluentcrm-automation) with the Tag Trigger to automate emails for new contacts.

#### **Setting up tags in a BuddyBoss profile type:**

BuddyBoss allows for creating multiple profile types for the audience. While creating or editing a profile type, you’ll notice FluentCRM metabox as we’ve shown in the below screenshot:

![buddyboss profile type tagging ](/integrations/buddyboss-integration-with-fluentcrm/p5u_F7Mjei69o37jXsX07Lpc51o0eDrRq5FnrQ4igmExVqzgi4s_Dd2UVmgQsX6MY1GEaQ7llVii_lsgr3w2fLUCkdfDe0e9aXpHhqVahAykA8uKNERyUTxhL8twDJ6a7U9JWwTM-s1600.png)

From here, you can set the tags to apply when the system found a user with the specified profile type. You can also enable the checkbox to remove the tags when a user leaves the profile type.

#### **Setting up tagging for BuddyBoss group** members

BuddyBoss also allows users to create groups. You can set up automated tagging for BuddyBoss group members. Upon setting up, new group members will get the tags you’ve specified. For setting up tagging for new BuddyBoss group members, you’ll see a FluentCRM metabox as shown below:

![buddyboss group tagging](/integrations/buddyboss-integration-with-fluentcrm/5X-eMfaYWVLQAiWqLzJYdqHV6rZoXZmztY2cfdsZ0K0w3ccCnCI6uUnj-R9VoSPnax6jWK8_rwiUWR6QoO-04JC8tVS-TqY05-A0pMsEGr9rDS63uWwsROH2tCY6LXxCCtySyw-b-s1600.png)

On this metabox, you can set tags to apply when members join the group and you can also enable the checkbox to remove tags on group leave.

Essentially, such flexible tagging means you can start creating email campaigns and [set up email marketing automation funnels](/introduction-to-fluentcrm-automation) by selecting FluentCRM’s tag applied and tag removed [triggers](/fluentcrm-automation-triggers).