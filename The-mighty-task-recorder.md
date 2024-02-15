# Table of contents


- [Create a task recorder file to use as a guide for users or developers](#create-a-task-recorder-file-to-use-as-a-guide-for-users-or-developers)
- [Upload task recorder to LCS via the BPM user interface](#upload-task-recorder-to-lcs-via-the-bpm-user-interface)
- [Download task recorder as Word doc from the BPM user interface](#download-task-recorder-as-word-doc-from-the-bpm-user-interface)
- [Play recording as guide](#play-recording-as-guide)
- [Use the task recorder file as a security diagnostics tool](#use-the-task-recorder-file-as-a-security-diagnostics-tool)
- [Use the task recorder file as part of the corporate Business Process Modeler library in Lifecycle Services](#use-the-task-recorder-file-as-part-of-the-corporate-business-process-modeler-library-in-lifecycle-services)
- [Use the task recorder as a help article in D365](#use-the-task-recorder-as-a-help-article-in-d365)
- [Task recorder as a test case, add and execute in a test plan in Azure DevOps](#task-recorder-as-a-test-case--add-and-execute-in-a-test-plan-in-azure-devops)
- [Additional functions](#additional-functions)
  * [Save task recorder as Word doc from D365 user interface](#save-task-recorder-as-word-doc-from-d365-user-interface)
    + [Use D365FO-DevTools free browser plugin to capture screenshots of recordings](#use-d365fo-devtools-free-browser-plugin-to-capture-screenshots-of-recordings)
  * [Upload task recorder to LCS via the D365 user interface](#upload-task-recorder-to-lcs-via-the-d365-user-interface)
  * [Use development placeholder to add notes, look up values and custom descriptions.](#use-development-placeholder-to-add-notes--look-up-values-and-custom-descriptions)
    + [The development placeholder](#the-development-placeholder)
    + [The task recorder context menu ‘Validate’ option](#the-task-recorder-context-menu--validate--option)
    + [Edit mode on steps](#edit-mode-on-steps)

# Create a task recorder file to use as a guide for users or developers

The task recorder is a tool that will _record_ all your clicks in the D365 Finance and Supply Chain user interface, it is a very useful tool that is often overlooked, in this article I will describe the multiple uses it has and how to get most out of it.

Before you start it, it is recommended that you navigate to the **Home** page in D365. Once there, you can follow these steps to get started.

Click on **Task recorder.**

Click on **Create recording.**

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/2ba59500-905c-4f09-8431-3f250430f4c6)

To name recorder consider that business process methodologies favor the use of verbs in infinitive forms to describe the action to perform, for example:

- Create general journal.
- Create and post free text invoice.
- Pay vendor invoice.

This is particularly important if you plan to use the Lifecycle Services Business Process Modeler to document your business processes.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/daad56d3-1909-47db-93fc-e33b196ea853)

Once all the steps are recorded, a best practice is to go back to Home and Stop the recording.
 
![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/ac6fb9a7-3e0c-4638-bad6-fc357f37f395)

At that point you will be asked to save the file, and you will have the following options:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/0b3236a0-8d4d-4652-a55f-eb0a65ceae26)

1. **Save to this PC.** This will create a .AXTR file that can be used as:
   - An upload for LCS to use in the BPM library. This is the only file type that can be uploaded to LCS.
   - A recording security diagnostics tool.
   - An instruction file for a user or developer to use the **Play recording as guide** function.
2. **Save to Lifecycle Services.** If you have a Lifecycle Services Business Process Modeler library created, this will give you the option to save to that library.
3. **Export as Word document.** Will allow you download an unformatted Word document with the steps.
4. **Save as developer recording.** This will create and XML file that can be used as:
   - A recording security diagnostics tool.
   - An instruction file for a user or developer to use the Play recording as guide function.

**WARNING:**  Once you click **Return to main menu** the recording will disappear and you will not be able to recover it, my recommendation is to always Save to this PC first, as this allows you to use all the other options. I will describe how to get a Word document from LCS later in this article.

[Back to top](#Table-of-contents)

# Upload task recorder to LCS via the BPM user interface

Before uploading the file, you will need to have a business process library created in LCS. You can have many libraries for different purposes such as Testing, Training, Standard operating procedures, etc.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/ca7c17a5-25aa-4f6c-9603-bd735c3bbbfd)

Once you open the desired library:

1. Create a new process, add a name and save. You can upload multiple processes at the same time via Excel, but only when creating a new library.
2. You can add **Keywords**, that will used as tags in Azure DevOps. Tags are useful for filtering, I will show you how to use them later on.

It is highly recommended to setup the VSTS sync before starting to create processes and upload task recorder files, the sync is what enables the integration between LCS and Azure DevOps.

1. For this integration to work, both the **VSTS sync** and **Sync test cases** options need to be enabled.
2. **Once enabled do not uncheck the options**, if you reenable them the sync will re-create any test cases with status Closed in DevOps.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/d3ddbc6c-7ac1-4613-889e-7f33f8c8d2ae)

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/b6b8748b-f8b4-4ad7-b7d3-61ec5ab766a8)

Once saved, the work item will be created in Azure DevOps.
1. The Azure DevOps task is created when you create the new process, at this point we still don’t have the AXTR, so no test case exists in LCS yet.
2. The tiny diagram symbol next to the process name on the grid will be shown once you upload an AXTR file or save a Task Recorder file from the D365 user interface, at that point the Test case ID section will show the work item ID from Azure DevOps too.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/31b8d791-7060-4c7c-a3a6-2d034f70b88c)

[Back to top](#Table-of-contents)

# Download task recorder as Word doc from the BPM user interface

Once you have the task recorder file **(.AXTR)** uploaded to the LCS BPM library, you can then download a formatted Word document that will contain a coversheet, security roles that can execute the task and the steps to execute it.
1. Click on the Word **Doc** icon to download

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/60d31202-4f56-435a-beb5-78215118dcd2)

The file will look like this:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/56e8c4da-2507-4ffd-afe7-4335f1ed4547)

[Back to top](#Table-of-contents)

# Play recording as guide

Once you have saved the file, to can open the task recording, either from you PC or from LCS.

In this example, I will open the task recording from LCS:

1. From the **Task recorder** menu, select **Open task recorder as guide.**

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/6112d571-2dca-473f-b5a4-759d8f656946)

2. Select the **Open from Lifecycle Services** option.
3. Click on **Select the Lifecycle Services Library** 

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/a45dec4f-4a5a-499b-9ad1-cca59cec9080)

4. Once you select the library, you will need to find the business process task and click OK.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/85454a2c-7f79-4444-8045-db061ed1cba2)

5. Once the task recorder file is loaded, click Open task guide.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/602ba3a0-00a0-4e5a-8328-55ec7c5c5672)

6. The steps will open on the right pane, but you can also use Start task guide at the bottom which will enable navigation aids.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/6b3871c0-2cdf-4cb2-a8be-0134b10120c6)

7. In this view, the system will guide you step by step and will add a checkmark for every completed step:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/4c54c6b1-148e-40dc-af5b-f2d5acecc643)

[Back to top](#Table-of-contents)

# Use the task recorder file as a security diagnostics tool

Task recorders are also useful to troubleshoot security, especially when customizations are involved.
Since most people working on configuring the system will use the **System administrator** role or a role different than the end user, it’s often difficult to asses what modifications the end user needs to execute a specific task.
By using the task recorder file, you can make it easier for system admins to determine what security changes are needed for a role.

Once you have recorded the file:

1. Go to **System administration > Security > Security diagnostics for task recordings**

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/6bb20fde-3da7-4c00-862c-fa4d3a1a9768)

2. You can open a local copy of your AXTR file, or you can use the LCS BPM library.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/8c6c8b5c-049c-4772-9ea2-5287eea64da2)

3. Once you load the file, you’ll have the option to select a specific user to assess its security based on the recording’s menu items.
4. The system will show you if the user is missing permissions.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/88576a98-60b9-4818-9534-19123900010e)

[Back to top](#Table-of-contents)

# Use the task recorder file as part of the corporate Business Process Modeler library in Lifecycle Services

Task recorder files can be saved to LCS BPM libraries right after creating or by uploading them after the fact from an AXTR file saved to your PC. It is always recommended to save to your PC first, since network or authentication issues may cause you to lose your task recorder file.

Once the file is uploaded to LCS you will notice the **diagram** icon will appear right next to the business process you uploaded it to.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/c601b55e-438c-4d95-aa31-7bcdb874a8d1)

Once the task recorder is in the LCS BPM library, it will be usable as:

- A guide in the D365 FSC user interface.
- A security diagnostics for task recordings file.
- A test case in Azure DevOps – _requires enabling VSTS integration in LCS_

[Back to top](#Table-of-contents)

# Use the task recorder as a help article in D365

Another benefit of the task recorder is to have an easily accessible help article that works in the context of the form you are in D365.

To enable this function:
1. Go to System administration > Setup > System parameters.
2. The first time you open this, you will be asked to authorize connection to LCS.
3. Select the corresponding project under Lifecycle Services help configuration
4. Select the library you want to use for your help files in the Libraries section

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/6dda397e-b0d8-4199-a585-1e2f0ec296c9)

To use the help articles:
1. Navigate to the form where you wish to review the available task guides.
2. Click on the **Question mark** and then select **About.**

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/031660d4-af5e-4e4b-a0cf-7243ffaec166)

3. Once the **About* section, click on the **Question mark** on the top right corner.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/87d290a6-c833-4e43-be1a-ea6351471530)

