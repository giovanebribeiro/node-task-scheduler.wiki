# API

This section describes the framework API.
## init(options)

Starts the framework. The 'options' parameter is a JSON with the properties:

- tasksDir: the folder where the task data files will be stored.

The function returns the TaskScheduler object.

```javascript
var nts = require('node-task-scheduler');

var taskScheduler = nts.init({
  tasksDir: './tasks'
});
```

## addTask(name, args, activity, frequency, endDate)
Add (or update) a task in scheduler. The parameters are:

- **name** - Task name. If the name is already assigned to other task, this task will be updated with these data. 
- **args** - Input data for this task. It's a JSON object.
- **activity** - Function to be executed. The function have 2 params: the arguments object (JSON object), and the callback function. See 'callback' section for details about the callback.
- **frequency** - Cron-string with the frequency of the task executions. Check this link (https://github.com/harrisiirak/cron-parser) for details.
- **endDate** - Limit date to execute the task (optional).

```javascript

var nts = require('node-task-scheduler');

var scheduler = nts.init({...});

...

// add a task to execute each minute, for 1 hour.
scheduler.addTask('hello', {hello: "world!"}, function(args, callback){
  console.log("Hello ", args.hello);

  callback();
}, '0 * * * * *', (new Date(Date.now() + 3600000)));

...

``` 

## removeTask(taskName, callback)

Remove a task from scheduler. The task process will stop in next iteration.

The parameters are:

- **taskName** - the task name (duuhh :D) 
- **callback** - a function with no parameters.

```javascript
var nts = require('node-task-scheduler');

var scheduler = nts.init({...});

...

scheduler.removeTask('hello', function(){
  console.log("In next execution, the task will not be executed and the task will be removed from scheduler.");
});

...
```

## start(callback)

Load tasks previously saved and starts them. It needs to be called once if you want to load previous tasks. 

The parameter is a callback function with 1 parameter: an array with task names started.

```javascript
var nts = require('node-task-scheduler');

var scheduler = nts.init({...});

...

scheduler.start(function(taskNames){
  console.log("Tasks loaded:");
  taskNames.forEach(function(taskName){
    console.log(taskName);
  });
});

...

```

## haveTask(taskName)

Check if task is present in scheduler. This function have one parameter, which is the task name to be tested.

```javascript
var nts = require('node-task-scheduler');

var scheduler = nts.init({...});

...

if(scheduler.haveTask('hello')){
  console.log("The task 'hello' is running.");
}else{ 
  console.log("The task 'hello' is not running.");
}
...

```

## isRunning(taskName)

Check if task is running. This function have one parameter, which is the task name to be tested.

```javascript
var nts = require('node-task-scheduler');

var scheduler = nts.init({...});

...

if(scheduler.isRunning('hello')){
  console.log("The task 'hello' is running.");
}else{ 
  console.log("The task 'hello' is not running.");
}

...

```

## clean()

Remove all tasks from memory, and buffer

```javascript
var nts = require('node-task-scheduler');

var scheduler = nts.init({...});

...

scheduler.clean();
```

## count()

Returns the amount of tasks added.

```javascript
var nts = require('node-task-scheduler');

var scheduler = nts.init({...});

...

var cnt = scheduler.count();
console.log("The amount of tasks added and loaded:", cnt);
```

## listTasks()

Returns an array with the names of loaded and added tasks.

```javascript
var nts = require('node-task-scheduler');

var scheduler = nts.init({...});

...

var taskNames = scheduler.listTasks();
taskNames.forEach(function(taskName){
   console.log("Task added/loaded:", taskName);
});
```