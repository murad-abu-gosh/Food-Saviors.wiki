# Use Case Template 1 (See Statistics):
## Name – 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; See Statistics<br /><br />

## Brief Description – 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View storage, exports history and numbers through specific dates. <br /><br />

## Actors –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Primary Actors:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Volunteer, Admin, Head Admin.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Secondary Actors:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Database.<br />
<br />
## Preconditions –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Being a member of the System.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Logging in to the system.<br />
<br />
## Basic Flow –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. The user clicks on “See statistics” button.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. The system shows the user (Statistics) page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. The user chooses the statistics type.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. The user chooses “from date” and “to date”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. The user clicks on “Show” button.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. The system fetches data from database.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7. The system shows the statistics to screen.<br />
<br />
## Exception Flows –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Step 6: if for any reason the data fetch process failed the system displays error message and returns to the “Statistics” page.<br /><br />

## Postcondition –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Statistics and history are shown for the given dates.<br />

# Use Case Template 2 (Manage Goods):
## Name –
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Manage Goods<br /><br />

## Brief Description – 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Add and edit info of goods/good’s waste, and export goods.<br /><br />
## Actors –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Primary Actors:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Volunteer, Admin, Head Admin.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Secondary Actors:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Database.<br />
<br />
## Preconditions –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Being a member of the System.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Logging in to the system.<br />
<br />
## Basic Flow –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. The user clicks on “Manage Goods” button.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. The system shows the user (Goods Management) page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. The user chooses the desired action.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1. Add goods:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1. System shows “Add goods” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.2. User chooses the goods type. <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3. User fills goods amount.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.4. User clicks “Done”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.5. System saves changes into database.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2. Edit goods info:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.1. System shows “Edit goods info” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.2. User chooses the goods type. <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.3. System fetches goods amount from DB.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.4. System displays amount to user.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.5. User fills the amount.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.6. User clicks “Done”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.7. System saves changes into database.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3. Export goods:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.1. System shows “Export goods” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.2. User fills exports information (type, amount, destination).<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.3. User clicks “Done”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.4. System saves changes into database.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4. Add waste:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.1. System shows “Add Waste” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.2. User chooses the goods type. <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.3. User fills wasted goods amount.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.4. User clicks “Done”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.4.5. System saves changes into database.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.5. Edit waste info:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.5.1. System shows “Edit waste info” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.5.2. User chooses the goods type. <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.5.3. System fetches wasted goods amount from DB.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.5.4. System displays amount to user.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.5.5. User fills the amount.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.5.6. User clicks “Done”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.5.7. System saves changes into database.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. System shows “Changes saved successfully” message to user.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. System returns to “Manage Goods” page.<br />
## Exception Flows –<br />
• Steps 3.2.3 and 3.5.3: if for any reason the data fetch process failed the system displays error message and returns to the “Manage Goods” page.<br />
• Steps 3.1.5, 3.2.7, 3.3.4, 3.4.5 and 3.5.7: if for any reason the data saving process failed the system displays error message and returns to the “Manage Goods” page. 

## Postcondition –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Changes are applied to database.


# Use Case Template 3 (Manage Volunteers):
## Name –
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Manage Volunteers<br /><br />
## Brief Description –
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add, delete or edit information of volunteers.<br /><br />
## Actors –
Primary Actors:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Admin, Head Admin.<br />
Secondary Actors:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Database.
<br /><br />
## Preconditions –
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Being an Admin or Head Admin of the System.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Logging in to the system.<br />
<br />
## Basic Flow –
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. The user clicks on “Manage Volunteers” button.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. The system shows the user “Volunteers Management” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. The user chooses the desired action.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1. Add new volunteer:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.1. System shows “add new volunteer” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.2. User fills volunteer details (first name, last name, password, picture, birthday, user type).<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.3. User clicks “Done”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1.4. System saves changes into database.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2. Edit volunteer info:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.1. System displays “Edit volunteer info” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.2. System fetches volunteers list from DB.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.3. System displays all volunteers.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.4. User chooses which volunteer to edit.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.5. User chooses volunteer details to edit(first name, last name, password, picture, birthday, user type).<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.6. User clicks “Done”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2.7. System saves changes into database.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3. Delete volunteer:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.1. System displays “Delete volunteer” page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.2. System fetches volunteers list from DB.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.3. System displays all volunteers.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.4. User chooses which volunteer to delete.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.5. System displays confirmation message for deletion.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.6. User clicks “OK”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.7. System saves changes into database.<br />
<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. System shows “Changes saved successfully” message to user.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. System returns to “Manage Volunteers” page.<br />
<br />
## Exception Flows –
• Steps 3.2.2 and 3.3.2: if for any reason the data fetch process failed the system displays error message and returns to the “Manage Volunteers” page.<br />
• Steps 3.1.4, 3.2.7, 3.3.7: if for any reason the data saving process failed the system displays error message and returns to the “Manage Volunteers” page. 
<br />
## Postcondition –
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Changes are applied to database.<br />
