PMD Index Algorithm
--

The plugin is constructed as a series of algorithms that utilizes urban data regarding populations and urban facilities, previously converted as weights and assigned to the spatial units within the network. 

It computes the shortest paths for oriented pairs within this network (from origin to destinations) using the Djikstra algorithm with binary heap as priority queue and determines PM values for distinct population groups. 

To mitigate the impact of varying population group sizes, these PM values are then normalized by the algorithm. 

Then, the plugin calculates the differences in normalized PM values between each population group and the entire population's normalized PM values (GPM). 

This process results in what we term as Potential Movement Differences (PMD). 

The following image presents an schematic flowchart for the PMD Index algorithm plugin.


![PMD Schematic](https://github.com/anamaffini/PMD-Index/assets/125355038/9ace09cc-e953-4927-82b2-6ea40a441950)
