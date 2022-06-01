Once your robot is set up in HS4, you'll find a new device created for it along with a few different device features.

[[/images/i7_device.png]]

- **Status** - Shows the status of the robot
    - **On Home Base** - The robot is on its charging dock
    - **Cleaning** - The robot is currently on a cleaning job
    - **Job Paused** - The robot is on a job, but the job is currently paused
    - **Off Base** - The robot is off its charging dock and isn't running a job
    - **Stuck** - The robot is stuck and needs your help
    - **Returning To Home Base** - The robot is returning to its charging dock, but not as part of a job. Most likely
      you pressed the home button.
    - **Emptying Bin** - The robot is auto-emptying its bin (i, j, and s series), but not as part of a job. Most likely
      you pressed the Empty Bin button.
    - **Mapping Run** - The robot is on a mapping run
- **Job Phase** - Shows what phase of a cleaning job the robot is currently doing
    - **No Job** - The robot is currently not on a job. This will always be the case when the Status is not Cleaning,
      Returning To Home Base, or Emptying Bin
    - **Cleaning** - The robot is actively cleaning your space
    - **Charging** - The robot is on its charging dock and recharging before it heads back out to resume cleaning
      ("Recharge and Resume"; 900, i, j, and s series)
    - **Emptying Bin** - The robot is currently auto-emptying its bin (i, j, and s series)
    - **Returning to Home Base to Recharge** - The robot's battery is low and it's making its way back to the charging
      dock to recharge before resuming cleaning
    - **Finished, Returning To Home Base** - The robot is finished cleaning and is making its way back to the charging
      dock, at which point the job will be complete
- **Battery** - Shows the level of the robot's battery
- **Bin/Tank** - Shows the status of the robot's dust bin (vacuums) or water tank (mops)
    - **OK** - The bin or tank is present and is OK
    - **Full** - The dust bin is full (vacuums)
    - **Empty** - The water tank level is low, or the tank is not present in the robot (mops)
    - **Removed** - The dust bin is not present in the robot (vacuums)
    - **Lid Open** - The water tank's lid is open (mops)
- **Pad** - Shows the status of the attached mopping pad (mops only)
    - **None** - No pad is attached, or the attached pad was not recognized
    - **Disposable Wet** - A disposable wet mopping pad is attached
    - **Disposable Dry** - A disposable dry mopping pad is attached
    - **Reusable Wet** - A reusable (washable) wet mopping pad is attached
    - **Reusable Dry** - A reusable (washable) dry mopping pad is attached
- **Readiness** - Shows whether the robot is ready to start or resume a job
    - This status is communicated from the robot as a numerical code; if the plugin receives a code that it doesn't
      recognize then it will display "Not Ready", otherwise it will display the specific scenario which renders the
      robot not ready
- **Error** - Shows an error code if the robot encounters an error
    - Error Message Charts:
      [600 series](https://homesupport.irobot.com/s/article/641),
      [700 series](https://homesupport.irobot.com/s/article/5710),
      [800 series](https://homesupport.irobot.com/s/article/7265),
      [900 series](https://homesupport.irobot.com/s/article/9024),
      [i series](https://homesupport.irobot.com/s/article/19553),
      [s series](https://homesupport.irobot.com/s/article/20718),
      [Braava jet m series](https://homesupport.irobot.com/s/article/21111)

## Controlling the Robot

A few controls are available on the "Status" feature.

- **Clean** - Starts the robot on a new "clean everywhere" job.
  - This only works if the robot's status is presently "On Home Base" or "Off Base"
  - To start a new job in the middle of a job, you must first abort the job
- **Pause** - Pauses an ongoing job.
- **Resume** - Resumes a paused job.
  - This only works if the robot's status is presently "Job Paused"
- **Abort Job** - Immediately cancels an ongoing job. You won't be able to resume the job later.
  - This only works if the robot's status is presently "Cleaning", "Job Paused", "Returning To Home Base", or "Mapping Run"
  - If your robot supports Clean Map reports, then after aborting a job the robot won't respond to any further commands
    until it finishes saving its Clean Map.
- **Return To Home Base** - Sends the robot back to its home base dock.
  - This only works if the robot's status is presently "Job Paused" or "Off Base"
  - To send a robot back to its home base in the middle of a job, you must first pause or abort the job
- **Locate** - Makes the robot play a tone to assist in locating it
- **Empty Bin** - *(Clean Base only)* Initiates an empty bin cycle
  - This only works if the robot's status is presently "On Home Base"
- **Mapping Run** - *(Smart navigation robots only)* Sends the robot on a [mapping run](https://homesupport.irobot.com/s/article/64102#MappingRuns)
  - This only works if the robot's status is presently "On Home Base" or "Off Base"
