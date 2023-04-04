Small instances (4 vCPU) usually work well and are easier to use in an interruptible way when using cloud providers, however there is no reason not to use large machines if they are available.

For moderately sized datasets, we suggest 1-2 GB RAM per vCPU. For large datasets, 4 GB per vCPU is helpful.

If it is apparent that I/O delays are a problem (e.g. if there is low CPU usage), it may be helpful to ensure the machines have fast NVMe drives, but for a cloud provider it is recommended to try the most basic drive type first.