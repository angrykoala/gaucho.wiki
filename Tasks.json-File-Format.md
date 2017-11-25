When exporting the tasks in Gaucho, a `.json` file is generated. This file **should not** be manually changed to avoid problems when importing it into a new instance.

> This is the format defined in Gaucho 0.4

This is an example of a task.json file. Keep in mind that the actual file is minified, while here is styled to make it readable:
```json
{
    "suites": [{
        "title": "My first Suite",
        "tasks": [{
            "title": "Show my desktop",
            "command": "ls",
            "path": "~/Desktop"
        }, {
            "title": "Execute server",
            "command": "npm start",
            "path": "path/to/server"
        }, {
            "title": "Open my editor",
            "command": "Atom"
        }]
    }, {
        "title": "Suite 2",
        "tasks": []
    }],
    "version": "0.4.0"
}
```

The fields are:
* **suites**: An array containing the list of suites, each suite will have the following fields:
    * **title**: Title of the Suite
    * **tasks**: An array with the tasks, each task will have the following fields:
      * **title**: Title of the task
      * **command**: Command to execute
      * **path** (optional): Path of the task, will default to empty string
* **version**: Version of the Gaucho program from which it was exported

> Note that no user configuration or usage information is stored in the exported file.