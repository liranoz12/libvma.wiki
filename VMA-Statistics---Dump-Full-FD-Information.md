VMA Statistics allows the user to dump fd statistics using VMA logger.  
The statistics will be dumped into VMA logger using log level = INFO.  
use 0 value to dump all open fds.

Usage:
> vma\_stats  --fd_statistics=`<fd>`

## Acronyms and abbreviations
**[T]** - Valid only for TCP sockets  
**[U]** - Valid only for UDP sockets  
**[V3]** - Same output as vma_stats -v 3  

## Epoll fd

| Label | Definition
| :--- | :--------
| Fd number | Epoll fd number
| Size | Epoll fd max size
| Offloaded Fds | Total number of offloaded fds { list of the offloaded fds }
| Number of rings| Total amount of the rings of the epoll
| Number of ready Fds | Total amount of ready fds
| Number of ready CQ Fds | Total amount of ready cq fds
| Polling CPU % | Polling CPU % usage <br> [v3]
| Thread Id | Thread number <br> [v3]
| Rx fds ready [os/offload] | Total amount of ready fds os/offload <br> [v3]
| Polls [miss/hit] | Polls miss and hit rate <br> [v3]
| Timeouts | Amount of timeouts <br> [v3]
| Errors | Amount of errors <br> [v3]

## Socket fd

| Label | Definition 
| :--- | :---------------- 
| Fd number | Socket fd number
| Bind info | Bind address and port
| Connection info | Connection address and port 
| Protocol  | Socket protocol
| Is closed | Is the socket closed
| Is blocking | Blocking mode enabled/disabled
| Rx reuse buffer pending | Rx reuse buffer pending mode enabled/disabled
| Rx reuse buffer postponed | Rx reuse buffer postponed mode enabled/disabled
| Is offloaded | Is the socket offload
| Tx Offload  [bytes/packets/drops/errors] | Offloaded Tx traffic information <br> [v3]
| Tx OS info [bytes/packets/errors] | OS Tx traffic information <br> [v3]
| Rx Offload [bytes/packets/eagains/errors] | Offloaded Rx traffic information <br> [v3]
| Rx byte [current/max/dropped/%dropped/limit] | Socket receive queue information in bytes <br> [v3]
| Rx pkt [current/max/dropped/%dropped] | Socket receive queue information in packets <br> [v3]
| Rx OS info [bytes/packets/eagains/errors] | OS Rx traffic information <br> [v3]
| Rx poll [miss/hit] | Rx poll statistics <br> [v3]
| Socket activity : Rx and Tx where not active | Will be print if both Rx and Tx where not active <br> [v3]
| Socket state  | TCP socket state <br> [T]
| Connection state | TCP connection state <br> [T]
| Receive buffer <sub>[rcvbuff_current/rcvbuff_max/rcvbuff_non_tcp_recved]</sub> | _rcvbuff_current_ is the current usage of the receive buffer in bytes <br> _rcvbuff_max_ is the capacity of the receive buffer <br> _rcvbuff_non_tcp_recved_ is the amount of bytes we did not received because the receive buffer was full <br> [T]
| Rx lists size <sub>[rx_pkt_ready_list/rx_ctl_packets_list/rx_ctl_reuse_list]</sub> | _m_rx_pkt_ready_list_ is the total amount of ready rx packets <br> _m_rx_ctl_packets_list_ is the total amount of rx control packets <br> _m_rx_ctl_reuse_list_ is the total amount of reuse control packets <br> [T]
| PCB state | LWIP internal state <br> [T]
| PCB flags | LWIP TCP flags <br> [T]
| Segment size [mss/advtsd_mss ] | LWIP Maximum segment size, advertised maximum segment size <br> [T]
| Window scaling <sub>[ENABLED/DISABLED/rcv_scale/snd_scale]</sub> | Scaling will be enabled only if the server and the client will enable the scaling option <br> Receive and send scales will be print only if the window scaling is enabled <br> [T]
| Receive window <sub>[rcv_wnd/rcv_ann_wnd/rcv_wnd_max/rcv_wnd_max_desired]</sub> | _rcv_wnd_ is receiver window available <br> _rcv_ann_wnd_ is receiver window to announce <br> _rcv_wnd_max_ is maximum available receive window <br> _rcv_wnd_max_desired_ used when we want to decrease the size of the receive buffer <br> [T]
| Congestion [cwnd] | Congestion window value <br> [T]
| Receiver data [rcv_nxt/rcv_ann_right_edge] | _rcv_nxt_ is the next sequence number to receive <br> _rcv_ann_right_edge_ should be equal to _rcv_nxt_ + _rcv_ann_wnd_ <br> When the connection is established (The sequence number of all receive packet should be between _rcv_nxt _to _rcv_ann_right_edge_) <br> [T]
| Sender data [snd_nxt/snd_wl1/snd_wl2] | _snd_nxt_ is the next sequence number to send <br> _snd_wl1_ is the sequence of the last window update <br> _snd_wl2_ is the acknowledged number of the last window update <br> [T]
| Send buffer [snd_buf/max_snd_buff] | _snd_buf_ is the available buffer space for sending (in bytes) <br> _max_snd_buff_ is the maximum size of the send buffer <br> [T]
| Retransmission [rtime/rto/ntrx] | _rtime_ is the retransmission timer counter <br> _rto_ is the retransmission time-out <br> _nrtx_ counts the number of retransmissions <br>[T]
| RTT variables [rttest/rtseq] | _rttest_ RTT estimate in 10ms ticks <br> _rtseq_ sequence number being timed <br> [T]
| First unsent [seqno/len/seqno + len] | The sequence number and the length of the first segment in unsent queue (NULL will be printed if the queue is empty) <br>[T]
| Last unsent [seqno/len/seqno + len] | The sequence number and the length of the last segment in unsent queue <br> It will not be printed if the queue is empty <br> [T]
| First unacked [seqno/len/seqno + len] | The sequence number and the length of the first segment in unacknowledged queue <br> NULL will be printed if the queue is empty <br> [T]
| Last unacked [seqno/len/seqno + len] | The sequence number and the length of the last segment in unacknowledged queue <br> It will not be printed if the queue is empty <br> [T]
| Acknowledge [seqno/len/seqno + len] | Last acknowledged sequence number <br> [T]
| Timestamp [ts_lastacksent/ts_recent] | _ts_lastacksent_ is the last acknowledged sequence number <br> _ts_recent_ is the timestamp of the last input packet <br> This will be printed if  _LWIP_TCP_TIMESTAMPS_ is enabled (enable by default) and both connections enabled the TCP timestamp option <br> [T]
| Rx ready list size |  The amount of ready to use receive  packets <br> [U]
| Socket timestamp <sub>[m_b_rcvtstamp/m_b_rcvtstampns/m_n_tsing_flags]</sub> | _m_b_rcvtstamp_ indicates if _SO_TIMESTAMP_ was enabled <br>  _m_b_rcvtstampns_ indicates if _SO_TIMESTAMPNS_ was enabled <br> _m_n_tsing_flags_ is a bitmap of flags which indicates the value of  _SO_TIMESTAMPING_<br> [U]


