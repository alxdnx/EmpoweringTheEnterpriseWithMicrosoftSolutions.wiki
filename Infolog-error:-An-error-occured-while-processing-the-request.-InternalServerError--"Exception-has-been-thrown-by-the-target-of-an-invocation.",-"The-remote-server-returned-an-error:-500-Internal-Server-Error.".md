**Error**

After certain events like a Point in Time restore or System Update, the Financial Reports under General ledger > Inquiries and reports > Financial reports may show the following error:

**Infolog error: An error occured while processing the request. (InternalServerError) <"Exception has been thrown by the target of an invocation.", "The remote server returned an error: (500) Internal Server Error.">**

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/f6ead7ed-92c1-4c51-83fc-82420a671656)

**Possible solution**

The Financial Report Designer (originally Management Reporter) datamart needs to be reset.

Start a D365 session from an Edge browser

Navigate to General ledger > Inquiries and reports > Financial reports

Select any report and click Edit

The Financial report designer will begin downloading

Login and wait for the designer to open

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/b76ec6c3-c213-4234-a74a-96bf40f13fc2)

Once open, go to Tools > Reset data mart

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/dc1c4d03-27b4-4e66-9e3b-1624990b14e3)

Select Reset Data Mart and Reason Database restore and click OK

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/a8bb7fb7-64a8-41de-8997-568dd18ba7e7)

Once finished you will get confirmation the reports can be generated.
