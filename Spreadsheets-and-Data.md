# Background
This WebApp pulls data directly from Google Sheets that include some simple information. Some of these are necessary, some are imperative.

We had a network of state organizers who helped people organize phone banks. We had their information printed into the PDFs that with the letters to encourage users to host phone banks. This information, we put in the regionalContacts sheet. Information about senate addresses is in the addresses sheet. Letter text goes in the letterText sheet. The headings below explain, in more detail how these sheets were organized and the relevant columns and what information goes in them. The metadata sheet includes information like where that senator went to college, etc --  allowing users to customize the content. 

These sheets need to either be published, or made viewable with a link, and the relevant key put into the relevant place (indicated in all caps) in the server.js file in the root directory. 
___
# Group and Organizer Information
## Sheet name: regionalContacts
### Description
This sheet holds contact information for our network of state coordinators who helped people organize phone banks. The PDFs had a section that encouraged users to host a phone bank and provided their state coordinator's contact information. 
### Columns
#### Column A
State abbreviation
#### Column B
First name of state coordinator
#### Column C
Email address of state coordinator 

___
# Senator Information
## Sheet name: address
### Description
This sheet contains mailing addresses and phone numbers for local and Washington D.C. offices of each senator.
### Columns
#### sen_id
Senators numbered 0-99 

#### sen_state
State abbreviation for the state that the senator serves 

#### name_last
Last name of the senator

#### name_first
First name of the senator

#### office_num
Offices numbered for each senator

#### building_name
Name of building where the office is located (if applicable) 

#### office_address
Address of the office

#### address_2
Line 2 of the office address (suite number, room number, etc.)

#### PO_box
PO box number for the office address. This column is used in cases where there is both an address line 2 and a PO box number. 

#### City
City where the office is located

#### State_Zip
State abbreviation for the office location and zip code

#### office_tel
Telephone number for the office

#### office_chiefstaff
Full name of Chief of Staff (if applicable)


## Sheet name: meta
### Description
This sheet provides information about the senator, such as their alma mater and organizations they belong to, that may help users customize their letters. 

### Columns
#### sen_id
Senators numbered 0-99

#### name_last
Last name of the senator

#### meta
List of information about the senator including education, positions held, organizations, and military service


## Sheet name: letterText
### This sheet contains the text options for each paragraph of each letter. Users select from these options from a drop down menu and can then edit the text before generating the PDFs.  

### Columns
#### sen_id
ColumnDescription

#### sen_state
State abbreviation for the state that the senator serves 

#### name_last
Last name of the senator

#### para_1_opt_1
Text option 1 for the first paragraph

#### para_1_opt_2
Text option 2 for the first paragraph

#### para_1_opt_3
Text option 3 for the first paragraph

#### para_2_opt_1
Text option 1 for the second paragraph

#### para_2_opt_2
Text option 2 for the second paragraph

#### para_2_opt_3
Text option 3 for the second paragraph

#### para_2_opt_4
Text option 4 for the second paragraph

#### para_3_opt_1
Text option 1 for the third paragraph

#### para_3_opt_2
Text option 2 for the third paragraph

#### para_3_opt_3
Text option 3 for the third paragraph

#### para_3_opt_4
Text option 4 for the third paragraph

#### para_3_opt_5
Text option 5 for the third paragraph

#### para_3_opt_6
Text option 6 for the third paragraph

#### para_3_opt_7
Text option 7 for the third paragraph

#### para_4_opt_1
Text option 1 for the fourth paragraph

#### para_4_opt_2
Text option 2 for the fourth paragraph

#### para_4_opt_3
Text option 3 for the fourth paragraph

#### para_4_opt_4
Text option 4 for the fourth paragraph

#### para_4_opt_5
Text option 5 for the fourth paragraph

#### para_4_opt_6
Text option 6 for the fourth paragraph

#### para_4_opt_7
Text option 7 for the fourth paragraph

#### para_5_opt_1
Text option 1 for the fifth paragraph

#### para_5_opt_2
Text option 2 for the fifth paragraph

#### para_5_opt_3
Text option 3 for the fifth paragraph