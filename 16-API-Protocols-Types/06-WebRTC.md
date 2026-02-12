# WebRTC (Web Real-Time Communication)

## What Is WebRTC?

WebRTC is an open-source technology that enables **peer-to-peer** audio, video, and data communication directly between browsers or applications — without requiring an intermediary server for the actual media transfer.

```
Traditional Communication:
  Client A → Server → Client B
  → All data flows through the server (bandwidth + latency)

WebRTC (Peer-to-Peer):
  Client A ←──── Direct Connection ────→ Client B
  → Media flows directly between peers
  → Server only helps establish the connection (signaling)
```

```
┌──────────┐                              ┌──────────┐
│ Client A  │ ←── Audio/Video/Data ──────→ │ Client B  │
│ (Browser) │      Peer-to-Peer           │ (Browser) │
└─────┬────┘                              └─────┬────┘
      │                                         │
      └──────── Signaling Server ───────────────┘
                (WebSocket / HTTP)
                Only for connection setup
```

---

## WebRTC Components

| Component          | Purpose                                            |
|-------------------|-----------------------------------------------------|
| Signaling          | Exchange connection metadata (not part of WebRTC spec) |
| ICE                | Find the best path between peers                   |
| STUN               | Discover public IP behind NAT                     |
| TURN               | Relay traffic when direct connection fails        |
| SDP                | Describe media capabilities (codecs, formats)     |
| RTCPeerConnection  | Manage the peer-to-peer connection                |
| MediaStream        | Audio/video tracks                                |
| RTCDataChannel     | Arbitrary data transfer (text, files)             |

---

## Connection Flow

```
1. Signaling Phase (via your server):
   A creates offer (SDP) → sends to B via signaling server
   B creates answer (SDP) → sends to A via signaling server
   Both exchange ICE candidates

2. ICE Candidate Gathering:
   A and B discover their network paths:
     - Local address (192.168.1.x)
     - Public address via STUN (203.0.113.x)
     - Relay address via TURN (if needed)

3. Connection Established:
   Best path selected → direct P2P connection
   Media/data flows without the server

┌────────┐    Offer (SDP)    ┌──────────┐    Offer (SDP)    ┌────────┐
│Peer A   │ ───────────────→ │ Signaling │ ───────────────→ │Peer B   │
│         │                  │  Server   │                  │         │
│         │ ←─────────────── │           │ ←─────────────── │         │
│         │   Answer (SDP)   │           │   Answer (SDP)   │         │
│         │                  │           │                  │         │
│         │ ←── ICE ──────── │           │ ←── ICE ──────── │         │
│         │ ──── ICE ──────→ │           │ ──── ICE ──────→ │         │
└────┬───┘                  └──────────┘                  └────┬───┘
     │                                                          │
     └──────────── Direct P2P Connection ──────────────────────┘
                   Audio / Video / Data
```

---

## Signaling Server (ASP.NET Core + SignalR)

WebRTC doesn't define how signaling works — you use your own server. SignalR is a great choice:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSignalR();

var app = builder.Build();
app.MapHub<SignalingHub>("/signaling");
app.Run();
```

```csharp
public class SignalingHub : Hub
{
    // User joins a room
    public async Task JoinRoom(string roomId)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, roomId);
        await Clients.OthersInGroup(roomId).SendAsync("UserJoined", Context.ConnectionId);
    }

    // Forward SDP offer to the other peer
    public async Task SendOffer(string targetConnectionId, string sdpOffer)
    {
        await Clients.Client(targetConnectionId)
            .SendAsync("ReceiveOffer", Context.ConnectionId, sdpOffer);
    }

    // Forward SDP answer to the other peer
    public async Task SendAnswer(string targetConnectionId, string sdpAnswer)
    {
        await Clients.Client(targetConnectionId)
            .SendAsync("ReceiveAnswer", Context.ConnectionId, sdpAnswer);
    }

    // Forward ICE candidate to the other peer
    public async Task SendIceCandidate(string targetConnectionId, string candidate)
    {
        await Clients.Client(targetConnectionId)
            .SendAsync("ReceiveIceCandidate", Context.ConnectionId, candidate);
    }

    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        await Clients.All.SendAsync("UserLeft", Context.ConnectionId);
    }
}
```

---

## Client-Side (JavaScript)

### Setting Up a Peer Connection

```javascript
const signalingConnection = new signalR.HubConnectionBuilder()
    .withUrl('/signaling')
    .build();

const config = {
    iceServers: [
        { urls: 'stun:stun.l.google.com:19302' },   // Free STUN server
        {
            urls: 'turn:turn.myapp.com:3478',         // Your TURN server
            username: 'user',
            credential: 'pass'
        }
    ]
};

let peerConnection;
let localStream;

