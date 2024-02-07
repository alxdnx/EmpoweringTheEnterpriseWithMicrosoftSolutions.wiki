**Error**

After certain events like a Point in Time restore or System Update, the Financial Reports under General ledger > Inquiries and reports > Financial reports may show the following error:

**Infolog error: An error occured while processing the request. (InternalServerError0 <"Exception has been thrown by the target of an invocation.", "The remote server returned an error: (500) Internal Server Error.">**

**Possible solution**

The Financial Report Designer (originally Management Reporter) datamart needs to be reset.

Start a D365 session from an Edge browser

Navigate to General ledger > Inquiries and reports > Financial reports

![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/d0529e2e-1f81-42c4-ab46-7a1ce2e3faed)

Select any report and click Edit

The Financial report designer will begin downloading

Login and wait for the designer to open

Once open, go to Tools > Reset data mart
![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/68dd5313-425d-4bc5-90d5-923fd5e22fbf)


Select Reset Data Mart and Reason Database restore and click OK
![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/a8bb7fb7-64a8-41de-8997-568dd18ba7e7)

Once finished you will get confirmation the reports can be generated.


![image](https://github.com/alxdnx/EmpoweringTheEnterpriseWithMicrosoftSolutions/assets/159359662/327cc10b-de7c-4c80-ba09-aac6d65afb16)
