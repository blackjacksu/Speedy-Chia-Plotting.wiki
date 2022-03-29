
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
![Plot process draw io](https://github.com/blackjacksu/Speedy-Chia-Plotting/blob/main/Picture/Chia_Plot_Process.jpeg)
![Plot process export](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Project%20Chia#R7V1dc9o4FP01nqEPyWDZYPMYkrR9SHY7zc60%2B5QxIMAbY7FGNLC%2FfiXbAqwrEieB6KY4s7PFQpalc%2B4VR1cfdrzL2epLFs2nt2xEE4e0RyvHu3KI%2BOt44h%2BZsi5SAr9bJEyyeFQkuduEu%2Fg%2FWia2y9RlPKKLSkbOWMLjeTVxyNKUDnklLcoy9ljNNmZJ9anzaEJBwt0wSmDqj3jEp0VqSIJt%2BlcaT6bqyW63V3wzi1TmsiWLaTRijztJ3rXjXWaM8eLTbHVJEwmewqW47%2FOebzcVy2jK69xw3f76Z6%2BzvP%2Bj%2F%2BXn9HIVjwfx7VlZyq8oWdJqbflaQZCxZTqispS24%2FUfpzGnd%2FNoKL99FKSLtCmfJeLKFR%2FL8mjG6WpvRd1N84XdUDajPFuLLOUNflmFdfXycQu%2Fq6xjugO9qnlUMj7ZFLwFRXwocXkBRgRg5GLDqGsbIw9gRLBhFNrGyAcYedgwctu2QeoAkHx0IBHbIHUBSOfn5%2Bhgqttxb4zu4DgF0JhIz%2B91A9LrYIPLfh8e7kcLnQ%2FaVwU9gNa41f5kHSe3g0w9qYdVgHLxAWXd%2FVyoxcctgg8o6zrKhYJ83PLwAWVfTLlQlo9bPkKkrCsqF4pzDJIKAGVfU7lQoQub2sgqfMaFoGeHen0HMoT%2BaF81eNAfEQSmwipMnnXL8qAzIohN6TBZVwwedECCDibfulzw4HgZQYRKh8m6VvAMA2V8MNnvwuEIGYOkAkDV7cSPJ6kUVUjjVBpgHevduQ9HypgiVTpe1lWCbxowI4hVdXrY9JRvGjAjCFYBpOz7IBToKKJVOlL2VZVvGjAjCFcBpKwLK984TkaIlHVt5UOljkFbAaAQaCso1nGFq3TMEMgr09QWpnAVgMy6blDxsx3I%2FooGAh%2FShvEY0XBexWTBM%2FZAL1nCMpGSslTk7I%2FjJNGSoiSepOJyKICiIr0vYYyHUXJRfjGLRyP5GCMJVZrGLOXlcjvXPwwvpF3lxTRV1DXQ4h1tnQTsJhUt5HRo6WoDkq7BXd6XFtgnO6SbSPQHmfg04XnDi5RR%2FEtkHSbRoqhG99%2BlXDHZzxdubq5EFh7zkkqV%2BC3P0vZ3s9UrfEGHPGZppfytqajEQTR8mOT0nQ0Li7gQ%2BbLJoCV%2Bz87b%2BZ9DhPwT%2F7%2BUXcHzqZ9eXtckWrMlv8ho9PJ7RbWXs9R4n0O83ms%2F5c%2Bc65VYzKPUiKO0%2BbNFbvQSQNct8ZhzCVIOfp5lHM3iZF1kEndHs3n%2BpedJR3mIhIfc56tu9a%2BqpZTPl4XEXLjuEDZ%2FrKoszLuo9etaEr6lIXG6vyGqgzkrux5Z0BnZeZreIvdALXobN8Ym6VVtoajqIcxo1ZiRPTP6lBd8VZRju85DCbDcIJGbyXNVv%2FiIdtN5wmyca%2BIIEdInCKhoeqGPYE2%2FUS%2F0ZFVFMtBJIi3Xa69PbTRzo5mx%2FzgF79md%2BPV%2BnA4lFV7VVSbxgGaRdKEZS9kz%2Ff5jOU7PkZReAIYwy7RwR29DGBxbN4qoUUSNIsIM%2BnYU07qcRuK%2FsFX%2BBKJowyHYmCeMo2hMLULuUVT1ELgvKB2haEx9R5CdZuhcSB2ovMFtvKHxhpP3hvPz809OB4OuOwwbDyssPl2Ljk0Z9ut7iuiTPpb6HgR9FC2ph3znSuuIUNT9xMYIsuPPi5lHWTS7v81ZKe9KB4v5Tq0PH4WsEdQyl1SJRtS%2Ft3bOD7G6I4kGNOmzbEQz9dQRHUfLZNuGNy398NQajv2nAXRUlsp6PLUe5PBrP%2BDisl6odvvhOV%2FC%2FlL0AC4pQ7C1D9sy9ABuBYEru6wfYGYdJQJtqY0OJuvrzwO4%2BwNdx2R%2F7XmA86gEHSf7S88Dw1lmiLb1YVt2HsDdH5h29WFbch7Atc3jlpRS9tfn68dJIBBTpl0gCPb1AaTse6Fp8weCfX3wXDPbSCmqqjaFYFstgMq6sApNR5sh7Kjsi6sQKnUM4goAZV9dhcazzRBt7NMxs6%2BwQtOebUwb%2BwBk1oVDCDX8HctkKHcg6z1urSBqi2k0lx%2FHCV1dyCPoBTg0HZUfr%2FIVhfGwCl6dTWB0BI6qfxbY3UCfATeVltEk4vGvavEmMMsnfGNxyvfzRnoaHwu2zIa0vGtLybMFeR2tIB5lE8pBQTm3m2a%2FgW4oqgG9RioXomL8N2aYaASHryRYK8d%2FZ3r3bzyUhDh15nPa8xWcgiFO59rLGUx5nNHFzqREUfCeWQlJ%2BI2cA6jaSv0pB%2FGs%2BL98S2thV3MJXQ5mJ5%2Bde8GG0vINGmVhzoaqXRt8wmn2dupncqm2%2BrVW9vM2o1RZ2Hi8oMexFDgMOnI%2F3%2F4IvYB%2BtJH%2Bu1u3G9jox30FHbkjcA1Hbt3If7yr77adlBzHSXvPOmmgoiTryiNfazPK1bU7juezPTjKhGTimAc2zPuqB9e1hBeo6qDqbF1D6ORd9%2F%2F34CD3piFqSwIWntw2%2FBW0P20YaKeM2I8ub56Gaq4e4GQ9%2FuAaXnEAZZVtnOxHll3DGw7sH8QLcLIeVnYN7zewP1MIcLIeVHaRvt0AIGU%2FquwaXm%2BAaNJeR8x%2BTNk1vNwA0bQ9AAyBWDBN3COYNgxdTS8ggArptD2ACoEbIp2316FCoK5UydgO5AVQ2RdYBAp2FBP3ACr7GkuNZJBpLIAUAo1FsE%2Fd66AhkFkE%2B9w9wMy%2BfCBQyzdxxpyaToWqrgepet9AI4GDiO8NU2L4oh%2Fda58pGysktmjinRvVX%2FvSfe3cqD5kBQUde26UmFZJNBTXYKYuxT1im2I4Wlw1%2Fa0govrD6NrubVXJu6rPNa05PEGu9Glt%2B2QZBsukIavsgaue5VkXMh4cr%2B8sTTlxugKCji4YM5izRcOV4MFFxxWMVQyhhDxBqkIPHVUh4EXq77vykmV8yiYsjZLrbaqG4DbPDWPzksp%2FKOfrEr1oyVmVaLqK%2Bc%2Bdz3%2FLos5Fn1NcXq3KovOLtbpIRYt%2F7l4Ut3XU5fa2%2FErdp%2FNYtTKHeJ8%2Fe%2BLvBeMPAVcu9J8EtmS6UPJP5CycBZpM7bHKGw0AxsiARbwolFjfoQyevZ%2Bb4psfpZ8cyB%2FB6TjQHTdbFN4nZKlemozBH38rdwzquuOezQzv5Y41wmsn446BdXc0vGm6ea%2FfMaPQ4jJjcmvVNtwlD4m%2FZSO5%2FeL6fw%3D%3D)


The plotting process can be analogous to using the disk as a memory. 
So if I could reduce the disk I/O operation, I could speed up the plotting process.

# Possible attack
## Hellman attack

## Construct plot after receiving challenge attack

***

***