4. Click on **Task guides**, the list of available task guide based on the form context will appear.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/c45e8fd3-39ff-4db9-b26c-436aacf51605)

5. Click on the desired task guide to see the steps.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/1256eede-a2dc-46ed-a340-aacba1032b9b)

[Back to top](#Table-of-contents)

# Task recorder as a test case, add and execute in a test plan in Azure DevOps

Managing test plans and test cases is always a difficult task, for some companies it can be very difficult to automate testing right away and at the same time managing the plan in Excel is suboptimal. 
Luckily, the integration of LCS and Azure DevOps allows us to leverage the *Task recorder* files to create *test cases.*
Once you have the VSTS sync enabled and your task recorder files uploaded to LCS, the sync will create the test cases and by using query based test suites, you can automatically organize your test plans.

1. VSTS and test cases sync enabled.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/4eb9f5c7-1f2f-4380-be6a-02bb56813265)

2. Task recorder uploaded, the sync creates a work item id and a test case in Azure DevOps.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/b879de29-3d6f-41a8-a1c8-3d6a0b3c33a4)

3. The test case is created in Azure DevOps.
   - Labels added as Keywords in LCS will show in the test case, we can use these labels to build our test plans.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/6e7212a6-c353-402b-b3fa-5096c4aaf893)

4. Create a new test plan in Azure DevOps.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/956edc29-8b9f-47e0-968d-92e66049bd72)