// Get user's camera and microphone
async function startMedia() {
    localStream = await navigator.mediaDevices.getUserMedia({
        video: true,
        audio: true
    });
    document.getElementById('localVideo').srcObject = localStream;
}
```

### Creating an Offer (Caller)

```javascript
async function callUser(targetConnectionId) {
    peerConnection = new RTCPeerConnection(config);

    // Add local media tracks to the connection
    localStream.getTracks().forEach(track => {
        peerConnection.addTrack(track, localStream);
    });

    // When remote track arrives, display it
    peerConnection.ontrack = (event) => {
        document.getElementById('remoteVideo').srcObject = event.streams[0];
    };

    // Send ICE candidates to the other peer
    peerConnection.onicecandidate = (event) => {
        if (event.candidate) {
            signalingConnection.invoke('SendIceCandidate',
                targetConnectionId,
                JSON.stringify(event.candidate));
        }
    };

    // Create and send offer
    const offer = await peerConnection.createOffer();
    await peerConnection.setLocalDescription(offer);
    await signalingConnection.invoke('SendOffer',
        targetConnectionId,
        JSON.stringify(offer));
}
```

### Receiving an Offer and Sending Answer (Callee)

```javascript
signalingConnection.on('ReceiveOffer', async (callerId, sdpOffer) => {
    peerConnection = new RTCPeerConnection(config);

    localStream.getTracks().forEach(track => {
        peerConnection.addTrack(track, localStream);
    });

    peerConnection.ontrack = (event) => {
        document.getElementById('remoteVideo').srcObject = event.streams[0];
    };

    peerConnection.onicecandidate = (event) => {
        if (event.candidate) {
            signalingConnection.invoke('SendIceCandidate',
                callerId,
                JSON.stringify(event.candidate));
        }
    };

    // Set the offer and create answer
    await peerConnection.setRemoteDescription(JSON.parse(sdpOffer));
    const answer = await peerConnection.createAnswer();
    await peerConnection.setLocalDescription(answer);
    await signalingConnection.invoke('SendAnswer',
        callerId,
        JSON.stringify(answer));
});

signalingConnection.on('ReceiveAnswer', async (calleeId, sdpAnswer) => {
    await peerConnection.setRemoteDescription(JSON.parse(sdpAnswer));
});

signalingConnection.on('ReceiveIceCandidate', async (peerId, candidate) => {
    await peerConnection.addIceCandidate(JSON.parse(candidate));
});
```

---

## Data Channels

Send arbitrary data (text, files) peer-to-peer without a server:

```javascript
// Create data channel (caller side)
const dataChannel = peerConnection.createDataChannel('chat');

dataChannel.onopen = () => {
    dataChannel.send('Hello from peer A!');
};

dataChannel.onmessage = (event) => {
    console.log('Received:', event.data);
};

// Receive data channel (callee side)
peerConnection.ondatachannel = (event) => {
    const channel = event.channel;
    channel.onmessage = (msg) => {
        console.log('Received:', msg.data);
    };
    channel.onopen = () => {
        channel.send('Hello from peer B!');
    };
};
```

---

## STUN vs TURN

```
NAT Problem:
  Peers behind routers don't know their public IP
  Router's firewall blocks unsolicited incoming connections

STUN (Session Traversal Utilities for NAT):
  Peer → STUN Server: "What's my public IP?"
  STUN Server → Peer: "Your public IP is 203.0.113.5:54321"
  → Peer shares this address with the other peer
  → Works ~80% of the time

TURN (Traversal Using Relays around NAT):
  When direct connection fails (strict firewalls):
  Peer A → TURN Server → Peer B
  → All traffic relayed through TURN server
  → Always works, but adds latency and server cost
  → Used as a fallback (~20% of connections)
```

```
┌────────┐    ┌────────────┐    ┌────────┐
│Peer A   │───│ STUN/TURN  │───│Peer B   │
│(Private │   │  Server    │   │(Private │
│ Network)│   └────────────┘   │ Network)│
└────────┘                     └────────┘

  STUN: helps discover public address
  TURN: relays traffic when P2P fails
```

---

## Backend Role in WebRTC

```
The backend server handles:
  ✓ Signaling — exchange SDP offers/answers and ICE candidates
  ✓ Authentication — verify users before allowing calls
  ✓ Room management — track who's in which call
  ✓ TURN server — relay for clients behind strict NATs
  ✗ Media streaming — that's peer-to-peer (not through your server)

For large group calls (10+ people):
  → P2P doesn't scale
  → Use an SFU (Selective Forwarding Unit): mediasoup, Janus, LiveKit
  → SFU receives all streams and forwards selectively
```

---

## WebRTC vs Other Real-Time Technologies

| Feature              | WebRTC              | WebSocket            | SSE                 |
|---------------------|---------------------|----------------------|---------------------|
| Connection           | Peer-to-peer        | Client-server        | Client-server       |
| Audio/Video          | Built-in            | Manual (binary)      | No                  |
| Data transfer        | DataChannel         | Messages             | Server push only    |
| Latency              | Ultra-low           | Low                  | Low                 |
| NAT traversal        | Built-in (ICE)      | No                   | No                  |
| Server load          | Minimal (signaling) | All traffic          | All traffic         |
| Use case             | Video calls, P2P    | Chat, live updates   | Notifications       |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| WebRTC                     | Peer-to-peer audio, video, and data in browsers  |
| Signaling                  | Server-assisted connection setup (SDP exchange)  |
| SDP                        | Session Description Protocol — media capabilities |
| ICE                        | Interactive Connectivity Establishment — find best path |
| STUN                       | Discover public IP behind NAT                    |
| TURN                       | Relay server when direct P2P fails               |
| RTCPeerConnection          | Browser API for managing P2P connections         |
| DataChannel                | Send arbitrary data peer-to-peer                 |
| SFU                        | Selective Forwarding Unit for group calls        |
| SignalR as signaling       | Use SignalR hub for WebRTC signaling             |
