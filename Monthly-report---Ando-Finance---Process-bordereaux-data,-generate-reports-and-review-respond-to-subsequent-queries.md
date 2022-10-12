Ando finance receives bordereaux data as below:

•	Premium over multiple CSV files (broker/non broker CSV).

•	Claims in an Excel file (Chris Potter).

•	Receivables in a CSV file. (CAV from Ando)

An SSIS package was developed that loops through the folder and extracts data for files respectively (7 policy csv files, 1 receivable CSV file, 1 claims Excel file).




1) Files are delivered in Ando SFTP and file operations task copies it to folder below:
\\csxprdfs03\Departments\Hollard Business Partners\Projects & IT\IT DW & Finance\Data Warehouse\DW Support\New Partners\20160404_Ando\5_bordereaux_reports\2022-23

2) There is a claims file that is delivered by Hollard Actuary team (Chris Potter). This sent to [@ Tony Boon](https://dev.azure.com/HollardInsuranceRetail/Technology/_workitems/edit/76980?src=WorkItemMention&src-action=artifact_link) via email.
![image](https://user-images.githubusercontent.com/113661608/195227611-5909baed-75e7-46af-9fe7-70c3946d683d.png)




3) The load files should be copied to below folder:
[\\CSXDEVHWDW01\DataWarehouse\HIF-Wholesale\UAT_UPLOAD\Ando_bordereaux](file://csxdevhwdw01/DataWarehouse/HIF-Wholesale/UAT_UPLOAD/Ando_bordereaux)


5) Open below SSIS package and Set as start-up package and execute. 

EXTRACTION\hif_dts_extract_Ando_bordereaux.dtsx


![image](https://user-images.githubusercontent.com/113661608/195227641-659c6b2f-7b1c-41e8-86a8-f8740b4724a2.png)





Update file load summary and sent out email notification

![image](https://user-images.githubusercontent.com/113661608/195227670-0690003b-502c-4234-ab6f-6ba2f9ac9390.png)
![image](https://user-images.githubusercontent.com/113661608/195227678-7e275ff2-9415-42fe-8996-2e5b6e1e8512.png)



EXEC SQL- Populate bordereaux tables

![image](https://user-images.githubusercontent.com/113661608/195227703-c1dce20c-54b6-410e-b4e7-522ebf2a71ba.png)





6) Process above sends out an email to nominated emails.
![image](https://user-images.githubusercontent.com/113661608/195227731-a831d619-77f3-4b2b-95ab-ba8d33456291.png)



7) Forward this email above to Finance team for sign-off to ensure the measures read from the CSV file are as expected

8) Await for sign off from Finance.

9) Last step is to run a query below to produce the final datasets and then manually copy over to Excel files below with various tabs setup with pre-defined pivots. 


Query : 	analysis_debtor_report_v2.sql
Excel files : 	Ando_finance_bordereaux_by_treaty_MM_YYYY
rpt_fin_policy_snapshot_receivable_hollard_MM_YYYY
7) Forward this email above to Finance team for sign-off to ensure the measures read from the CSV file are as expected

8) Await for sign off from Finance.

9) Last step is to run a query below to produce the final datasets and then manually copy over to Excel files below with various tabs setup with pre-defined pivots. 


Query : 	analysis_debtor_report_v2.sql


Excel files : 	
Ando_finance_bordereaux_by_treaty_MM_YYYY

rpt_fin_policy_snapshot_receivable_hollard_MM_YYYY


![image](https://user-images.githubusercontent.com/113661608/195227782-9ea6a8cd-73d0-47eb-8efc-8d207d9490b2.png)




Data is refreshed to update the pivots and copied over for review and analysis by finance team.



10) Forward this email below to Finance team for sign-off to ensure the measures read from the CSV file are as expected 
![image](https://user-images.githubusercontent.com/113661608/195227804-c938c3f7-bb00-4846-87ad-1828afd77e33.png)

![image](https://user-images.githubusercontent.com/113661608/195227812-7e595a54-75b9-4492-b73a-ddf4c0535558.png)

![image](https://user-images.githubusercontent.com/113661608/195227821-955e7754-5e89-4343-a494-ebdd8e6c66f2.png)






