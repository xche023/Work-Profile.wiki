Project 17 - Add Accounting Book Dimension to GL Processing and Cube


Tools: SSAS, SQL Server, Excel, SSRS


Finance will soon be posting parallel journals to the IFRS 17 and/or IFRS 4 accounting books in Netsuite. There is another Primary Accounting Book label which could be used (I think for historic data). The example presented by Netsuite showed 3 pair postings by accounting book. We need to add this dimension to the GL cube so finance can filter. 



New table:

HIFDW..hif_dim_general_ledger_accounting_book



Description:

Primary Accounting Book

IFRS 17 

IFRS 4 (IFRS 4 is an International Financial Reporting Standard issued by the International Accounting Standards Board providing guidance for the accounting of insurance contracts.)





1. Update the view and add new fields.
Will need to add to Extract/Conform/Delivery and include in views which feed the cube.

![image](https://user-images.githubusercontent.com/113661608/193806372-f31b0769-b9e6-4f35-b20c-b61732cb052d.png)
![image](https://user-images.githubusercontent.com/113661608/193806409-f3b975b3-49f1-48c9-b35e-edb59dd31ba8.png)

2. Update the SSAS Package 
There will also be a need for a second chart of accounts hierarchy. We should make a copy of the existing and update schema so it is ready for when finance supply a structure.



Step1_Add_New_Columns
 
![image](https://user-images.githubusercontent.com/113661608/193806457-8e8c0530-5353-442b-8b13-33892eeca127.png)

Step2_Add_Account_Hierarchy
 
![image](https://user-images.githubusercontent.com/113661608/193806474-c9e14609-715e-4a58-a84b-f3fe03ce0a4c.png)

Step3_Add_New_Attribute_Hierarchy
 
![image](https://user-images.githubusercontent.com/113661608/193806501-f4598e52-f725-4562-b80a-d7da90b01b54.png)

Step4_GL_Cubes_Including_New_Hierarchyns
 
![image](https://user-images.githubusercontent.com/113661608/193806522-5b4ca872-1fd8-481c-b31f-cc99eda14ebc.png)

Step5_GL_Cubes_Including_New_Columns
 
![image](https://user-images.githubusercontent.com/113661608/193806545-fef46bc1-296c-4b1d-a493-7eaf1d9aaf62.png)

Step6_Add_'accounting_book_key'_into_'hif_view_fact_general_ledger_budget'
 
![image](https://user-images.githubusercontent.com/113661608/193806562-53e7df84-fd66-4f40-9595-c0f018078176.png)

Step7_Add_dimension'accounting_book_key'
 
![image](https://user-images.githubusercontent.com/113661608/193806595-559266d9-0a34-4ec1-b682-f5061124c777.png)

Step8_Set_'Mesure_group'_on
 
![image](https://user-images.githubusercontent.com/113661608/193806617-07b0f969-2917-4c45-a626-77381616d594.png)

Step9_Set_AttributeHierarchyVisible_of_'accounting_book_key'='False'
 
![image](https://user-images.githubusercontent.com/113661608/193806654-f20d9ec4-7fe4-40f4-982b-1d0a1334e58f.png)

Step10_Update_'chartofaccounts_hierarchy_key'_in_'hif_dim_account'
 
![image](https://user-images.githubusercontent.com/113661608/193806669-82402fac-db2e-4ab4-9ac0-79bd4a68155a.png)

Step11_create_PivotTable
 
![image](https://user-images.githubusercontent.com/113661608/193806695-eff8550a-1f59-43fa-8c49-b0da1bf79f06.png)


3. Create new dimension
 
 
![image](https://user-images.githubusercontent.com/113661608/193806729-c49796f4-048d-4434-b1fb-3ca4005f7e49.png)
![image](https://user-images.githubusercontent.com/113661608/193806778-44bf4acf-9e48-4fde-9acd-1cfc3d36714e.png)


4. Create SSRS report


![image](https://user-images.githubusercontent.com/113661608/194207743-d72b56d6-f957-4749-ab3b-d392183d88f9.png)
