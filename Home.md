Welcome to the SpyderC2 wiki!
# SpyderC2 Framework

					               (
					                )
					               (
					        /\  .-"""-.  /\
					       //\\/  ,,,  \//\\
					       |/\| ,;;;;;, |/\|
					       //\\\;-"""-;///\\
					      //  \/  C2  \/  \\
					     (| ,-_| \||/ |_-, |)
					       //`__\.-.-./__`\\
					      // /.-(() ())-.\ \\
					     (\ |)   '---'   (| /)
					      ` (|           |) `
					         \)          (/
					            SPYDERC2

## CAUTION

NOTE : This is a hobby project and is solely created for educational/learning purposes. The author doesn't provide any warranty nor will take any liabilities for any damage caused due to usage of the framework.


## Few notable features

- Supports windows and linux victims
- Docker support
- Evil stuff/modules you can do/run on your victim :
	- Taking Screenshots
	- Taking out Browser History
	- See the running processes
	- File download/exfiltration
	- Persistence
	- Reverse shell
- New modules are easy to write and integrate
- No window pops up when stager is executed on victim.


## Installation

- It's much easier to use the docker version to not run into dependency issues.
- Install Docker for your distro
- Get Docker Compose from [here](https://docs.docker.com/compose/install/)
- Now simply run :

	```bash
	sudo docker-compose up
	```
- Once the 2 containers spins up (Python and MongoDB), run the following :

	```bash
	sudo docker exec -it server python3 /home/attacker/SpyderC2/main.py
	````

- You should be greeted with SpyderC2 server console. Now follow the below steps to try out the framework


## How to use

- First run a listener, by running http. Check in the logs if the listener is started successfully.

- Then you would want to generate a payload/stager , by running generate command. Enter your host IP address when server URL is asked. If you are running on your host machine, it will be generated automatically, if running on docker, you would get a help text to generate the stager.

- Then copy this stager.exe to the victim Windows machine.

- Double click the stager.exe on the victim. You should see a new victim with an ID in logs.

- Check the vicitm list using 'vicitms' command.

- To do evil stuff on victim, run 'use <victim_id>'.

- Now you are in victim help menu. Run 'modules' to see the stuff you can run on teh victim.

- To run a module, use <module_name> , ex : use screenshot.

- You can then modify the arguments available for that module, Ex , you can set the path where screenhsot will be saved on the attacker/host machine, using 'set path /home'. It's optional as by default they will be stored in victim/<victim_id> folder.

- Now to run this module on victim, execute - 'run'

- Check in the logs you will see the script/task bein issue to the victim, and logs will also show where the output/screenshot is being stored.


## Contribute
- **Right now you can contribute by adding support for more modules. You are also welcome to report bugs or suggest improvements.**

- Modules are the evil actions that you can do on victim after you have got access to the same.
- The modules are in data/modules/<category_of_module>/<module_name>.py
- Category is determined by the kind of action the module is supposed to do, for example, a screenshot module is supposed to collect secreenshot/data from victim, so put in the collection folder.
- You can add new folders for new category of modules or add to the already existing ones.
- To write a new module, just copy the code of a previous module to get the template. Then do the below modifications -
    - Change the name of the class to correspond the module name and same as the name of the file with initial letters capitalized, for ex: screenshot.py , the class name is Screenshot.py for browser_history.py the class name is Browser_History.py
    - Change the description field, describing the work of the module with any special instruction you might have for running the module
    - Then in module_options, you would want to add the various parameters of the module which you want to be customizable for the user. Add them in the hash
    - Then you can add the script_powershell and/or the script_python function which should be the scripts when ran on victim gives you the desirable out, for example on running the script for the screenshot, it gives the screenshot of victim in base64 encoded form. NOTE : You might want to make changes to the script at runtime according to the parameters provided by user, for Ex : In revershell module, we take the lhost and lport as parameters, which we subsitiute in the script_python function before sending the script.
    - Then you can define the handle_task_output function which tells the SpyderC2 server what to do with the output recived by the atttacker server on running the powershell/python script, for screenshot the variable data will be recieving the base64 encoded data of the screenshot, so that function decodes it and saves it to a file and then finally return a string which will inform the attacker what has been done, typically where to find the output. The options variable has the user configurable paramters, so you might want to do modifcation based on that, like saving to a location mentioned in the configuration.
    - After it's written make sure it works on docker and non-docker installations and works properly with the OS and language intended for and submit a PR request.