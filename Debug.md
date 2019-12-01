# IDE Setup
* Download and install [Visual Studio Code](https://code.visualstudio.com/)
* Install VS Code plugins
  
  * [Ruby by Peng Lv](https://marketplace.visualstudio.com/items?itemName=rebornix.Ruby)
  * [Cucumber (Gherkin) Full Support by Alexander Krechik](https://marketplace.visualstudio.com/items?itemName=alexkrechik.cucumberautocomplete)
  
* Install Ruby gems
  ```
  gem install ruby-debug-ide
  gem install debase
  ```

# Project Setup

* Install binstubs
  
  In the project directory, run the following command
  ```
  bundle install --binstubs
  ```
* Create launch.json
  
  Go to Debug tab, select "Add Configuration...", and then select "Ruby: Cucumber"
  ![launch.json](launchjson.png "Create launch.json")
  Edit launch.json with desired execution arguments.
  ```
  {
    "version": "0.2.0",
    "configurations": [
      {
        "name": "Cucumber",
        "type": "Ruby",
        "request": "launch",
        "cwd": "${workspaceRoot}",
        "program": "${workspaceRoot}/bin/cucumber",
        "args": [
          "--tags",
          "@ID-1",
          "-p",
          "prod",
          "BROWSER=firefox"
        ]
      }
    ]
  }
  ```
* Set breakpoints

  Set the desired breakpoints in the .rb files  
  ![breakpoint](breakpoint.png "Set a breakpoint")

# Debug

Execution should pause if it hits a breakpoint. Debug functions such as inspecting variables, watch, and call stack should work.

![debug](debug.png "Hit a breakpoint")
