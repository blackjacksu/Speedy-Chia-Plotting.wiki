Author: TING-WEI SU 

Email: willytwsu@tamu.edu


# Introduction
## Statistic
Chia coin price: ~$70 USD

Chia Network Space (Global): 29,000,000 (TiB) = 29,000 (PiB) = 29 (EiB)

Block Rate: 4608 block/day (Decrease every three years)

### Space parameter in Plot (k = 30 ~ 50)
When k=32, meaning there are 2^32 entries in each table, 7 tables in total will be generated and written on the hard disk temporarily. 
Temporary space is approximately 5~6 times the final plot size

Temporary space required: (~3.75 * k * 2^k Bytes)

Final Plot File Size: (~0.762 * k * 2^k Bytes)

k = 32: T_size= 515 (GB), F_size = 101.4 (GB)

k = 33: T_size= 1063 (GB), F_size = 216 (GB)

### For plotting: 
Time: 6-7 hours for each plot with k=32 using the following computer spec.
CPU:
memory:
Disk: SSD

Assuming we initiate our plot with k = 32 (F_size = 101 GB), the expected plotting time in total will be:
50 PB plots => 50,000,000 (GB) / 101 (GB) * 6.5 (hours) = 3,217,821 (hours)
400 PB plots => 400,000,000 (GB) / 101 (GB) * 6.5 (hours) = 25,742,574 (hours)

### For Farming: 
Expected rewarding (According to current network space)
Assuming we have 50 PB plot, the expected time for rewarding is 3 months for 1 XCH ($70).  
Cost: 
SSD disk (20TB each): $7,500,000 USD for 1500 SSD Disks

Assuming we have 400 PB plot, the expected time for rewarding is 1 month for 1 XCH ($70).  
Cost: 
SSD disk (20TB each): $60,000,000 USD for 120,000 SSD Disks


# Speedy plotting
## Motivation
The plotting stage is a huge disk I/O related stage. So if I could reduce the disk I/O operation, I could speed up the plotting process.

## Methods


## Environment setup


# Possible attack
## Hellman attack

## Construct plot after receiving challenge attack
