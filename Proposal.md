
***
Author: TING-WEI SU 

Email: willytwsu@tamu.edu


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
2. Backpropagation phase
3. Compression phase
4. Checkpoints phase

Plot example:
![Plot process](<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers tags lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile host=\&quot;app.diagrams.net\&quot; modified=\&quot;2022-03-29T19:22:12.014Z\&quot; agent=\&quot;5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/99.0.4844.83 Safari/537.36\&quot; etag=\&quot;Khb6ZCleqKWcsTAyAKzc\&quot; version=\&quot;17.2.5\&quot; type=\&quot;google\&quot;&gt;&lt;diagram id=\&quot;H0sukd0W0j0DACAbdFw1\&quot; name=\&quot;Page-1\&quot;&gt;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&lt;/diagram&gt;&lt;/mxfile&gt;&quot;}"></div> <script type="text/javascript" src="https://viewer.diagrams.net/js/viewer-static.min.js"></script>)

The plotting process can be analogous to using the disk as a memory. 
So if I could reduce the disk I/O operation, I could speed up the plotting process.

# Possible attack
## Hellman attack

## Construct plot after receiving challenge attack

***

***
