# A introduction to Modules 
Modules in Leni are a key element. They are more then just a simple bridge between your favorite apps or websites. Leni learns with every module. Your language will be processed to find the right module for the task, if you have it installed. 

## Installing
In the current state of Leni the installtion process of a Module is  a little bit spooky, but we are thinking about a solution (maybe a ModuleStore?). The installation of modules is done in 3 simple steps:    

Step 1: make a modules folder
```
$ mkdir modules
```
Step 2: go into the folder
```
$ cd modules
```
Step 3: clone your favorite module
```
$ git clone  [module of your choice]
```
Some modules require special dependencies, for detailed setup please follow the instructions from the repository.

## Do it yourself!
You want to create, design or simple modify? Great!

Follow the structure of a Module and you can create your own!
```
modules/
  [module-name]/
    [module-file].py
    module.json
```

When your module is executed the function `def exec(msg, user):` is called. Now it is down for you. the possibilities are endless
***

### Step by Step guid
Step 1: go into the modules folder
```
$ cd modules
```

Step 2: create a folder with name of your module
```
$ mkdir [module-name]
```

Step 3: go into your module folder
```
$ cd [module-name]
```

Step 4: create a file with the name `module.json` and fill in your information.
> `main` points to the main python file in your module.
```
{
    "main": [str],
    "description": [str],
    "author": [str],
    "commands": [
            {
                "command-name":  [str],
                "language: [str],
                "examples":  [
                   ...
                ]
            }
        ]
}
```
You can have as many Commands as you like.

Step 5: create the main python file.
> a module return an json object.
```python

def exec(msg, user, predicted_cmd):
  .
  .
  .
  return {}
```
* MSG: is the recieved question/message from a user.
* USER: is the current logged in user.
* PREDICTED_CMD: is the command-name you defined in your commands



> the returned json object  should contain:
> * `msg` for the end user to recieve.
You also can include anything you thing is intresting for the end user, as an example in the [weather-module](https://github.com/jonasnapierski/weather-module) the object contains the temperature.

