Welcome to the mnha-software-upgrade wiki!

- How to create device_list.yml

This file contains the information for the topology to upgrade.
All parameters are manditory. Its possible to have a device_list of only 1 node.
File can be named anything, must follow the attributes below and be yml formatted.
upgrade_utils.py has a means to generate this file in main function.

$ cat device_list.yml
zero:                       # Can be any name
 name: node0                # Can be any name
 ip: 5.6.7.8                # SSH IP of device
 port: 22                   # SSH port
 username: root             # User login ID
 passwd: password           # User password
 order: 2                   # order in which to upgrade devices.
 upgrade_image: /path/to/image.tgz  # path to image to upgrade to

one:
 name: node1
 ip: 5.6.7.9
 port: 22
 username: root
 passwd: password
 order: 1
 upgrade_image: /path/to/image.tgz

- How to add test cases
Add jsnapy test cases to  *.yml or define a new file. The test existing test cases can be found in the ./testfiles/*.yml
If a new file is added, it must be included in the doUpgrade.py

There are 2 phases of post upgrade. Post2 is a super set of post1. Post1 must be passed before allowing the SRG to come online. Once online,
Post 2 will be executed. Items such as FPC online, ICL up, and other basic HA functions will be checked in Post1.

     # basic sanity executed before any upgrades
     basic = ["basic-checks.yml", "ha-checks.yml"]

     # Metrics collected to be compared before and after device software upgrade
     # post1 is used to ensure basic components are available
     # post2 is comprehensive
     pre = post2 = ["device-checks.yml","fpc-checks.yml","interface-checks.yml",
                     "routing.yml", "basic-ha-checks.yml", "ha-checks.yml",
                     "firewall.yml", "bfd.yml"]
     post1 = ["basic-ha-checks.yml", "fpc-checks.yml", "bfd.yml"]

     # device_list.yml - formatted device with all devices that will be upgraded
     # device.yml      - default file. Will be rewritten everytime a new tests is performed
     start("device_list.yml", "device.yml", basic, pre, post1, post2)


- Service-redundancy-group 1
SRG1 specific checks are separated to another file. We cannot assume SRG1 is configured, so the tool will check before executing SRG1 testcases.
If configured, this check is added to pre-check and post1-check
SRG1 specific tests are in ha-srg1-checks.yml

- Routing protocols
Tool will check for BGP, OSPF, and ISIS and add neighbor checks accordingly.
If configured, this check is added to pre-check and post1-check

- .jsnapy directory contains configurations files
cat jsnapy.cfg
[DEFAULT]
config_file_path= ./               # current location of script to find the rest of the params
snapshot_path = ./snapshots        # location of test results
test_file_path = ./testfiles       # location of *yml testfiles

cat timers.cfg
[DEFAULT]
post_reboot_wait = 900.         # seconds to wait after installing the image before moving to next step. this is vital to let fpc come online
delete_config_wait = 600.       # seconds to wait after removing config, RE may spike after this operation so tests may fail.

logging.yml
Contains logging file location and levels. ./upgrade.log by default.

- avoid traffic loss during software upgrade procedure
The utility will failover traffic by moving the device into the offline state by configuring 'set chassis high-availability software-upgrade' and automatically set and unset the configuration as part of its procedure. However, the configuration below or similar needs to be already configured before attempting software upgrade to influence the routing where applicable. (It is not required, but traffic loss can happen if it is not configured).

This lets the infrastructure know to install this route upon failure/software-upgrade; therefore, the policy options will also be applied to influence the routing metric.

set chassis high-availability services-redundancy-group 0 install-on-failure-route 5.6.7.8
set policy-options policy-statement bgp-trust term 3 from condition ROUTE_EXISTS_INSTALL_ON_FAIL
set policy-options condition ROUTE_EXISTS_INSTALL_ON_FAIL if-route-exists 5.6.7.8/32
set policy-options condition ROUTE_EXISTS_INSTALL_ON_FAIL if-route-exists table inet.0
set policy-options policy-statement bgp-trust term 3 then metric 100
set policy-options policy-statement bgp-trust term 3 then accept



NOTE:
** Runtime exceptions can occur and are likely due to a non response from the device in question, so it is vital to run this in test_mode first.
furthermore, prompt mode allows for retests and give the user more control on the operation.

** To avoid traffic loss, install-on-failure-route should be used with the correct policy options

