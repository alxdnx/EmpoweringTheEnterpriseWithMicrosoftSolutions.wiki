# Table of contents

- [Create a task recorder file to use as a guide for users or developers](#create-a-task-recorder-file-to-use-as-a-guide-for-users-or-developers)
- [Upload task recorder to LCS via the BPM user interface](#upload-task-recorder-to-lcs-via-the-bpm-user-interface)


# Create a task recorder file to use as a guide for users or developers

As the task recorder will track all your clicks in the user interface once start it, it is recommended to always start the task recorder from the **Home** page in D365. Once there, to create a task recorder click on the Settings icon in D365.
Click on Task recorder.
Click on Create recording.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/797a421f-1310-4205-8022-600589c4edfb)

To name recorder consider that business process methodologies favor the use of verbs in infinitive forms to describe the action to perform, for example:

- Create general journal.
- Create and post free text invoice.
- Pay vendor invoice.

This is particularly important if you plan to use the Lifecycle Services Business Process Modeler to document your business processes.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/daad56d3-1909-47db-93fc-e33b196ea853)

Once all the steps are recorded, a best practice is to go back to Home and Stop the recording.
 
![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/ac6fb9a7-3e0c-4638-bad6-fc357f37f395)

At that point you will be asked to save the file, and you will have the following options:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/565f0da1-0508-4aab-9a56-81e784c6779a)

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

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/fb6eb063-9f01-4d10-a725-47b4906c9459)

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/b6b8748b-f8b4-4ad7-b7d3-61ec5ab766a8)


