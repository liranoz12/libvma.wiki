VMA Statistics allows the user to dump fd statistics using VMA logger.  
The statistics will be dumped into VMA logger using log level = INFO.  
use 0 value to dump all open fds.

Usage:
> vma\_stats  --fd_statistics=`<fd>`

## Acronyms and abbreviations
**[T]** - Valid only for TCP sockets  
**[U]** - Valid only for UDO sockets  
**[V3]** - Same output as vma_stats -v 3  

## Epoll fd

| Label | Definition
| :--- | :--------
| Fd number | Epoll fd number
| Size | Epoll fd max size
| Offloaded Fds | Total number of offloaded fds { list of the offloaded fds }
| Number of rings| Total amount of the rings of the epoll
| Number of ready Fds | Size of m_ready_fds of the epoll <br> ?????????????
| Number of ready CQ Fds | Size of ready cq fds of the epoll <br> ?????????????
| Polling CPU % | ???? <br> [v3]
| Thread Id | ???? <br> [v3]
| Rx fds ready [os/offload] | ???? <br> [v3]
| Polls [miss/hit] | ???? <br> [v3]
| Timeouts | ???? <br> [v3]
| Errors | ???? <br> [v3]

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
| Rx lists size <sub>[rx_pkt_ready_list/rx_ctl_packets_list/rx_ctl_reuse_list]</sub> | Sizes of _m_rx_pkt_ready_list_ , _m_rx_ctl_packets_list_ , _m_rx_ctl_reuse_list_ ???????? <br> [T]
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
| Last unsent [seqno/len/seqno + len]< | The sequence number and the length of the last segment in unsent queue <br> It will not be printed if the queue is empty <br> [T]
| First unacked [seqno/len/seqno + len] | The sequence number and the length of the first segment in unacknowledged queue <br> NULL will be printed if the queue is empty <br> [T]
| Last unacked [seqno/len/seqno + len] | The sequence number and the length of the last segment in unacknowledged queue <br> It will not be printed if the queue is empty <br> [T]
| Acknowledge [seqno/len/seqno + len] | Last acknowledged sequence number <br> [T]
| Timestamp [ts_lastacksent/ts_recent] | _ts_lastacksent_ is the last acknowledged sequence number <br> _ts_recent_ is the timestamp of the last input packet <br> This will be printed if  _LWIP_TCP_TIMESTAMPS_ is enabled (enable by default) and both connections enabled the TCP timestamp option <br> [T]
| Rx ready list size |  ??? <br> [U]
| Socket timestamp <sub>[m_b_rcvtstamp/m_b_rcvtstampns/m_n_tsing_flags]</sub> | _m_b_rcvtstamp_ indicates if _SO_TIMESTAMP_ was enabled <br>  _m_b_rcvtstampns_ indicates if _SO_TIMESTAMPNS_ was enabled <br> _m_n_tsing_flags_ is a bitmap of flags which indicates the value of  _SO_TIMESTAMPING_<br> [U]


## Output Example

### Server Output

