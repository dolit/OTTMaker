# How to implement a hybrid P2P/CDN architecture for high-concurrency live and on-demand streaming

![Reduce OTT/IPTV bandwidth costs with hybrid P2P/CDN streaming](./hybrid-p2p-cdn-streaming.jpg)

The more concurrent viewers a service has, the higher its bandwidth costs. This is a basic constraint of a pure unicast architecture. With 5,000 users online at the same time and an average bitrate of 2 Mbps, outbound bandwidth reaches 10 Gbps. Double the concurrent user count, and the data center and CDN (content delivery network) bills also double. As more users come online, speeds per user drop, playback may buffer, and server load increases.

## 1. Why do bandwidth bills remain high after adding a CDN?

A CDN addresses playback buffering and reduces load on the origin server, but it does not reduce the total traffic the platform pays for. In a pure unicast model, edge nodes still send 5,000 separate video streams to 5,000 devices. Total outbound bandwidth remains 10 Gbps.

To lower this cost, some traffic needs to be transferred directly between viewers' devices. The industry uses the P2P sharing rate to measure the proportion of traffic offloaded:

**P2P sharing rate = P2P ÷ (P2P + CDN)**

After a hybrid P2P/CDN system is introduced, the platform's paid outbound bandwidth is:

**Paid outbound bandwidth = Concurrent users × Bitrate × (1 − P2P sharing rate)**

The system is designed for a P2P sharing rate of 50%–99%, depending on concurrency and network conditions. The more viewers watch the same content at the same time, the higher the proportion of data transferred between peers and the less outbound traffic the origin server and CDN carry.

## 2. How does a hybrid P2P/CDN system offload traffic?

For commercial P2P, the priorities are reliable playback startup, successful connections, and fallback when a stream is interrupted. This commercial P2P system uses standard HTTP and supports standard HLS, an HTTP-based segmented streaming protocol, for live and on-demand streaming. It offloads traffic in four steps:

### Step 1: Start playback through the CDN, split and validate data blocks, and define an urgent zone

The client first fetches the initial data from the CDN so playback starts quickly without waiting for P2P connections. The system keeps the original structure of the HLS TS segments intact. For on-demand content, it retrieves data directly from the MP4 at the required playback position. The data is divided into smaller blocks and validated for parallel transfer between multiple peers. Data close to the current playback position is assigned to an “urgent zone” and supplied directly by the CDN. The zone is updated as needed when a viewer fast-forwards or the buffer runs low. Peers provide the data needed for prebuffering further ahead.

### Step 2: The Tracker selects nearby peers in the same city and on the same network provider

After playback starts, the client reports channel information to the Tracker, which returns a list of candidate peers. The system prioritizes devices in the same city and on the same network provider to reduce cross-network fluctuations and avoid triggering provider blocking policies.

### Step 3: Use multiple channels for NAT traversal, with automatic fallback when the network is restricted

Most home broadband connections sit behind a router, so NAT traversal directly affects the P2P sharing rate. The system first uses STUN to identify the router's NAT type. With assistance from the Broker, it then uses KCP over UDP to establish direct connections for different network conditions, while also attempting a TCP channel. If UDP is restricted between a device and the origin server, the system automatically switches to HTTP, HTTPS, or the CDN. If a direct P2P connection cannot be established, it automatically falls back to the origin server or CDN to keep playback running.

### Step 4: Exchange block inventories and request data as needed

Once connected, peers immediately exchange inventories of the data blocks they hold, using bitmaps. Based on those inventories, the client requests missing pieces from other peers. After validation, the data is written to memory for the player. The CDN supplies any data the peers do not have.

## 3. Core capabilities at a glance

The table below summarizes the system's main technical specifications and product capabilities:

| Capability | Details |
| --- | --- |
| Protocols and service types | An HTTP-based commercial P2P system supporting standard HLS live streaming, as well as on-demand and catch-up playback in MP4 and various other formats. |
| Concurrent capacity | Designed for thousands to tens of millions of simultaneous users. |
| Bitrate support | Maintains high P2P performance at bitrates of ≤10 Mbps and can accommodate 4K at ≥10 Mbps. Actual traffic offload depends on peers' upload bandwidth. |
| Data sharing and upload rate limits | Each device allocates an in-memory cache for data sharing with other online devices watching the same content. An upload rate-limiting module can be enabled. |
| Public and private network support | Supports P2P transfer across public-to-public, public-to-private, and private-to-private network scenarios. |
| Client integration and compatibility | A transport-layer SDK developed in C++11 supports Windows, Linux, Android, and iOS. It integrates through a local HTTP proxy and is compatible with system players, ijkplayer, and ExoPlayer. |
| Playback protection and security | Supports switching between primary and backup streams, with a design target of 99.9% normal playback. It also supports dynamic hotlink protection and P2P blacklist defenses. |

## 4. Server deployment and performance verification

The server side does not relay video traffic, requires little deployment overhead, and lets operators verify traffic offload directly in the management console. Developed in Golang, the server side supports horizontal scaling and automatic, smooth migration as the number of programs and users grows. The Tracker for scheduling and STUN for NAT identification are required modules and are included together.

The system supports one-click deployment and visual management. In the management console, operators can combine filters for time range, live or on-demand content, and operating system to view the P2P sharing rate, online user count, and bandwidth and traffic usage. They can also see the proportion of data obtained through different channels, including the CDN, KCP, and the origin server.

P2P offload is primarily suited to live streams or popular on-demand content with a concentration of concurrent viewers watching the same content. For less popular channels with very few viewers or on-demand viewing spread across different times, the origin server or CDN still carries most of the traffic.

If you are evaluating bandwidth optimization for high-concurrency live or on-demand streaming, share your current concurrent user count, average bitrate, and target platforms with us. We can assess the potential for traffic offload and deployment options based on your actual service model.

OTT Maker website: [ottmaker.com](https://ottmaker.com/)
