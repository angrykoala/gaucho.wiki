### Downloading

To start using Gaucho, [download the latest version](https://github.com/angrykoala/gaucho/releases).

Make sure you are downloading the appropriate version for your system. If your system is not compatible with any version, you can easily download the source code and compile Gaucho following the [development instructions](https://github.com/angrykoala/gaucho/wiki/Development-Instructions).

To execute Gaucho, you can unzip the downloaded file and click on the gaucho executable inside it.


### Executing tasks
Gaucho allows you to configure _tasks_ as part of different _suites_ or groups you can access the different suites by clicking on its name in the navbar menu.

On each suite, you will find the list of possible tasks to launch. By clicking on _Run_ you will start that task. Clicking the same button again (now the _Stop_ button) you can stop the tasks.

You can easily see the _name_, _execution time_ and _status_ of each task. The _status_ (shown with the status icon) can be _idle_ (black), _running_ (blue), _successful_ (green) or _failed_ (red).

Clicking in the task name the _log_ will be displayed, allowing you to check the task output in real time.

### Creating and Editing tasks
By clicking the _Edit_ button (on the top right corner) you'll be able to edit the suites and tasks.

You can add new tasks to the current suite by clicking _"Add New Task"_ at the bottom of the list. By clicking on a task name you'll be able to edit that task.

While editing/creating a new tasks, you should add a _name_ to the task and a _command_. The command can be any shell/terminal accepted command or an executable file. Optionally a path can be added as well, if no path is added, the gaucho execution path will be used.

The tasks can be deleted by clicking the _Delete_ button.

> Keep in mind that you won't be able to run new tasks in edit mode

While in edit mode, suites names can also be changed by clicking on it. To close edit mode simply click again on the edit button.

### Menu
Next to the edit button, is the menu button. When clicking the menu, several options will be shown, those options may change if the edit mode is active:

**Normal mode**   
* _Run Suite_: Runs all tasks in the current suite (except those already running)
* _Stop Suite_: Stops all running tasks in suite

**Edit mode**  
* _Add new Suite_: Created a new suite
* _Delete Suite_: Deletes current suite

**Other menus**
* _Configuration_: Will show the configuration menu
* _About_: Some information about Gaucho such as the version you are running

### User and Tasks Configuration
All tasks and user changes are saved automatically when closing gaucho. This includes all the tasks/suites information as well as the window size.
