# Monitoring
**Performance Monitor** is a program that allows realtime monitoring of hundreds of different system performance statistics, called **performance counters**.
Counters can be viewed in several ways, including line graph, histogram bar graph, and report views.
Every counter added to a graph is associated with a computer, a **performance object** (hardware or software component to be monitored), a performance counter (statistic), and an instance.

A **data collector set** captures counter statistics for later review.
A single data collector set can gather performance counter data from multiple VMs.
Event trace data cannot be combined with performance data in the same data collector set.
Expiration dates can be set for data collector sets, but if actively collecting data the expiration date will not stop collection.

A **performance alert** is a type of data collector set that can track system performance and log events in the application event log.

**Alerts** can be triggered when a **performance counter** value exceeds a certain threshold.
Only members of the local groups **Administrators** and **Performance Log Users** can create alerts, but the **Log on as a batch user** right must be granted to members of Performance Log Users.

A **hard fault** occurs when data is swapped between memory and disk.

### Performance counters
[Processor: % Processor Time]: #performance-counters 'Processor: % Processor Time&#10;Percentage of time that the processor is busy, a basic measure of computer activity&#10;85% or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 434'
[Processor: Interrupts/Sec]: #performance-counters 'Processor: Interrupts/Sec&#10;Number of hardware interrupts processor is servicing each second&#10;Must be baselined&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 435'
[System: Processor Queue Length]: #performance-counters 'System: Processor Queue Length&#10;Number of program threads waiting to be executed by the processor&#10;2 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 434'
[Server Work Queues: Queue Length]: #performance-counters 'Server Work Queues: Queue Length&#10;Number of requests waiting to use a specific processor&#10;4 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 434'
[Memory: Page Faults/Sec]: #performance-counters 'Memory: Page Faults/Sec&#10;Number of times per second that the code or data needed for processing is not found in memory&#10;5 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 435'
[Memory: Pages/Sec]: #performance-counters 'Memory: Pages/Sec&#10;Number of times per second that required information was not in RAM and had to be accessed from disk or had to be written to disk to make room in RAM&#10;20 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 435'
[Memory: Available MBytes]: #performance-counters 'Memory: Available MBytes&#10;Amount of available physical memory in MB&#10;At least 5% of physical memory is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[Memory: Committed Bytes]: #performance-counters 'Memory: Committed Bytes&#10;Amount of virtual memory that has space reserved on the disk paging file&#10;Should always be less than the amount of physical RAM&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[Memory: Pool Non-Paged Bytes]: #performance-counters 'Memory: Pool Non-Paged Bytes&#10;Size of an area in memory used by the operating system for objects that cannot be written to disk&#10;Should be stable, unless directly associated with increased server activity&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[PhysicalDisk: Disk Bytes/Sec]: #performance-counters 'PhysicalDisk: Disk Bytes/Sec&#10;Average number of bytes transferred to or from the disk each second&#10;Should be compared to baseline&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[PhysicalDisk: Avg. Disk Bytes/Transfer]: #performance-counters 'PhysicalDisk: Avg. Disk Bytes/Transfer&#10;Average number of bytes transferred during read and write operations&#10;Should be compared to baseline&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[PhysicalDisk: Current Disk Queue Length]: #performance-counters 'PhysicalDisk: Current Disk Queue Length&#10;Number of pending disk read or write requests&#10;2 or less per disk spindle are acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[PhysicalDisk: % Disk Time]: #performance-counters 'PhysicalDisk: % Disk Time&#10;Percentage of time that the disk drive is busy&#10;90% or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'
[LogicalDisk: % Free Space]: #performance-counters 'LogicalDisk: % Free Space&#10;Percentage of free space on the disk&#10;20% or greater is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'
[Network Interface: Bytes Total/Sec]: #performance-counters 'Network Interface: Bytes Total/Sec&#10;Number of bytes sent and received per second by the selected network interface adapter&#10;Should be compared to baseline&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'
[Network Interface: Output Queue Length]: #performance-counters 'Network Interface: Output Queue Length&#10;Number of packets waiting to be transmitted by the network interface adapter&#10;2 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'
[Server: Bytes Total/Sec]: #performance-counters 'Server: Bytes Total/Sec&#10;Total number of bytes sent and received by the server over all network interfaces&#10;50% of total bandwidth capacity or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'

CPU counter | Acceptable values
--- | ---
[Processor: % Processor Time][Processor: % Processor Time] | &lt;85%
[Processor: Interrupts/Sec][Processor: Interrupts/Sec] | Baseline
[System: Processor Queue Length][System: Processor Queue Length] | &lt;2
[Server Work Queues: Queue Length][Server Work Queues: Queue Length] | &lt;4

Memory counter | Acceptable values
--- | ---
[Memory: Page Faults/Sec][Memory: Page Faults/Sec] | &lt;5
[Memory: Pages/Sec][Memory: Pages/Sec] | &lt;20
[Memory: Available MBytes][Memory: Available MBytes] | &gt;5% of physical memory
[Memory: Committed Bytes][Memory: Committed Bytes] | &lt; physical memory
[Memory: Pool Non-Paged Bytes][Memory: Pool Non-Paged Bytes] | Stable

Disk counters | Acceptable values
--- | ---
[PhysicalDisk: Disk Bytes/Sec][PhysicalDisk: Disk Bytes/Sec] | Baseline
[PhysicalDisk: Avg. Disk Bytes/Transfer][PhysicalDisk: Avg. Disk Bytes/Transfer] | Baseline
[PhysicalDisk: Current Disk Queue Length][PhysicalDisk: Current Disk Queue Length] | &lt;2 per spindle
[PhysicalDisk: % Disk Time][PhysicalDisk: % Disk Time] | &lt;90%
[LogicalDisk: % Free Space][LogicalDisk: % Free Space] | &gt;20%

Network counters | Acceptable values
--- | ---
[Network Interface: Bytes Total/Sec][Network Interface: Bytes Total/Sec] | Baseline
[Network Interface: Output Queue Length][Network Interface: Output Queue Length] | &lt;2
[Server: Bytes Total/Sec][Server: Bytes Total/Sec] | 50% of total bandwidth
