Dell Firmware option (Optiplex 5040)

1. SECURITY ==============
  . Internal HDD-0 Password: password travels with the HDD --> data protected even if it is placed into another computer
                           Must enter the password for protected HDD whenevere the drive is powered on.
  . TPM: Trusted Platform Module --> on --> visible to the OS. 
       --> clear --> clear the TPM owner info. 
       PPI Bypass for Enable commands: physical-presence-interface allow the OS to skip BIOS PPI user prompts
       PPI Bypass for Disable commands: ... skip BIOS PPI user promts when issuing Disable and Deactivate commands.
  . Computrace: from Absolute (r), agent communicates with Absolute Server intervals to provide tracking service (consent to the transmission of information)
  . Chassis Intrusion: Enable the intrusion detection (report during POST or not) 
  . CPU XD (execute disable) mode of the Processor --> OS can use this to hinder (ngan can) software exploits buffer overflows
  . Intel software guard extension (SGX) secured environment for running code/info in the context of the main OS

2. PERFORMANCE ===========
  . Multi core support?
  . Intel Speedstep: enable --> allows CPU perf. states to be adjustable
  . C state: sleep state enable (power saving idle)
  . TurboBoost: allow driver to increase the perf. of CPU or GPU

3. VIRTUALIZATION Support
  . Intel virtualization technology: enable Virtual Machine Monitor (VMM) to utilize the additional hardware capabilities provided by Intel virtual
  .  VT for Direct I/O: 

4. SYSTEM CONFIGURATION
  . Integrated NIC: 
         UEFI network stack: UEFI networking are installed/ available, allowing pre-OS and early OS network feature
         PXE: 
  . SATA operation: AHCI/ RAID ON mode
  . USB Powershare: charge usb from battery

5. MAINTENANCE 
  . Data wipe (wipe on next boot) adheres to SerialATA security erase and eMMC JEDEC Sanitize spec. --> Internal HDD, SSD, mSATA, eMMC



6. POWER MANAGEMENT =====
  . AC recover: turn on when power on 
  . Auto ON time: schedule to turn on PC
  . USB / LAN Wake up
  . S3 state: sleep state ..


