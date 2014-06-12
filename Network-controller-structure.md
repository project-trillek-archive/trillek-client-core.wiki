-- draft -- work in progress

The network layer is composed of several classes with different functions.

network-controller

The network-controller single instance talks to the system and manage socket states and received packets. The class can be initialized as a client or a server. A client and a server instances can be hosted in a standalone implementation.

The network-controller instance identifies the current state of the connection for each received packet and passes them to the dedicated pipeline. There are 2 pipelines: one for unauthenticated connections and one for authenticated connections.

Each pipeline runs a dedicated frame reassembler block and a dedicated frame dispatcher block. Each dipatcher block has a switch statement to select to which packet handler it will pass the frame.

authentication-handler

The authentication handler manages the connection state that the network controller uses to identify which pipeline to use. This class hosts the packet handlers dedicated to the authentication process and performs the request and replies operation for both client and server.

The states of the connection are described as a linear state machine where the final state is the "authenticated" state (named AUTH_SHARED_KEY). When a client and a server reach this state, it means that they have verified that they both have the shared secret that they have setup during registration. The secret is the key derivated from a secret password that is provided by the user (client side), while the server stores the derivated key.

To be continued