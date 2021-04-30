After starting Counterfit you will be greeted with a simple interface,
[IMAGE]

To view the available targets, execute the list targets command. Targets are user created classes that represent a prediction endpoint. Learn more about Targets.
[IMAGE]

As mentioned earlier, frameworks can be heavy to load. Trying to list attacks before loading a framework will result in a warning. To list the available frameworks, execute list frameworks, then load a framework with load art. Learn more about Frameworks. 
[IMAGE]

After a framework is loaded successfully, the attacks under that framework become available for use.
[IMAGE]

_Note: Microsoft Counterfit is designed for Blackbox testing. Most frameworks have Whitebox attacks available, but they are not included. The Counterfit scenario for including Whitebox attacks would be using them on a stolen model from a model extraction attack._

To interact with a target, execute interact with the target name as an argument. The terminal prompt will change to reflect the active target. Get information about the active target or attack by executing the show info command. 
[IMAGE]

From an active target there are two ways to run an attack. Either by executing the `scan` command, or by using the `run` command. There are some key differences to be aware of, scan is for automation; it has various arguments that control how many iterations of which attacks to execute against a target. scan by default uses random samples and random parameters. The scan function is useful for baselining and testing a target model. After completing all attacks, a scan summary will be printed. For example, when interacting with a target execute the following command `scan --iterations 10 --attack hop_skip_jump`

`run` on the other hand requires that you add an attack via use. After successfully executing the use command, the terminal prompt will change to reflect the active attack. With run you get control over each parameter and can set them individually. 

To view the possible parameters to change, execute the show options. To change one or more parameters, execute the set command with the parameter you want to change as the argument followed by the value. For example, `set max_eval=200`. The terminal will print the updated parameters, including the default parameters. During manual testing it can be helpful to know where a particular value started.


After setting parameters, execute the run command to start the attack. An attack summary is printed on completion.

For both scan and run, query logging is turned off by default. To enable logging execute `run --log`. Every query sent to the target will be logged and can be saved to disk. Logs are stored with the target in the attacks property, and they are saved to disk with the save command. There are number of reasons logging every query is useful, a functional extraction attack for example, but logging increases file size considerably. Learn more about the available commands, or adding you own command on the Commands page.
