## Set Dataset Repository

### Overview

The Set Dataset, a real-world network traffic dataset collected by Tencent, is collected for multivariate time series forecasting tasks. It comprises network traffic monitoring data sampled at 1-minute intervals from three different gateway clusters in a region of China over a continuous seven-day period, from August 9, 2024, 12:00:00 to August 16, 2024, 11:59:00.

### Composition

The dataset contains three subsets: Set115, Set175, and Set200.

### Format Description

| Field Name | Description                                      |
| ---------- | ------------------------------------------------ |
| date       | Data collection timestamp                        |
| QPS        | Queries per second                               |
| HttpsQPS   | HTTPS queries per second                         |
| BpsOut     | Outbound bandwidth, measured in Bytes per second |
| BpsIn      | Inbound bandwidth, measured in Bytes per second  |
| PpsOut     | Outbound packets, measured in Packets per second |
| PpsIn      | Inbound packets, measured in Packets per second  |
| Conns      | Current number of active network connections     |
| CPS        | Connections per second                           |

### Ethics & Privacy Statement

* This dataset contains no personally identifiable information or sensitive personal data.
* The dataset is intended exclusively for academic research and algorithm validation.