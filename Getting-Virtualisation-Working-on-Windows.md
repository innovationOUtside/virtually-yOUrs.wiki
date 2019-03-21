Virtualbox can be used on Windows computers to run virtual machines either directly, via a provisioner such as `vagrant`, or in the form of Docker containers using the Docker Toolbox. *Windows 10 Professional can run Docker containers natively, but other editions of Windows require you to use Docker Toolbox.*

When you try to run a virtualised application using VirtualBox / Docker Toolbox for the first time, you may find that you get a timeout error trying to launch the application:

You might also come across a VirtualBox error message along the lines of: `VT-x is not available. (VERR_VMX_NO_VMX)`


## ZEROTH THINGS FIRST...


Virtual machines takes up space... and CPU memory. If you have a 2GB processor on your computer, it may struggle to run virtualised applications as well as it's own operating system...

Virtualised applications are distributed as a base *image*, which is cached by your virtual machine runner (Virtualbox or Docker, for example), and from which machine *instances* are generated.

If a virtualised application is downloaded as a 4GB Virtualbox box or a 2GB Docker container, a running instance of that application will also unpack to *at least* that size.

Ideally, you want to have at least 20GB free on your computer *after* you have installed the VM / Docker images: computers without much free disk space can get very unhappy and bad things may happen if they try to update themselves when free memory is running low... So check how much memory you have free *before* you download, install and run a virtualised application.


### Running Virtualbox Virtual Machines Using Vagrant

*This applies to courses: __TM351__*

If you are running virtual machines using the `vagrant` provisioner (for example, the TM351 VM), `vagrant` will make a cached copy of the box *image*, in addition to a copy cached by Virtualbox; the actual *instance* of the VM that Virtualbox runs will take up even more space. A 4GB VM base image could consume up to 20GB when everything is cached, unpacked and running. Ideally, you want to have at least 20GB free on your computer *after* you have installed the VM (computers without much free disk space can get very unhappy...). So check how much memory you have free *before* you install the VM, and maybe do some housekeeping.

Virtualbox and vagrant have particular default preferences about what goes where. On Windows, we have tested the VM against a default installation on the C: drive. If you have tried to install the VM somewhere other than the suggested default, that may cause issues, particularly if you have tried to install things on another drive. (You may have tried to do this because of a lack of spare memory on C:, for example.) For instructions on how to work on another drive, see here: https://learn2.open.ac.uk/mod/forumng/discuss.php?d=2685893#p19285763 but otherwise you're on your own debugging any issues that arise from this sort of installation...

If you have a computer that is low on resources, you could try upping the timeout period in the Vagrantfile and see if that helps (it will mean you have to possibly sit through a long, fruitless, restart attempt though...) . 
Add the following line to the `Vagrantfile` just after the line `Vagrant.configure("2") do |config|`, bearing in mind that the default timeout period is 300 seconds, and then try a `vagrant reload`.

`config.vm.boot_timeout=400`

If you're still without a working VM, it's time to start looking at your computer settings...


### Running Docker Using Docker Toolbox
*This applies to courses: __S397__*

We're using Docker Toolbox for the first time... Any issues we find we'll add here...

## IN CASE OF PROBLEMS, FIRST THING TO TRY

