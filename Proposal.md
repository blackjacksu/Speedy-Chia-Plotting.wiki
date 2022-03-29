Author: TING-WEI SU 

Email: willytwsu@tamu.edu


# Introduction
## Statistic
Chia coin price: ~$70 USD

Chia Network Space (Global): 29,000,000 (TiB) = 29,000 (PiB) = 29 (EiB)

Block Rate: 4608 block/day (Decrease every three years)

### Space parameter in Plot
When k=32, meaning there are 2^32 entries in each table, 7 tables in total will be generated and written on the hard disk temporarily. 
Temporary space is approximately 6 times than final plot size
k = 32
Temporary space required: (~3.75 * k * 2^k Bytes)
= 515 (GB)
Final Plot File Size: (~0.762 * k * 2^k Bytes)
= 104.7 (GB)

k = 33
Temporary space required: (~3.75 * k * 2^k Bytes)
= 1063 (GB)
Final Plot File Size: (~0.762 * k * 2^k Bytes)
= 216 (GB)
### For plotting: 
Assuming we have 50 PB plot, the expected plotting time with (6-7 hours for each plot).

Assuming we have 400 PB plot, the expected plotting time with (6-7 hours for each plot).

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
