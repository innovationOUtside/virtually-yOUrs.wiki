
The first thing to do is check hyper-V is disabled on the Windows side; https://www.isunshare.com/blog/how-to-disable-or-turn-off-hyper-v-in-windows-10-four-options/  VirtualBox requires Hyper-V to be disabled in order to run correctly.

If Hyper-V is enabled, disable it and then try to start the VM again.

If Hyper-V is disabled, but the VM still gets stuck waiting to launch, the next thing to do is check that your processor does support hardware virtualisation. Identify what processor your computer has (eg https://www.computerhope.com/issues/ch000046.htm ) and then enter the processor type in the "search specifications" box at the top right of https://ark.intel.com/ .

For example, a search on i3-5005U returns: https://ark.intel.com/products/84695/Intel-Core-i3-5005U-Processor-3M-Cache-2_00-GHz which does support hardware virtualisation.

The page https://www.intel.com/content/www/us/en/support/articles/000005486/processors.html also includes a download link to a utility that tells you if you processor supports hardware virtualisation.

 

If hardware virtualisation is available and it is currently disabled, you need to enable it. 

Because of the range of machine specs/platforms the only advice I can give is generic for enabling hardware virtualisation, which you need to do in your BIOS. Steps 1-5 of the guidance here https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/5/html/virtualization/sect-virtualization-troubleshooting-enabling_intel_vt_and_amd_v_virtualization_hardware_extensions_in_bios describe what settings you need to change. Here is another guide to how to enter the BIOS: https://www.lifewire.com/how-to-enter-bios-2624481

For advice on reaching the BIOS on your computer, do a web search for:

 access bios YOUR_MAKE_OF_COMPUTER




Different systems have different BIOS managers. Here are some examples of what to look for in BIOS settings when trying to enable virtualisation:

- https://www.bleepingcomputer.com/tutorials/how-to-enable-cpu-virtualization-in-your-computer-bios/ 
- https://www.howtogeek.com/213795/how-to-enable-intel-vt-x-in-your-computers-bios-or-uefi-firmware/

 

Once you have enabled hardware virtualisation in the BIOS, you will need to restart your machine. After restarting, try to launch the VM with vagrant up. If it still doesn't work, check the Hyper-V virtualisation settings are still set correctly: https://www.isunshare.com/blog/how-to-disable-or-turn-off-hyper-v-in-windows-10-four-options/ and then try again.

If is still doesn't work, please let me know via another comment. If one of the above things does help your problem, please let me know which, again via a comment...

 

One of last year’s students (Roger Jackson) posted this solution, which worked for him:

The settings for virtualisation are all on the motherboard BIOS. Be aware that messing about with BIOS settings can seriously damage your system, so don't alter more than you absolutely have to in any one visit to it. If you don't know how, this is how you get to it:

Close down all programmes and restart the computer.

BEFORE any windows start loading, you should see a screen displaying the motherboard/system manufacturer's logo and instructions on how to get to the BIOS (usually by pressing the delete or F2 key), you might have to be a bit quick off the mark to catch this, depending on how your system is set up.

Once in the BIOS, look for the CPU configuration (Googling your motherboard and getting its manual beforehand might be helpful (other search engines are available smile)), this may be inside an Advanced Options section (it is on my Asus board).

Among the CPU configuration options, there should be the option to enable/disable virtualisation, select enable.

Press the F10 key and choose the Yes option, your machine should then reboot.

If in any doubt, take it to your local PC repair/maintenance shop, For a few quid they will make the alteration, and most, near me at least, don't charge if the job cannot be done.

 
---
 
 
Different manufacturers / laptop vs desktop et have different actual settings, screens and menu options.
 