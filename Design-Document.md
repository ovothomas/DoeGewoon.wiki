 ## Design Document DoeGewoon
 This is my design document for the project Minor Programmeren.

* Name: Thomas Stephens 10173072
* App: Doe Gewoon

# App Summary: 
This is an app for people who don’t like to plan like me and consequently forget many things they have to do during the day. The concept and functionality of this app is very simple and that is to help you organize your tasks aka your to do list for the day. You can add and delete elements of your to do list and when you complete a task on the list you can check it from your list.

# Classes:
* NewTaskFragment
* TaskUncompletedListActivity
* TaskFragment
* Completed TaskListActivity
* StatsListActivity
* ViewPagerActivity
* TaskListAdapter
* TaskCompletedListAdapter
* TaskStatsListAdapter

# NewTaskFragment
This is the fragment the user gets when he wants to create a new task. By clicking the add button the task is saved in the database and the user is sent back to the taskUncompletedActivity. Activity is the same as TaskFragment

# TaskUncompletedListActivity:

![](https://github.com/ovothomas/DoeGewoon/blob/master/doc/UncompletedTaskList.png)

This will be the screen when the user first launches the app. Here the user will be able to add his/her task to the list through an add button on the actionbar. At the left of the task will be a check-box in which the user can tick if the user has completed the task. There will be an OnclickListener on the task in which will allow the user to click on the task. This will open another activity where the user can add future details to the task. The layout for TaskListActivity will be a RelativeLayout. There will be two textview and a checkbox in this layout. The textviews will display the date, time and title of the particular task inputted. When the user checks the checkbox the task is removed from the list and updated in the Sqlite database. Only uncompleted tasks will be shown in this Activity. On the action bar the user will have the option to add a task, go the TaskCompletedListActivity to view his completed tasks or see the his statistics in the StatisticsActivity. The user will also have the option to delete his task in this Activity with a long click on the particular task.

# TaskFragment:

![](https://github.com/ovothomas/DoeGewoon/blob/master/doc/TaskDetailsActivity.png)

In the TaskFragment the user will be able to add details to the task through a text box. It is in this view that the user will be a able to tick the checkbox if the task is completed. There will also be a button where the user can set the date of when the activity was added and configure this when the user completes the task. The date and time will be configured through an AlertDialog.
Instead of user the back button on your mobile device, I will try and enabling ancestral navigation with the android icon on the action bar. With the use of ViewPager the user will be able to navigate through the list without going back to the TaskListActivity. The user can send his tasks by email or sms

# CompletedTaskActivity:

![](https://github.com/ovothomas/DoeGewoon/blob/master/doc/TaskCompleted.png)

This Activity will contain the completed task list. I create this activity so the user can see which task he/her has completed and also make the TaskListActivity uncluttered. Here you will be able to delete the task or set the task back in the TaskListActivity by unchecking the checkbox.

 # StatsListActivity
In this activity the user will be able to see how many task he/she has completed grouped by the date. With the back button the user can go back to the UncompletedListActivity.

![](https://github.com/ovothomas/DoeGewoon/blob/master/doc/TasksStatsPage.png)

#Database SQL:
To save the data of tasks completed  and manipulate it to make a presentation with graphs for example I will be using SQL. These information will be saved in a table so I can manipulate the data for statistical presentation. 
* TaskId	
* TaskTitle	
* TaskDateCompleted		
* TaskDescription
* TaskCompleted

# MVP
For my MVP I want to be able to add and delete tasks. When the tasks are completed I want to use the data of the completed tasks to display statistics of how many task the user completed in a particular day. Also the user can send the task by email of sms at her own choosing. For extras I want to show the stats in a graph.
				
