# Table of contents

- [Create a task recorder file to use as a guide for users or developers](#create-a-task-recorder-file-to-use-as-a-guide-for-users-or-developers)
- [Upload task recorder to LCS via the BPM user interface](#upload-task-recorder-to-lcs-via-the-bpm-user-interface)


# Create a task recorder file to use as a guide for users or developers

As the task recorder will track all your clicks in the user interface once start it, it is recommended to always start the task recorder from the **Home** page in D365. Once there, to create a task recorder click on the Settings icon in D365.
Click on Task recorder.
Click on Create recording.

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

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/62a1513c-00ac-4835-bfeb-af4c14a6754e)

5. Once the task recorder file is loaded, click Open task guide.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/602ba3a0-00a0-4e5a-8328-55ec7c5c5672)

6. The steps will open on the right pane, but you can also use Start task guide at the bottom which will enable navigation aids.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/6b3871c0-2cdf-4cb2-a8be-0134b10120c6)

7. In this view, the system will guide you step by step and will add a checkmark for every completed step:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/4c54c6b1-148e-40dc-af5b-f2d5acecc643)

# Use the task recorder file as a security diagnostics tool


