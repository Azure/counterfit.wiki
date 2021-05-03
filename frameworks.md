# Frameworks
Counterfit uses existing adversarial ML frameworks for attack algorithms. Some of them are heavy to load and on start, makes for a slow experience. Instead, Counterfit loads a framework when requested with the load command. Each framework has its own baseclass that handles the information coming from a target class. You will notice not all attacks are in each framework – some are missing because they are Whitebox; others are missing due to incompatibility with Counterfit.

## TextAttack
Text Attack is one of the frameworks available to use in Counterfit and It focuses on adversarial attacks against language models. Text attack requires that self.X be a list of samples 

## Adversarial Robustness Toolkit 
TODO


