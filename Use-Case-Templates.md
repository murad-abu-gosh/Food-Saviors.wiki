# Use Case Template (See Statistics):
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.The system shows the user (Statistics) page.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.The user chooses the “from date” and “to date”.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. The user clicks on “Show” button.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.The system fetches data from database.<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.The system shows information to screen.<br />
<br />
## Exception Flows –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;• Step 5: if for any reason the data fetch process failed the system displays error message and returns to the “Statistics” page.<br /><br />

## Postcondition –<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Statistics and history are shown for the given dates.<br />