## Output Example

### Server Output 

>  VMA INFO: ==================== SOCKET FD ===================  
>  VMA INFO: Fd number : 20  
>  VMA INFO: Bind info : 11.0.0.152:6666  
>  VMA INFO: Connection info : 0.0.0.0:0  
>  VMA INFO: Protocol : PROTO_TCP  
>  VMA INFO: Is closed : false  
>  VMA INFO: Is blocking : true  
>  VMA INFO: Rx reuse buffer pending : false  
>  VMA INFO: Rx reuse buffer postponed : false  
>  VMA INFO: Socket activity : Rx and Tx where not active  
>  VMA INFO: Socket state : TCP_SOCK_ACCEPT_READY  
>  VMA INFO: Connection state : TCP_CONN_INIT  
>  VMA INFO: Receive buffer : m_rcvbuff_current 0 , m_rcvbuff_max 87380 , m_rcvbuff_non_tcp_recved 0  
>  VMA INFO: Rx lists size : m_rx_pkt_ready_list 0 , m_rx_ctl_packets_list 0 , m_rx_ctl_reuse_list 0  
>  VMA INFO: PCB state : LISTEN  
>  VMA INFO: PCB flags : 0x40  
>  VMA INFO: Segment size : mss 536, advtsd_mss 536  
>  VMA INFO: Window scaling : DISABLED  
>  VMA INFO: Receive window : rcv_wnd 65535 , rcv_ann_wnd 65535 , rcv_wnd_max 65535 , rcv_wnd_max_desired 65535  
>  VMA INFO: Send window : snd_wnd 0 , snd_wnd_max 0  
>  VMA INFO: Congestion : cwnd 1  
>  VMA INFO: Receiver data : rcv_nxt 0 , rcv_ann_right_edge 0  
>  VMA INFO: Sender data : snd_nxt 6510 , snd_wl1 0 , snd_wl2 6510  
>  VMA INFO: Send buffer : snd_buf 256000 , max_snd_buff 256000  
>  VMA INFO: Retransmission : rtime -1 , rto 6, nrtx 0  
>  VMA INFO: RTT variables : rttest 0 , rtseq 0  
>  VMA INFO: First unsent : NULL  
>  VMA INFO: First unacked : NULL  
>  VMA INFO: Acknowledge : lastack 6510  
>  VMA INFO: ==================================================  
>  VMA INFO: ==================== EPOLL FD ====================  
>  VMA INFO: Fd number : 24  
>  VMA INFO: Size : 32768  
>  VMA INFO: Offloaded Fds : 2 { 20 25 }  
>  VMA INFO: Number of rings : 1  
>  VMA INFO: Number of ready Fds : 0  
>  VMA INFO: Number of ready CQ Fds : 0  
>  VMA INFO: Polling CPU : 0%  
>  VMA INFO: Rx fds ready : 0 / 183604 [os/offload]  
>  VMA INFO: Polls [miss/hit] : 1463 / 183604 (99.21%)  
>  VMA INFO: Timeouts : 1463  
>  VMA INFO: ==================================================  
>  VMA INFO: ==================== SOCKET FD ===================  
>  VMA INFO: Fd number : 25  
>  VMA INFO: Bind info : 11.0.0.152:6666  
>  VMA INFO: Connection info : 11.0.0.153:47229  
>  VMA INFO: Protocol : PROTO_TCP  
>  VMA INFO: Is closed : false  
>  VMA INFO: Is blocking : true  
>  VMA INFO: Rx reuse buffer pending : false  
>  VMA INFO: Rx reuse buffer postponed : false  
>  VMA INFO: Is offloaded : true  
>  VMA INFO: Tx Offload : 2151 KB / 183613 / 0 / 0 [bytes/packets/drops/errors]  
>  VMA INFO: Rx Offload : 2151 KB / 183613 / 0 / 0 [bytes/packets/eagains/errors]  
>  VMA INFO: Rx byte : max 12 / dropped 0 (0.00%) / limit 0  
>  VMA INFO: Rx pkt : max 1 / dropped 0 (0.00%)  
>  VMA INFO: Socket state : TCP_SOCK_CONNECTED_RDWR  
>  VMA INFO: Connection state : TCP_CONN_CONNECTED  
>  VMA INFO: Receive buffer : m_rcvbuff_current 0 , m_rcvbuff_max 87380 , m_rcvbuff_non_tcp_recved 0  
>  VMA INFO: Rx lists size : m_rx_pkt_ready_list 0 , m_rx_ctl_packets_list 0 , m_rx_ctl_reuse_list 0  
>  VMA INFO: PCB state : ESTABLISHED  
>  VMA INFO: PCB flags : 0x148  
>  VMA INFO: Segment size : mss 1460, advtsd_mss 1460  
>  VMA INFO: Window scaling : ENABLED , rcv_scale 7 , snd_scale 7  
>  VMA INFO: Receive window : rcv_wnd 87380 (682) , rcv_ann_wnd 87320 (682), rcv_wnd_max 87380 (682), rcv_wnd_max_desired 87380 (682)  
>  VMA INFO: Send window : snd_wnd 87296 (682) , snd_wnd_max 8388480 (65535)  
>  VMA INFO: Congestion : cwnd 8389160  
>  VMA INFO: Receiver data : rcv_nxt 2209891 , rcv_ann_right_edge 2297211  
>  VMA INFO: Sender data : snd_nxt 2209954 , snd_wl1 2209879 , snd_wl2 2209942  
>  VMA INFO: Send buffer : snd_buf 255989 , max_snd_buff 256000  
>  VMA INFO: Retransmission : rtime 0 , rto 3, nrtx 0  
>  VMA INFO: RTT variables : rttest 79 , rtseq 2209942  
>  VMA INFO: First unsent : NULL  
>  VMA INFO: First unacked : seqno 2209942 , len 12 , seqno + len 2209954  
>  VMA INFO: Last unacked : seqno 2209942 , len 12 , seqno + len 2209954  
>  VMA INFO: Acknowledge : lastack 2209942  
>  VMA INFO: Timestamp : ts_lastacksent 2209891 , ts_recent 5958891  
>  VMA INFO: ==================================================  

