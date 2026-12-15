# The Time-Dependent Vehicle Routing Problem with Flexible Delivery Locations

This repository contains the 270 benchmark instances used in *The Time-Dependent Vehicle Routing Problem with Flexible Delivery Locations*.

In the TDVRP-FDL, each customer is served exactly once at one of their eligible delivery locations. Each option has a time window for starting service and a service time. Vehicles leave the depot at a fixed dispatch time and must return by the planning horizon. The objective is to minimize the sum of route durations under vehicle capacity constraints and time-dependent travel speeds.

## Benchmark instances

Each cell gives the number of instances and links to the corresponding files. The size `n` is the number of customer tasks.

| Family | Delivery options per customer | n = 10 | n = 20 | n = 25 | n = 30 | n = 40 | Total |
|---|---|---:|---:|---:|---:|---:|---:|
| U-TD | 1, 2, or 3 | [30](data/U/n10/) | [30](data/U/n20/) | [30](data/U/n25/) | [30](data/U/n30/) | [30](data/U/n40/) | 150 |
| F4-TD | 4 | [30](data/F4/n10/) | [30](data/F4/n20/) | [30](data/F4/n25/) | [30](data/F4/n30/) | — | 120 |

The instances are derived from the time-dependent VRPTW benchmarks of Dabia et al. (2013), based on Solomon (1987). Each family and size includes five instances from each of the six Solomon classes (C1, C2, R1, R2, RC1, and RC2). In U-TD, 40% of customers have one option, 20% have two, and 40% have three. In F4-TD, every customer has a home-delivery option and three alternatives. The baseline experiments use a nonbinding fleet-size limit.

## Reading an instance

Each plain-text file stores one instance as `key=value` records. For example, [U_C101_n10.txt](data/U/n10/U_C101_n10.txt) is the 10-task U-TD instance derived from C101. Customer, option, and local location indices start at zero. Local location 0 is the depot.

| Record | Meaning |
|---|---|
| `customers`, `options`, `locations` | Numbers of customer tasks, delivery options, and physical locations. Multiple options may refer to the same location. |
| `capacity`, `demand` | Vehicle capacity and the demand of each customer in index order. |
| `dispatch`, `horizon` | Fixed departure time and latest return time at the depot. |
| `option.k` | Five fields in order: customer index, local location index, earliest service start, latest service start, and service duration. |
| `location.i`, `source.customer.c` | The first record gives the pool location identifier and its coordinates. The second maps a local customer to its source identifier. |
| `receiving.i` | Opening and closing times for the physical receiving site, where supplied. The appointment for a particular option is recorded in `option.k`. |
| `distance.i`, `speed.i.j`, `breaks` | The distance row from location `i`, the speed profile on directed arc `i → j`, and the common time-period boundaries. |

For example, `option.0=0,1,9120.0,9670.0,900.0` in the linked file assigns option 0 to customer 0 at location 1. Service can **start** at any time from 9120 through 9670 and takes 900 time units.

Each directed arc has five speed periods. To compute an arrival time, use the distance in the file and accumulate distance at the speed in effect during each part of the trip.