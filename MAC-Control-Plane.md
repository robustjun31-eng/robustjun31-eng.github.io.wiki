# [Multiple Access Technologies]

1. TDMA (Time Division Multiple Access)
  - Provided a channel to one user for a short period of time. 
  - Highly dynamic: can reallocate the resource quickly.

  - Synchronization between stations
  - A reference signal needs to be periodically sent. 
  - Overhead for to access control

2. CDMA (Code Division Multiple Access)

3. SDMA (Space Division Multiple Access)
  
4. OFDMA (Orthogonal Frequency Division Multiple Access)

5. DAMA (Demand Assigned Multiple Access)


# [Link Optimization and Adaptation]
1. Link Adaptation: Dynamically altering transmission parameters such as power, modulation, coding rate to maximize data throughput based on the current signal quality. 

2. Adaptive Modulation and Coding(AMC)
  - When the signal is strong, the system uses high-order modulation and a high coding rate
  - When the signal degrades, it switches to robust, lower-order modulation.

# [Error Control Mechanism]
1. ARQ(Automatic Repeat Request): If a receiver detects an error in a packet, it discards it and requests a complete retransmission from the sender. 
2. HAQR(Hybrid ARQ): ARQ + FEC(Forward Error Correction). If a packet is corrupted, the receiver saves the bad data in a buffer. When the retransmission arrives, it combines the old and new signals to successfully decode the packet. 

# [Network and Resource Management]
  These high level functions oversee the entire network to guarantee Quality of Service and prevent congestion. 
1. Admission Control

2. Radio-Resource Management: 