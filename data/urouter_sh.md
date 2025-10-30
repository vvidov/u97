[📋 Table of Contents](../toc.md)

---

# urouter.sh

Unix script for starting the Uniface Router.

urouter.sh

## Description

The urouter.sh file is a shell script that starts the Uniface Router, and ensures that it is restarted in case of failure. By default, the Uniface Router is restarted every time it fails for an unknown reason, and the last three core dumps are stored.

You can edit this file to change how the Uniface Router recovers from crashes. 

## Contents

    # This script is to restart a failing Uniface URouter.
    # The 3 last core dumps will be saved.
    # Call this script with the urouter command line switches 
    
    LOG=./core                                # The logfile you like to store`
    NUM=0                                     # Init
    
    while :
    do
      echo "Run: $urouter $*"                 # Print the Router Startup 
      $urouter $*                             # Startup the Router + commandline 
      STATUS=$?                               # Status of an ended URouter
      echo "Status: $STATUS"                  # Print status
      NUM=`expr $NUM + 1`                     # Next number for stored LOG file
      sleep 10                                # Wait 10 seconds
      [ -f "$LOG"     ] && mv $LOG $LOG.$NUM  # Copy the LOG file if exist
      [ "$NUM" -ge 3  ] && NUM=0              # Store the last 3 LOG files only 
      [ "$STATUS" = 0 ] && exit               # End of script if status = 0 
    done

**Related Information**  

[Configure Uniface Router Recovery](ConfigureURouterCrashBehavior.md "If the Uniface Router fails for some reason, it is automatically restarted.")