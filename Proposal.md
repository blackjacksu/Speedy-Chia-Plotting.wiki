
***
Author: TING-WEI SU 

Email: willytwsu@tamu.edu

Google docs link: https://docs.google.com/document/d/e/2PACX-1vQPmx1haAd4kVW2XhYWK93dULtzv8Pew44CWqAOdm9q6qMFqsC2YmlUwelxI30JnjEzwEjdW9385wAt/pub


# Introduction
Chia network core element:
* Plotting -> Farming -> Verifying
* Consensus algorithm: VDF

![Plot table](https://github.com/blackjacksu/Speedy-Chia-Plotting/blob/main/Picture/Chia_Plot_Table.jpg)
![VDF](https://github.com/blackjacksu/Speedy-Chia-Plotting/blob/main/Picture/Chia_VDF.jpg)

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

### For Plotting: 
Time: 16 hours (957 mins) for each plot with k=32 using the following computer spec.

* Processor: AMD Ryzen 5 3600 6-Core Processor

* Memory: G-Skill 64 GB DDR4 3000MHz

* Storage: GIGABYTE AORUS NVMe Gen4 SSD 1 TB

Assuming we initiate our plot with k = 32 (F_size = 101 GB), the expected plotting time in total will be:

50 PB plots => 50,000,000 (GB) / 101 (GB) * 16 (hours) = 7,920,792 (hours) ~ 11001 months

400 PB plots => 400,000,000 (GB) / 101 (GB) * 16 (hours) = 63,366,336 (hours) ~ 88008 months

* Multithreading will eliminate the plot time with parallelism.

### For Farming: 
Expected rewarding (According to current network space)
Assuming we have 50 PB plot, the expected time for rewarding is 3 months for 1 XCH ($70).  
Cost: 
SSD disk (20TB each): $7,500,000 USD for 1500 SSD Disks

Assuming we have 400 PB plot, the expected time for rewarding is 1 month for 1 XCH ($70).  
Cost: 
SSD disk (20TB each): $60,000,000 USD for 120,000 SSD Disks

### Plotting vs Farming
Plot: 
* Disk table generation
* Required huge CPU computing resource
* SSD is recommended 


Farm:
* Disk table lookup for proof
* Little CPU resource
* HDD is recommended



## Motivation
The plotting stage is a huge disk I/O related stage. 
1. Forward propagation phase
  - The purpose of the forward propagation phase is to compute all tables where the matching conditions are met
2. Backpropagation phase
  - The purpose of the backpropagation step is to remove data which is not useful for finding proofs
3. Compression phase
  - The purpose of phase 3 is to convert from the (pos, offset) format, which requires tables to be sorted according to their bucket_ids for retrieval, to a double pointer format
4. Checkpoints phase

Plot example:
![Plot process draw io](https://github.com/blackjacksu/Speedy-Chia-Plotting/blob/main/Picture/Chia_Plot_Process.jpeg)



The plotting process can be analogous to using the disk as a memory. During plotting, multiple disk write and wipe-out is operating. If I could eliminate the disk operation within the plotting process, I could reduce the plotting time. I am proposing a circuit to speed up the plotting process by reducing the disk operation. 

Two possible methods:
1. Faster on-chip sorting circuit
2. Embedded the f1, f2, ... f7 function in the circuit

# Possible attack
## Hellman attack

## Construct plot after receiving challenge attack

***

***
