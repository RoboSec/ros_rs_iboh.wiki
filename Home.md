**iBOH** is a robotic head and represents the technological component of the RoboSec robot patrol, able to adapt, manage and configure itself on all platforms mechanically different necessary to satisfy different environmental needs. Indoor, outdoor, light, dark, floors or uneven road surfaces, off road or mixed environments, slopes etc. iBOH is the versatile element that thanks to its software architecture allows you to quickly redesign unmanned vehicles with dedicated mechanics and with specific needs.

# ros_rs_iboh
This is the repository that contains all the packages required to configure and start all the modules that enable the capabilities of the robotic head.

## Components
* **iboh**: the meta-package to aggregate the other sub-packages
* **iboh_description**: package that contains the model of the robotic head
* **iboh_base**: package that contains the configurations, the nodes and the launch files to start each sensor
* **iboh_bringup**: package that contains upstart setup and launch files 