- VirtualBox doesn't like Windows' Hyper-V virtualisation very much when you try to run a Virtualbox virtual machine, or Docker in Virtualbox using Docker Toolbox; to run properly, Hyper-V needs to be disabled. According to [this Microsoft support issue](https://support.microsoft.com/en-gb/help/3204980/virtualization-applications-do-not-work-together-with-hyper-v--device):

1. In Control Panel, select __Programs and Features__.
2. Select __Turn Windows features on or off__.
3. Expand __Hyper-V__, expand __Hyper-V Platform__, and then clear the __Hyper-V Hypervisor__ check box.

Other commentators suggest unchecking the (top) Hyper-V box to disable Hyper-V completely.

For an alternative approach to disabling Hyper-V, see https://www.isunshare.com/blog/how-to-disable-or-turn-off-hyper-v-in-windows-10-four-options/ .

Restart your computer and try to run Virtualbox / Docker Toolbox again.

If that doesn't work, get a little bit superstitious. Uninstall and reinstall VirtualBox, maybe switch your computer off and on again somewhere along the way!, and then try to start your virtualised application again.



## IF THAT STILL DOESN'T WORK, SECOND THING TO TRY

At this point, the feeling seems to be you need to check the lower level virtualisation settings of your computer, particularly on a laptop, where vendors seem to like to disable virtualisation support.

You can check hardware virtualisation support on your computer in one of two ways:

### Checking hardware virtualisation method 1 - download and run a diagnostic tool

- on an Intel machine, check virtualisation is possible: download the [Intel Processor Identification Utility](https://www.intel.com/content/www/us/en/support/processors/processor-utilities-and-programs/intel-processor-identification-utility.html) and run it; in the CPU Technologies tab, check that the Intel Virtualisation Technology status is Yes; 

- on an AMD machine, check virtualisation is possible: download the [AMD Virtualization Technology and Microsoft Hyper-V System Compatibility Check Utility](http://support.amd.com/en-us/search/utilities?k=virtualization), run it and look for positive mentions of virtualisation (?!)

### Checking hardware virtualisation method 2 - the manual approach

You can also identify the processor type manually and look up details of its hardware virtualisation support capabilities. Identify what processor your computer has (eg https://www.computerhope.com/issues/ch000046.htm ) and then enter the processor type in the "search specifications" box at the top right of https://ark.intel.com/ .
For example, a search on i3-5005U returns: https://ark.intel.com/products/84695/Intel-Core-i3-5005U-Processor-3M-Cache-2_00-GHz which does support hardware virtualisation.

Even if hardware virtualisation is available, it may not be enabled__. One way to check whether it is enabled is to run the `systeminfo` command in a command prompt:

```
Hyper-V Requirements:  VM Monitor Mode Extensions: Yes
                       Virtualization Enabled In Firmware: No
                       Second Level Address Translation: Yes
                       Data Execution Prevention Available: Yes
```

In some cases, ypou may find that virtualization show as enabled via `systeminfo` but it is actually disabled in the BIOS under `System Security` where it needs to be `Re-enabled`.

If virtualisation is not enabled in firmware / BIOS, you'll need to enable hardware virtualisation support, as described in the next section....

## Enabling Hardware virtualisation support

If hardware virtualisation is available and it is currently disabled, you need to enable it. 

This requires:

- entering the BIOS
- enabling hardware virtualisation
- restarting your computer

Because of the range of machine specs/platforms the only advice I can give is generic for enabling hardware virtualisation, which you need to do in your BIOS.

Steps 1-5 of the guidance here https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/virtualization/sect-virtualization-troubleshooting-enabling_intel_vt_and_amd_v_virtualization_hardware_extensions_in_bios describe what settings you need to change. 

This example https://www.bleepingcomputer.com/tutorials/how-to-enable-cpu-virtualization-in-your-computer-bios/ shows a walkthrough on one particular motherboard.

For advice on reaching the BIOS on your computer, do a web search for:

 `access bios YOUR_MAKE_OF_COMPUTER`

This may also help: https://www.lifewire.com/how-to-enter-bios-2624481

Different manufacturers may present slightly different screens.

Reports include:

- Lenovo Laptop, Windows 10: "pressing F2 during boot to access UEFI either doesn't work or is easy to miss. I found that the easiest way to get access was by following the instructions here: https://support.lenovo.com/us/en/solutions/HT500216 ".

Restart your machine and then try to run your virtualised application again. If it still doesn't work, check the Hyper-V virtualisation settings are still set correctly: https://www.isunshare.com/blog/how-to-disable-or-turn-off-hyper-v-in-windows-10-four-options/ and then try again.

If is still doesn't work, please let me know. If one of the above things *does* help your problem, please let us know which solution helped, what computer make / operating system you are using, and what error message you saw when you first tried to install and / or run your virtualised application...

