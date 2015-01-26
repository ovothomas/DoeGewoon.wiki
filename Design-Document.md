 ## Design Document DoeGewoon
 This is my design document for the project Minor Programmeren.

* Name: Thomas Stephens
* App: Doe Gewoon

# App Summary: 
This is an app for people who don’t like to plan like me and consequently forget many things they have to do during the day. The concept and functionality of this app is very simple and that is to help you organize your tasks aka your to do list for the day. You can add and delete elements of your to do list and when you complete a task on the list you can check it from your list.

# Classes:
* TaskListActivity
* TaskActivity with TaskFragment
* Completed TaskListActivity

# TaskListActivity:

![](https://github.com/ovothomas/DoeGewoon/blob/master/TaskListActivity.png)

This will be the screen when the user first launches the app. Here the user will be able to add his/her task to the list through an add button on the actionbar. At the left of the task will be a check-box in which the user can tick if the user has completed the task. There will be an OnclickListener on the task in which will allow the user to click on the task. This will open another activity where the user can add future details to the task.
The layout for TaskListActivity will be a RelativeLayout. There will be two textview and a checkbox in this layout. The textviews will display the date, time and title of the particular task inputted. The checkbox so the user can see if the task is completed. The user will also be able to add the completed task to an arraylist which will contain completed task in another activity. This way if the user wants to retrieve the completed task and perform it again he can do that from that activity.
The user will have the option to the delete the task and on completion add the task to the TaskCompletedActivity.

# TaskActivity with Fragment:

![](https://github.com/ovothomas/DoeGewoon/blob/master/Naamloos.png)

In the TaskActivity the user will be able to add details to the task through a text box. It is in this view that the user will be a able to tick the checkbox if the task is completed. There will also be a button where the user can set the time and date of when the activity was added and configure this when the user completes the task. The date and time will be configured through an AlertDialog.
Instead of user the back button on your mobile device, I will try and enabling ancestral navigation with the android icon on the action bar. With the use of ViewPager the user will be able to navigate through the list without going back to the TaskListActivity.

# CompletedTaskActivity:

![](https://github.com/ovothomas/DoeGewoon/blob/master/CompletedTaskListActivity.png)

This Activity will contain the completed task list. Based on the dates we can draw a graph and compare how many tasks were completed on each date. In this activity  statistics will be shown on the user progression of his/her tasks. In this view, with the click on the options menu the user will have the option to clear his/her history, to see a graphical representation of the completed tasks which will allow the user to compare his results in weeks, month and year.

#Database SQL:
To save the data of tasks completed  and manipulate it to make a presentation with graphs for example I will be using SQL. These information will be saved in a table so I can manipulate the data for statistical presentation.
*TaskId	
*TaskTitle	
*TaskDateCompleted	
*TaskTimeCompleted	
*TaskDescription

# MVP
For my MVP I want to be able to add and delete tasks. When the tasks are completed I want to use the data of the completed tasks to display statistics of how many task the user completed in a particular day. Also the user can send the task by email of sms at her own choosing. For extras I want to show the stats in a graph
				