### Client Output

>  VMA INFO: ==================== SOCKET FD ===================  
>  VMA INFO: Fd number : 20  
>  VMA INFO: Bind info : 11.0.0.153:47229  
>  VMA INFO: Connection info : 11.0.0.152:6666  
>  VMA INFO: Protocol : PROTO_TCP  
>  VMA INFO: Is closed : false  
>  VMA INFO: Is blocking : true  
>  VMA INFO: Rx reuse buffer pending : false  
>  VMA INFO: Rx reuse buffer postponed : false  
>  VMA INFO: Is offloaded : true  
>  VMA INFO: Tx Offload : 17268 KB / 1473558 / 0 / 0 [bytes/packets/drops/errors]  
>  VMA INFO: Rx Offload : 17268 KB / 1473557 / 0 / 0 [bytes/packets/eagains/errors]  
>  VMA INFO: Rx byte : max 12 / dropped 0 (0.00%) / limit 0  
>  VMA INFO: Rx pkt : max 1 / dropped 0 (0.00%)  
>  VMA INFO: Socket state : TCP_SOCK_CONNECTED_RDWR  
>  VMA INFO: Connection state : TCP_CONN_CONNECTED  
>  VMA INFO: Receive buffer : m_rcvbuff_current 0 , m_rcvbuff_max 87380 , m_rcvbuff_non_tcp_recved 0  
>  VMA INFO: Rx lists size : m_rx_pkt_ready_list 0 , m_rx_ctl_packets_list 0 , m_rx_ctl_reuse_list 0  
>  VMA INFO: PCB state : ESTABLISHED  
>  VMA INFO: PCB flags : 0x148  
>  VMA INFO: Segment size : mss 1460, advtsd_mss 1460  
>  VMA INFO: Window scaling : ENABLED , rcv_scale 7 , snd_scale 7  
>  VMA INFO: Receive window : rcv_wnd 87380 (682) , rcv_ann_wnd 86840 (678), rcv_wnd_max 87380 (682), rcv_wnd_max_desired 87380 (682)  
>  VMA INFO: Send window : snd_wnd 86784 (678) , snd_wnd_max 8388480 (65535)  
>  VMA INFO: Congestion : cwnd 2131601  
>  VMA INFO: Receiver data : rcv_nxt 17689306 , rcv_ann_right_edge 17776146  
>  VMA INFO: Sender data : snd_nxt 17689255 , snd_wl1 17689294 , snd_wl2 17689243  
>  VMA INFO: Send buffer : snd_buf 255988 , max_snd_buff 256000  
>  VMA INFO: Retransmission : rtime 0 , rto 3, nrtx 0  
>  VMA INFO: RTT variables : rttest 61 , rtseq 17689243  
>  VMA INFO: First unsent : NULL  
>  VMA INFO: First unacked : seqno 17689243 , len 12 , seqno + len 17689255  
>  VMA INFO: Last unacked : seqno 17689243 , len 12 , seqno + len 17689255  
>  VMA INFO: Acknowledge : lastack 17689243  
>  VMA INFO: Timestamp : ts_lastacksent 17689306 , ts_recent 4115736  
>  VMA INFO: ==================================================  
>  VMA INFO: ==================== EPOLL FD ====================  
>  VMA INFO: Fd number : 24  
>  VMA INFO: Size : 32768  
>  VMA INFO: Offloaded Fds : 1 { 20 }  
>  VMA INFO: Number of rings : 1  
>  VMA INFO: Number of ready Fds : 1  
>  VMA INFO: Number of ready CQ Fds : 0  
>  VMA INFO: Polling CPU : 0%  
>  VMA INFO: Rx fds ready : 0 / 1473573 [os/offload]  
>  VMA INFO: Polls [miss/hit] : 0 / 1473573 (100.00%)  
>  VMA INFO: ==================================================  
