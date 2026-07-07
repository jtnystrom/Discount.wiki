Small instances (4 vCPU) usually work well and are easier to use in an interruptible way when using cloud providers, however there is no reason not to use large machines if they are available. We often use 16- and 32-vCPU machines.

For moderately sized datasets, we suggest 1-2 GB RAM per vCPU. For large datasets, 4 GB per vCPU is helpful.

If I/O delays are a problem (e.g. if there is low CPU usage), it may be helpful to ensure the machines have fast NVMe drives, but for a commercial cloud provider it is recommended to start from the most basic machine type and gradually step up as needed.

Remember to provision enough space for shuffle data. We suggest estimating the amount of shuffle space required by running a small subset of the workload, multiplying by a factor as required, and then add some extra headroom.