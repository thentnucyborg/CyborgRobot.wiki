## Introduction ##
The original mode selector box, then named startup box, was made by Jørgen Waløen for his masters thesis in 2017, and it was developed further by Areg Babayan for his masters thesis in 2019. Figures made by Babayan have (AB) behind and figures by Waløen (JW).

## Software Modifications 2019 ##
When powering on the Cyborg, Mode Selector waits for a ready signal from the cyborg base. Once the ready-signal is received, the available modes are presented on the screen and the user is prompted for input. When a valid sequence is chosen, the display tells which sequence is chosen, as well as an option to stop the sequence. If the running sequence is stopped, the user is once again prompted to chose a new sequence. A sequence diagram showing the interaction between the Mode Selector box and the Cyborg base is presented in Figure 5.1 (AB).

## Cyborg Base ## 
### start.py ###
This script initiates communication between the cyborg base and the **Mode Selector**, parses the input, and executes the chosen sequence. The original version of this script contained one loop, which initiated serial communication, and when a valid sequence input was received, the loop was terminated and the sequence executed. The modified version is made up of three loops, one indefinite outer loop, containing two more loops. The first inner loop handles execution of sequences, while the second inner loop handles termination of the active sequence. A activity diagram showing control flow for both the original and modified version of the script is seen in Figure 5.2 (AB).

### sequences.py ###
In the modified version of this script, the sequences in function _start_sequence_ are modified to return the number of bash instances spawned. An exception is made for the sequence for **Aria Demo**, which returns "-1". In addition, a second function, stop_sequence is added, which handles termination of sequences. For all other sequences than the **Aria Demo**, it terminates the proper number of bash instances, by searching for the pid(s) of the latest bash instance(s), and sending a SIGTERM signal. While for the **Aria Demo** sequence, the shutdown sequence script `shutdown_aria.sh` is run. 

## Mode Selector ## 
The software for the **Mode Selector** is modified to accommodate the changes made on the python scripts running on the Cyborg base.

### main.c ###
The portion of code responsible for presenting the menu on the display has been moved to `cyborg_menus.c`. Handling of the running marker has been implemented, and in addition presentation of the currently running mode on the display, together with the associated option to terminate.

### cyborg_menus ###
Two new functions have been added, `present_modes` and `present_current_mode`.
* `present_modes` - Contains the portion of code removed from main.c responsible for presenting the menu.
* `present_current_mode` - Presents the running sequence, together with the option to terminate.

## Scripts ##
### Shutdown Aria ###
The **Aria Demo**-mode differs from the other modes available, as it is run as an application, which can be shut down with a "SIGINT" signal. When shutting down **Aria Demo**, the **Shutdown ARIA** script is ran. This script runs the following sequence:

```bash
rosnode kill −a
killall −SIGINT demo
```

Where the first command kills all ROS-nodes, and the second one signals the demo application. 

## Adding new modes ##
Some changes apply to how new modes of operation are added. 
* `sequence.py` - New sequences are added here as before. In addition, the number of bash instances that are spawned when executing said sequence, need to be returned after the sequences are executed.
* `cyborg_menus.c` - The name of the new sequence is swapped with the desired sequence in function `present_modes`. A new case for the switch in function `present_current_mode` is added, along with the associated name and number.

The software is compiled and uploaded as described in Waløens masters thesis.

