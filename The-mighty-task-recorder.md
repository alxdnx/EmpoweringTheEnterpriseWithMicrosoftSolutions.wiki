# Table of contents

- [Create a task recorder file to use as a guide for users or developers](#create-a-task-recorder-file-to-use-as-a-guide-for-users-or-developers)
- [Upload task recorder to LCS via the BPM user interface](#upload-task-recorder-to-lcs-via-the-bpm-user-interface)
- [Download task recorder as Word doc from the BPM user interface](#download-task-recorder-as-word-doc-from-the-bpm-user-interface)
- [Play recording as guide](#play-recording-as-guide)
- [Use the task recorder file as a security diagnostics tool](#use-the-task-recorder-file-as-a-security-diagnostics-tool)
- [Use the task recorder as a help article in D365](#use-the-task-recorder-as-a-help-article-in-d365)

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

# Download task recorder as Word doc from the BPM user interface

Once you have the task recorder file **(.AXTR)** uploaded to the LCS BPM library, you can then download a formatted Word document that will contain a coversheet, security roles that can execute the task and the steps to execute it.
1. Click on the Word **Doc** icon to download

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/60d31202-4f56-435a-beb5-78215118dcd2)

The file will look like this:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/56e8c4da-2507-4ffd-afe7-4335f1ed4547)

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

#Use the task recorder file as part of the corporate Business Process Modeler library in Lifecycle Services

Task recorder files can be saved to LCS BPM libraries right after creating or by uploading them after the fact from an AXTR file saved to your PC. It is always recommended to save to your PC first, since network or authentication issues may cause you to lose your task recorder file.

Once the file is uploaded to LCS you will notice the **diagram** icon will appear right next to the business process you uploaded it to.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/c601b55e-438c-4d95-aa31-7bcdb874a8d1)

Once the task recorder is in the LCS BPM library, it will be usable as:

- A guide in the D365 FSC user interface.
- A security diagnostics for task recordings file.
- A test case in Azure DevOps – _requires enabling VSTS integration in LCS_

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






