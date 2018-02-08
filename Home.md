# TPM2.0-Module

### Introduction

A [Trusted Platform Module (TPM)](https://en.wikipedia.org/wiki/Trusted_Platform_Module) breakout board and module compatible with most modern PC motherboards that have a [Low Pin Count (LPC) Bus](https://en.wikipedia.org/wiki/Low_Pin_Count), usually a 20 pin header.

Hong's Electronics hardware is released under the CERN OHL 1.2 License: [CERN OHL 1.2](https://www.ohwr.org/documents/294)

### Why I made it

I recently built a "Gaming" PC and one of the components I noticed not populated on the motherboard was the TPM. Up to this point, every computer (All Laptops) I have purchased have had TPMs pre-packaged. Yes I could have bought this module for $20 - $50, but I found this as an opportunity to play around with Eagle CAD and build another PCB! The total cost of the module ended up being below $15, and it was pretty satisfying to have a Hong's Electronics product in my new PC.

### Current Developments

A board for security research is currently in development, it will feature test points and pads that can be easily accessed to monitor with an Oscilloscope, Chip Whisperer, or other hardware side channel analysis tools.

### TPM IC

This breakout board is based around the [Infineon SLB9665 TPM2.0](https://www.infineon.com/dgdl/Infineon-TPM+SLB+9665-DS-v10_15-EN.pdf?fileId=5546d4625185e0e201518b83d9273d87)

Want a DIY option? Order direct from OSHPark here:

<a href="https://oshpark.com/shared_projects/h6gDzXxI"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img></a>

### NIST Certification

The Infineon SLB9665 is [NIST FIPS 140-2 Level 1 compliant](http://csrc.nist.gov/groups/STM/cmvp/documents/140-1/140sp/140sp2556.pdf), tables 6, 7, and 8 detail approved cryptographic functions supported by the TPM.

![Board Top View](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/b4adfc460e5c0628bb4ad669562ea073.png)


![Board Bottom View](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/019dd968c2cf62de49fa7fd97b5da115.png)

### Assembled (Prototype) Units:

![](https://github.com/hongselectronics/TPM2.0-Module/blob/master/TPM_Proto_Production.jpg)

# Example of Installation

### Find the TPM Header on your motherboard (Usually labeled):

![](https://github.com/hongselectronics/TPM2.0-Module/blob/master/Example_TPM_Header.jpg)

### Installed on my new personal (Gaming) PC:

![](https://github.com/hongselectronics/TPM2.0-Module/blob/master/TPM_Installed_PC.jpg)

### BIOS:

![](https://github.com/hongselectronics/TPM2.0-Module/blob/master/TPM_BIOS_Setting.jpg)

# Additional Resources

![](https://github.com/hongselectronics/TPM2.0-Module/blob/master/TPM_Book.jpg)

A Practical Guide to TPM 2.0: Using the Trusted Platform Module in the New Age of Security 
by Will Arthur et al. 
Link: http://a.co/geJLQ1l
