This page describes step by step how to create and send your first custom email. Basically there are just 2 simple things to do:

[1. Create a new custom template](/rtebar/dynamics-custom-emails/wiki/How-to-send-your-first-email#1-create-a-new-custom-template)

[2. Send an email using your new custom template](/rtebar/dynamics-custom-emails/wiki/How-to-send-your-first-email#2-send-email)

>The next documentation is based on the solution sample **DXTools Custom Emails Sample**, which can be found in the **[Releases](https://github.com/rtebar/dynamics-custom-emails/releases)** section.

# [[1. Create a new custom template|1-create-custom-template]]
Create a new Global Email Template. Out of the box, this template is not linked to any CRM entity, so that initially you can only used users dynamics attributes.

![Dynamics Global Email Template option](https://ramontebar.files.wordpress.com/2017/08/dxtools-crm-global-template.png)

However, we are going to use a small trick to add dynamics attributes from our custom entity: 

**{attribute_logical_name}**

Exactly, basically we are going to mark the logical attribute name with curly brackets. 
Let's have a look at this example:

![Dynamics Global Email Template content](https://ramontebar.files.wordpress.com/2017/08/dxtools-sample-payment-email-template-20141219.png)

In this example, we are assuming the **custom entity Payment (dxtools_payment)** will be our main entity. This way, **{dxtools_paymentreference} is an attribute** of the same that will be replaced dynamically based on the payment record given as an argument later on.

## Template's Attachments
As part of the template, it is a good practice to attach the files you will send with your emails later on.

![Dynamics Global Email Template attachments](https://ramontebar.files.wordpress.com/2017/08/dxtools-sample-payment-template-attachments.jpg)

# [[2. Send an email using your new custom template|2-send-email]]
You have a couple of options to send your custom email, choose the one that fits better in your development:

## 2.1 Using our Custom Workflow Activity "Create Custom Email"
The solution provides the custom workflow activity "Create Custom Email" which can be used from any CRM process (Workflow, Action, Dialog). See "New Payment Received" workflow in the sample solution.

![Custom Workflow Activity](https://ramontebar.files.wordpress.com/2017/08/dxtools-custom-workflow-activities.jpg)

Create Custom Email workflow activity parameters:

![Custom Workflow Activity parameters](https://ramontebar.files.wordpress.com/2017/08/dxtools-create-custom-email-activity.png)

### Parameters:
* **Email Template Name:** Name of the CRM email template to be used
* **Sender Email Address:** Email address of the user or queue which is sending the email (From)
* **To Recipient Record URL:** Record URL of the CRM record which is going to receive the email. It must be an CRM emailable entity.
* **Email Regarding Record URL:** Record URL of the CRM record which is going to be set as the regarding object of the email. It must be an entity suitable for activities.
* **Record Context URL:** Record URL of the CRM record which is going to be used to populate the values of the dynamics attributes of our custom template. This is considered the main entity type.
* **Attachments:** file names separated by comma. They must be template attachments in CRM. Notice the benefit of this solution is that **you could use attachments from different templates in the same email**.
* **Allow Duplicate Attachments:** Two or more different files with the same name could be in different templates. If you want to attach all of them, set this flag to **True**, otherwise set it to **False**. Using the second option, an exception will be thrown indicating the duplicate file and its templates. This can be useful to control unique version of attachments across different templates.
* **Only Use Attachments in Template:** Two or more different files could be in different templates with the same file name. In this case, you may just want to use the one attached in your corresponding template,

## 2.2 Using our action "Send Custom Email"
The next action create and send a custom email using the custom workflow activity previously described. Its **arguments** are basically the same as the "Create Custom Email" workflow activity, with **the benefit that it allows multiple recipients**
(_EntityCollection_):

![Custom Action](https://ramontebar.files.wordpress.com/2017/08/dxtools-send-custom-email-action.png)

Because it is an action, it can be triggered from different context using the CRM SDK Web Services (e.g. JavaScript, plugins, custom applications, etc). In the source code, you can find the corresponding request type which has been generated using crmsvcutil.exe.

![Custom Action Request Message](https://ramontebar.files.wordpress.com/2017/08/dxtools-send-custom-email-action-request.png)


