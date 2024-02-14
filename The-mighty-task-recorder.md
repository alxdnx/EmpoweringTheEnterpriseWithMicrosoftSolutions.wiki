# Table of contents

- [Create a task recorder file to use as a guide for users or developers](#create-a-task-recorder-file-to-use-as-a-guide-for-users-or-developers)
- [Upload task recorder to LCS via the BPM user interface](#upload-task-recorder-to-lcs-via-the-bpm-user-interface)


# Create a task recorder file to use as a guide for users or developers

As the task recorder will track all your clicks in the user interface once start it, it is recommended to always start the task recorder from the **Home** page in D365. Once there, to create a task recorder click on the Settings icon in D365.
Click on Task recorder.
Click on Create recording.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/866f9ac7-5f25-4d6f-adf0-d23414aad470)

To name recorder consider that business process methodologies favor the use of verbs in infinitive forms to describe the action to perform, for example:

- Create general journal.
- Create and post free text invoice.
- Pay vendor invoice.

This is particularly important if you plan to use the Lifecycle Services Business Process Modeler to document your business processes.

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/daad56d3-1909-47db-93fc-e33b196ea853)

Once all the steps are recorded, a best practice is to go back to Home and Stop the recording.
 
![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/ac6fb9a7-3e0c-4638-bad6-fc357f37f395)

At that point you will be asked to save the file, and you will have the following options:

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/3e08a661-f5da-4921-82f8-ccfee842b5bd)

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
