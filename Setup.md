# Setup

Install the iRobot plugin from the HS4 plugin store. Once installed and running, go to the Manage Robots page by either
selecting Plugins > iRobot > Manage Robots in the top menu, or go to the Devices page, click or tap on Add Device, then
select iRobot. Once you're on the Manage Robots page, you will see an interface like this:

[[/images/robots_page.png]]

The Robots section at the top shows all robots currently being monitored by the iRobot plugin. Naturally, no robots will
be shown immediately after you install the plugin for the first time. Click or tap on Discover Robots to attempt to
auto-discover robots on your local network. Under normal circumstances, this should work properly and you should see all
iRobot robots that are connected to the same network as your HS4 HomeTroller. However, this might not work reliably on
some networks, and in this case you will need to manually get your robot's IP address from the iRobot mobile app. Go to
Robot Settings, then Wi-Fi Settings, and tap on Robot Wi-Fi Details. The robot's IP address will be shown under the IP
Address heading.

You can add a robot to HS4 directly after auto-discovering it, but you will need the robot's password to do so. This
password is unique to each robot and is different from your iRobot Cloud password. Most likely, you'll want to use the
Cloud Add feature to add your robots.

To use Cloud Add, enter your iRobot account email address and password in the appropriate fields under the Cloud Add
heading, then press Login. The plugin will authenticate with the iRobot cloud, and if successful you will see all robots
linked to your iRobot account listed below. Press the Add button next to a robot to open the Add Robot dialog, which
will automatically be filled out with the robot's IP address, BLID, and password. If the robot couldn't be discovered on
your network, then the IP address field will be blank and you will need to provide it manually by retrieving it from
your iRobot mobile app as described above.

This initial login process is the only time that the iRobot plugin connects to the iRobot cloud, and therefore this is
the only time when an Internet connection is required.
