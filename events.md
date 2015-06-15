# Events
The node-task-scheduler also have events support. You can easily monitore the 'scheduler' event. The event function have 3 parameters: the type message, task process pid, and the 'msg' object, which have 3 properties:
 
 * code: The message code
 * message: The event message
 * task: the task name

```
scheduler.on('scheduler', function(type, pid, msg){
	switch(type){
		case 'task_loop':
			// When an execution is over and the next execution starts
			break;
		case 'task_exit':
			// Task`s last execution. Loop ends.
			break;
		case 'task_error':
			// task error. Loop ends.
			break;
		default: break;
	}
})
```
