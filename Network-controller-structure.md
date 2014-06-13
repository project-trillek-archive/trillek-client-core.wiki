-- draft -- work in progress

The network layer is composed of several classes with different functions.

network-controller

The network-controller single instance talks to the system and manage socket states and received packets. The class can be initialized as a client or a server. A client and a server instances can be hosted in a standalone implementation.

The network-controller instance identifies the current state of the connection for each received packet and passes them to the dedicated pipeline. There are 2 pipelines: one for unauthenticated connections and one for authenticated connections.

Each pipeline runs a dedicated frame reassembler block and a dedicated frame dispatcher block. Each dipatcher block has a switch statement to select to which packet handler it will pass the frame.

authentication-handler

The authentication handler manages the connection state that the network controller uses to identify which pipeline to use. This class hosts the packet handlers dedicated to the authentication process and performs the request and replies operation for both client and server.

The states of the connection are described as a linear state machine where the final state is the "authenticated" state (named AUTH_SHARED_KEY). When a client and a server reach this state, it means that they have verified that they both have the shared secret that they have setup during registration. The secret is the key derivated from a secret password that is provided by the user (client side), while the server stores the derivated key.

connection-data

An instance of ConnectionData is attached to each socket as soon as the accept() function is called, and is deleted when the socket is closed. All instances are created on the heap using 'new' and a pointer is referenced in the kqueue system.

This class contains all information used by the network controller to manage one connection. The pointer on the instance of the socket is accessible through each event triggered by kqueue for this socket.

This is the only class that is instanciated for each socket and that stores data specific to the socket.

frame-object

A FrameObject instance is needed to send data to a node. It provides the send() functions for the client and the server.

A FrameObject instance is also delivered to the packet handlers as an enveloppe for the message that it contains.

The FrameObject adds the header to each message and computes and adds the cryptographic tag.

Cryptographic classes

VMAC and ESIGN algorithms are used to authenticate each message. They are implemented in specific classes. An instance of a verifier and a hasher is exported for each connection as a functor with embedded class (ie the only reference to the instance of the class is in the functor) and stored in the DataConnection object.

The hasher is used to add a tag to each message before sending it, while the verifier is used to check the tag of the received messages to verify integrity and origin.

The VMAC tag is 8 bytes long and the ESIGN tag is 24 bytes long. The tags are added at the end of the message.

The client uses a VMAC hasher and an ESIGN verifier, while the server uses an ESIGN hasher and a VMAC verifier.

The ESIGN algorithm used by the server to send messages is much more expensive than the VMAC algorithm: it is better to pack a lot of data in a single message than to split it in small messages. Also, the ESIGN hasher may be used once on a message distributed to many clients

To be continued