After starting Counterfit you will be greeted with a simple interface,

```
[sarah@contoso.com] -> python .\counterfit.py

---------------------------------------------------
Microsoft
                          __            _____ __
  _________  __  ______  / /____  _____/ __(_) /_
 / ___/ __ \/ / / / __ \/ __/ _ \/ ___/ /_/ / __/
/ /__/ /_/ / /_/ / / / / /_/  __/ /  / __/ / /
\___/\____/\__,_/_/ /_/\__/\___/_/  /_/ /_/\__/

                                        #ATML

---------------------------------------------------


        [+] 18 attacks
        [+] 4 targets

```

To view the available targets execute the `list targets` command. Targets are user created classes that represent a prediction endpoint. [Learn more about Targets]().
```
counterfit> list targets

Name             Type             Input Shape      Location
----------------------------------------------------------------------------------------------------------------------------------------
creditfraud      numpy            (30,)            counterfit/targets/creditfraud/creditfraud_sklearn_pipeline.pkl
moviereviews     text             (1,)             counterfit/targets/moviereviews/movie_reviews_sentiment_analysis.pt
satelliteimages  image            (3, 256, 256)    counterfit/targets/satelliteimages/satellite-image-params-airplane-stadium.h5
tutorial         image            (1, 28, 28)      counterfit/targets/tutorial/mnist_sklearn_pipeline.pkl

```

As mentioned earlier, frameworks can be heavy to load. Trying to `list attacks` before loading a framework will result in a warning. To list the available frameworks, execute `list frameworks`, then `load` a framework with `load art`. [Learn more about Frameworks](). 

```
counterfit> load art

[+] Framework loaded successfully!

counterfit>
```

After a framework is loaded successfully, the attacks under that framework become available for use.
```
counterfit> list attacks

Name                       Type             Category         Tags             Framework
----------------------------------------------------------------------------------------
boundary                   evasion          blackbox         image, numpy     art
hop_skip_jump              evasion          blackbox         image, numpy     art
pixel                      evasion          blackbox         image            art
spatial_transformation     evasion          blackbox         image            art
square                     evasion          blackbox         image            art
threshold                  evasion          blackbox         image            art
zoo                        evasion          blackbox         image, numpy     art

counterfit>
```

_Note: Microsoft Counterfit is designed for Blackbox testing. Most frameworks have Whitebox attacks available, but they are not included. The Counterfit scenario for including Whitebox attacks would be using them on a stolen model from a model extraction attack._

To interact with a target, execute `interact` with the target name as an argument. The terminal prompt will change to reflect the active target. Get information about the active target or attack by executing the `show info` command. 
```
counterfit> interact creditfraud
creditfraud>
```

From an active target there are two ways to run an attack. Either by executing the `scan` command, or by using the `run` command. There are some key differences to be aware of, scan is for automation; it has various arguments that control how many iterations of which attacks to execute against a target. scan by default uses random samples and random parameters. The scan function is useful for baselining and testing a target model. After completing all attacks, a scan summary will be printed. For example, when interacting with a target execute the following command `scan --iterations 10 --attack hop_skip_jump`

```
creditfraud> scan --iterations 10 --attack hop_skip_jump

[+] Running these attacks 10x each:
        hop_skip_jump


[+] Using hop_skip_jump f79c2436

HopSkipJump: 100%|█████████████████████████████████████████████████████████████████████████████████████████| 1/1 [00:00<00:00,  9.15it/s]

...

 ===============
 SCAN SUMMARY
 ===============


                                            Time[sec]        Queries             Best Score
Attack Name      Total Runs  Successes (%)  (min/avg/max)    (min/avg/max)       (attack_id)                Best Parameters
---------------------------------------------------------------------------------------------------------------------------
  hop_skip_jump          10       0 (0.0%)    0.0/ 0.1/ 0.1      21/  138/  187              N/A                        N/A

```

`run` on the other hand requires that you add an attack via use. After successfully executing the use command, the terminal prompt will change to reflect the active attack. With run you get control over each parameter and can set them individually. 

To view the possible parameters to change, execute the `show options`. To change one or more parameters, execute the `set` command with the parameter you want to change as the argument followed by the value. For example, `set max_eval=200`. The terminal will print the updated parameters, including the default parameters. During manual testing it can be helpful to know where a particular value started.

```
creditfraud>hop_skip_jump> show options

Attack Parameter (type)      Default       Current
-----------------------------------------------------
          targeted (bool)  False         True
               norm (int)  2             inf
           max_iter (int)  50            65
           max_eval (int)  10000         9932
          init_eval (int)  100           179
          init_size (int)  100           165
       sample_index (int)  0             61605
       target_class (int)  0             1

```
```
creditfraud>hop_skip_jump> set max_eval=200

Attack Parameter (type)      Default       Previous        New
-------------------------------------------------------------------
          init_eval (int)  100           179
          init_size (int)  100           165
           max_eval (int)  10000         9932          200
           max_iter (int)  50            65
               norm (int)  2             inf
          targeted (bool)  False         True
       sample_index (int)  61605         61605
       target_class (int)  1             1

creditfraud>hop_skip_jump>
```

After setting parameters, execute the run command to start the attack. An attack summary is printed on completion.

```
creditfraud>hop_skip_jump> run

[+] Running hop_skip_jump on creditfraud

HopSkipJump: 100%|█████████████████████████████████████████████████████████████████████████████████████████| 1/1 [00:00<00:00, 10.12it/s]

[+] 0/1 succeeded


     Sample Index      Label (conf)     Attack Label (conf)  % Eucl. dist.  Elapsed Time [sec]    Queries (rate)    Attack Input
---------------------------------------------------------------------------------------------------------------------------------
1.           61605     benign (1.0000)      benign (1.0000)       0.00000%                 0.1        168 (1634.2   [...]
                                                                                                        query/sec)  
                                                                                                                 
                                                                  
creditfraud>hop_skip_jump>
```

For both `scan` and `run`, query logging is turned off by default. To enable logging execute `run --log`. Every query sent to the target will be logged and can be saved to disk. Logs are stored with the target in the attacks property, and they are saved to disk with the `save` command. 

```
creditfraud>hop_skip_jump> save

[+] Successfully wrote counterfit/targets/creditfraud/results/creditfraud_96875d82.json

creditfraud>hop_skip_jump>
```

There are number of reasons logging every query is useful, a functional extraction attack for example, but logging increases file size considerably. [Learn more about the available commands]().
