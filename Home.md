# ECN-aware WebRTC demo

## Project goal
This project is aimed at implementing a functional WebRTC demo with [Pion Webrtc stack](https://github.com/pion/webrtc) and [Janus Gateway](https://github.com/meetecho/janus-gateway)

## Main steps to get WebRTC stacks ECN-aware

### 1. Getting ECN info from the wire

#### 1.1 Tentative roadmap to achieve ECN-awareness in the stack:
The following steps were defined as needed in the inital discussions:

1. Detect if the network is ECN-aware. 
2. Get the ECN bits from the incoming RTP flows.
3. Apply aggregation algortihm to CE marks before sending the event to upper layers.
4. Sending of congestion notifications to upper layers.

#### 1.2 Implementation proposal


### 2. Sending the congestion feedback to the sender

#### 2.1 RTCP approaches 
[RFC8888](https://datatracker.ietf.org/doc/rfc8888/) seems the right approach to send the congestion feedback information as RTCP. 
#### 2.3 _Out-of-band_ notifications
The alternative to notify both client and server applications using out-of-band approaches. This means  using neither RTP nor RTCP but application protocols to let the sender send that there is congestion in the network so it can act accordingly.

### 3. Using the congestion feedback to adjust the sending bitrate

#### 3.1 Usage of congestion events in BWE algorithms.
Since ECN marks can be considered as previous signal of queue congestion, it makes sense to consider the ECN marks as equivalent to packet losses in Band Width Estimation algorithms. Actually ECN is expected to be received when real congestion happen, packet losses can happen also due to connectivity problems in the air interface.
#### 3.2 Actions at application-level


