# Use case diagram
![Use Case diagram of SofTest prototype](https://yuml.me/fc7abfbf.svg)

SofTest was planned to have a GUI, and a central File Manager class that managed all file interactions. Due to time constraints and client feedback, the GUI was cut and file management was integrated into each class that required it. An XMachine class was created that is utilised within all classes to provide the model formal specifications of Stream X-Machines.

# Command Line Interface
The prototype for the Command Line Interface was developed using [cli-output](https://pradyunsg.me/cli-output/). This tool allows for command line states to be modeled and depicted using an online tool. 
## CLI-output testing
### Parsing Mode:  
`Please enter your file directory:`  
`+++`  
`File not found.`  
`+++`  
`File not suitable type.`  
`+++`  
`Parsing file.`  
`+++`  
`X Machine found with following properties:`  
`Inputs`  
`Outputs`  
`States`  
`Memory`  
`Initial State`  
`Initial Memory`  
`Functions`  
`External Functions`  
`Transitions`  
`+++`  
`There were some errors in the file, these lines weren't parsed:`  
`Line 2`  
`Line 8`  
  
### Testing Mode:
`Please enter your file directory:`  
`+++`  
`File not found. `  
`+++`  
`File not suitable type.`  
`+++`  `  
`Parsing file.  `  
`+++`  `  
`X Machine found`  
`+++`  
`Found following missing states:`  
`Missing state x`  
`Missing state y`  
`+++`  
`Found following extra states:`  
`Extra state x`  
`Extra state y`  
`+++`  
`Found following missing transitions:`  
`Missing transitions x`  
`Missing transitions y`  
`+++`  
`Found following extra transitions:`  
`Extra transition x`  
`Extra transition y`  
`+++`  
`Found following misdirecting transitions:`  
`Misdirecting transitions x`  
`Misdirecting transitions y`  
`+++`  
`Found following IO errors:`  
`IO error x`  
`IO error y`  
`+++`  
`Found following inaccessible states:`  
`Inaccessible state x`  
`Inaccessible state y`  
`+++`  
`Would you like to simplify the tests?`  
`+++`  
`You need to implement the states:`  
`state x, state y`  
`You need to remove the states:`  
`state x, state y`  
`You need to implement the transitions:`  
`transition x, transition y`  
`You need to remove the transitions:`  
`transition x, transition y`  
`You need to redirect the transitions:`  
`transition x, transition y`  
`You need to fix the transitions:`  
`transition x, transition y`  
`You need to have a transition for states:`  
`state x, state y`  
`+++`  
`Would you like to save the tests?`  
  
## User Acceptance
Focus groups generally found the design simplistic to use, and identified that the proposed interface did not overwhelm the users. Many potential users said they would have preferred a traditional GUI instead.