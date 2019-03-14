# Setup Node

The *Setup Node* is a trusted node that functions as the controller of the Skycoin data plane. It uses *Transport Manager* internally and is responsible for propagation of routing rules to nodes along the *Route*. *Setup Node* can only be addressed by a public key and works over messaging transport using multiple channels. Each channel can be used to issue route setup commands by initiator. For *Loop* setup requests *Node* will be an initiator, for *Rule* setup related operations *Setup Node* will be a channel initiator. 

``` 
                    [S]
                  /  |  \
                 /   |   \
                /    |    \
             [N]—-—-[N]————[N]
``` 

Legend: 

[S] = Setup node

[N] = Node

“-“ = Transport

/|\ = Route ID setting