5. Add a *Query based suite* to your plan.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/4b828a01-9dc0-4929-a4ad-720a5849b0ac)

6. In the query, add the following filters:
   - Add a filter to use the *LCS:TestPlan1* I used as keyword to tag the test case in the LCS BPM library.
   - Add a filter to only show work item type <In Group> *Microsoft.TestCaseCategory* .
   - Run query to validate.
   - Click on *Create Suite.*

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/b6364de4-d0fe-43b5-93a9-94db5fbfccc4)

7. The test case is now in your Test Suite and Test Plan, any following test case that is tagged with the same *LCS:TestPlan1* tag will be automatically added to the suite.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/f9385169-45c2-4024-a009-bc86fcd6d02e)

8. Once you have the test case create you can run it as many times as you want, and reuse it in other test plans, the execution history will be saved in Azure DevOps.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/c2235030-665b-44be-a4cf-219f37a5e08b)

9. Running for web application will open a pop up window that users can have to follow along during testing, they can add notes, screenshots and create bugs directly from that pop up.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/f0e2f084-2863-4b24-9b7e-c2dd22bc948a)

10. Outcomes can be saved from the header or from each step.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/0cd37762-1e2e-4c37-afe0-4da5ffdd8ec4)

11. As execution gets underway, you can monitor outcomes in the *Progress report.*

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/caf3f2e8-5e07-4f7b-8f88-bf1c4ea87f33)