>  VMA INFO: ==================== SOCKET FD ===================  
>  VMA INFO: Fd number : 24  
>  VMA INFO: Bind info : 22.0.0.118:6666  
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
>  VMA INFO: Timestamp : ts_lastacksent 0 , ts_recent 0  
>  VMA INFO: ==================================================  
>  VMA INFO: ==================== EPOLL FD ====================  
>  VMA INFO: Fd number : 28  
>  VMA INFO: Size : 32000  
>  VMA INFO: Offloaded Fds : 2 { 24 29 }  
>  VMA INFO: Number of rings : 1  
>  VMA INFO: Number of ready Fds : 1  
>  VMA INFO: Number of ready CQ Fds : 1  
>  VMA INFO: Polling CPU:0%  
>  VMA INFO: Rx fds ready: 0 / 13681 [os/offload]  
>  VMA INFO: Polls [miss/hit]: 405 / 13681 (97.12%)  
>  VMA INFO: Timeouts: 405  
>  VMA INFO: ==================================================  
>  VMA INFO: ==================== SOCKET FD ===================  
>  VMA INFO: Fd number : 29  
>  VMA INFO: Bind info : 22.0.0.118:6666  
>  VMA INFO: Connection info : 22.0.0.119:41845  
>  VMA INFO: Protocol : PROTO_TCP  
>  VMA INFO: Is closed : false  
>  VMA INFO: Is blocking : true  
>  VMA INFO: Rx reuse buffer pending : false  
>  VMA INFO: Rx reuse buffer postponed : false  
>  VMA INFO: Is offloaded : true  
>  VMA INFO: Tx Offload : 160 KB / 13701 / 0 / 0 [bytes/packets/drops/errors]  
>  VMA INFO: Rx Offload : 160 KB / 13702 / 0 / 0 [bytes/packets/eagains/errors]  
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
>  VMA INFO: Receive window : rcv_wnd 87380 (682) , rcv_ann_wnd 86888 (678), rcv_wnd_max 87380 (682), rcv_wnd_max_desired 
87380 (682)  
>  VMA INFO: Send window : snd_wnd 86784 (678) , snd_wnd_max 8388480 (65535)  
>  VMA INFO: Congestion : cwnd 8389160  
>  VMA INFO: Receiver data : rcv_nxt 170971 , rcv_ann_right_edge 257859  
>  VMA INFO: Sender data : snd_nxt 170981 , snd_wl1 170959 , snd_wl2 170969  
>  VMA INFO: Send buffer : snd_buf 255989 , max_snd_buff 256000  
>  VMA INFO: Retransmission : rtime 0 , rto 3, nrtx 0  
>  VMA INFO: RTT variables : rttest 20 , rtseq 170969  
>  VMA INFO: First unsent : NULL  
>  VMA INFO: First unacked : seqno 170969 , len 12 , seqno + len 170981  
>  VMA INFO: Last unacked : seqno 170969 , len 12 , seqno + len 170981  
>  VMA INFO: Acknowledge : lastack 170969  
>  VMA INFO: Timestamp : ts_lastacksent 170971 , ts_recent 1895663053  
>  VMA INFO: ==================================================  

### Client Output

>  VMA INFO: ==================== SOCKET FD ===================  
>  VMA INFO: Fd number : 22  
>  VMA INFO: Bind info : 22.0.0.119:41845  
>  VMA INFO: Connection info : 22.0.0.118:6666  
>  VMA INFO: Protocol : PROTO_TCP  
>  VMA INFO: Is closed : false  
>  VMA INFO: Is blocking : true  
>  VMA INFO: Rx reuse buffer pending : false  
>  VMA INFO: Rx reuse buffer postponed : false  
>  VMA INFO: Is offloaded : true  
>  VMA INFO: Tx Offload : 5274 KB / 450062 / 0 / 0 [bytes/packets/drops/errors]  
>  VMA INFO: Rx Offload : 5274 KB / 450061 / 0 / 0 [bytes/packets/eagains/errors]  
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
>  VMA INFO: Receive window : rcv_wnd 87380 (682) , rcv_ann_wnd 87320 (682), rcv_wnd_max 87380 (682), rcv_wnd_max_desired 
87380 (682)  
>  VMA INFO: Send window : snd_wnd 87296 (682) , snd_wnd_max 8388480 (65535)  
>  VMA INFO: Congestion : cwnd 1206967  
>  VMA INFO: Receiver data : rcv_nxt 5407277 , rcv_ann_right_edge 5494597  
>  VMA INFO: Sender data : snd_nxt 5407279 , snd_wl1 5407265 , snd_wl2 5407267  
>  VMA INFO: Send buffer : snd_buf 255988 , max_snd_buff 256000  
>  VMA INFO: Retransmission : rtime 0 , rto 3, nrtx 0  
>  VMA INFO: RTT variables : rttest 26 , rtseq 5407267  
>  VMA INFO: First unsent : NULL  
>  VMA INFO: First unacked : seqno 5407267 , len 12 , seqno + len 5407279  
>  VMA INFO: Last unacked : seqno 5407267 , len 12 , seqno + len 5407279  
>  VMA INFO: Acknowledge : lastack 5407267  
>  VMA INFO: Timestamp : ts_lastacksent 5407277 , ts_recent 1895670165  
>  VMA INFO: ==================================================  
>  VMA INFO: ==================== EPOLL FD ====================  
>  VMA INFO: Fd number : 26  
>  VMA INFO: Size : 32000  
>  VMA INFO: Offloaded Fds : 1 { 22 }  
>  VMA INFO: Number of rings : 1  
>  VMA INFO: Number of ready Fds : 1  
>  VMA INFO: Number of ready CQ Fds : 1  
>  VMA INFO: Polling CPU:0%  
>  VMA INFO: Rx fds ready: 0 / 450069 [os/offload]  
>  VMA INFO: Polls [miss/hit]: 0 / 450069 (100.00%)  
>  VMA INFO: ==================================================  