[Back to top](#Table-of-contents)

# Additional functions
## Save task recorder as Word doc from D365 user interface

Right after you finish creating a task recording, on *Export as Word document.*

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/05fa78a8-fe49-4cba-8cf6-77c5b4b7696d)

The system will generate a Word file and it will still allow you to select other option to save. _It is recommended to save the AXTR and the Word file, especially if you have the D365FO-DevTools plugin that adds screenshots to the file automatically._

The output will be a plain Word document *(with screenshots if you have the plugin described below)*

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/f6d79176-9c17-4852-81ee-cf15f9975c5e)

### Use D365FO-DevTools free browser plugin to capture screenshots of recordings

This method only works when saving your task recorder file directly after creating to a Word document.
You must install the plugin in Chrome or Edge from https://chromewebstore.google.com/detail/d365fo-devtools/klpaihnmefppdfjmodipinghakkemlkg

This will enable the *Capture screenshots* option

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/68eefa7b-6801-4dec-b909-056168f6d49a)

## Upload task recorder to LCS via the D365 user interface
I do not recommend using this option for 2 reasons:
1. Connection to the LCS BPM library can be very slow.
2. If your network drops or there’s a timeout, you will lose your recording.

Nevertheless, if you prefer to use this method, this is how you can save the file to the LCS BPM library directly from D365.
1. Click save to *Lifecycle services.*

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/facd8bb9-605a-4ff3-bcbf-42491b818370)

2. Select your *Business process library.*

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/227041d5-845b-4e3a-815f-45c93b171436)

3. Select the process you want to save your task on. _This business process node, needs to be previously created in the LCS BPM library_.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/030b19ac-d124-4b2e-bf38-abace73c2315)

4. Once done, you will receive a notification that it has saved.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/e57d857a-69c9-487e-8ace-35872c96093e)

## Use development placeholder to add notes, look up values and custom descriptions.
As your go through your recording process, you can use the following tools to add context, comments, change and specify values in the steps:

### The development placeholder

You can add a development placeholder after any task:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/9bbe0b29-9c80-4a10-8389-c4b61d5661af)

The field *Name* will actually show in the test case steps in *Azure DevOps*, the comment will not, but it will still be saved in the XML and Word Document format file.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/80660f27-ae83-4073-95b4-aea259508f9f)

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/11577bbd-1985-4c4c-8e8a-662ca91a73b4)

### The task recorder context menu ‘Validate’ option

While recording, you can right click in any field to display the *Task recorder* context menu.

From here you can drill down to the Validate > Current value option which will add a step, specifying the current value of the field. This is useful when you want this explicitly called out in the task recorder file.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/5107ae4f-0e38-4dca-b35b-60fec4e00d57)

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/62c0cc4e-dc7c-47d3-bf49-a96f59819a1e)

### Edit mode on steps

In some steps, you can also modify the standard description to a custom one, by clicking on the pencil icon to right of the step name.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/3a33a0a2-9780-4033-8554-f7677f5afb65)

In this example, the word _Page_ is changed to _Form_:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/be26cd2b-fa65-4b26-8621-4454e547d7b6)

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/0f97d50a-d281-460e-a2a2-660ce6e48bf3)

[Back to top](#Table-of-contents)

# Final thoughts and things to consider

*Session time out* 

Depending on your session settings, if you timeout you will lose your task recording, so be sure to complete it and save it while your session is active.

*Truncated descriptions*

When using the developer placeholder option, the test case will truncate the Name field, which is the description of the step to 32 characters when syncing to Azure DevOps, so try to keep those descriptions brief, you can also add many placeholders if you need a longer description.

*Size of task recordings*

As a rule of thumb, task recorders under 30 steps are better as they’re easier to record and manage, if you make a mistake that would need for you start over you will lose less work. Some mistakes can be fixed while you are recording, such as deleting steps for _misclicks_, but if you encounter a system error during the recording you will need to start over.



























