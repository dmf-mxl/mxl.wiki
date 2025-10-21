This page presents the details of the libfabric implementation of the Fabrics API. This page assumes familiarity with MXL Flow API, with asynchronous networking workflows and RDMA. A good place to start would be to read the proposition [MXL Inter host memory sharing ‐ Proposition](https://github.com/dmf-mxl/mxl/wiki/MXL-Inter-host-memory-sharing-%E2%80%90-Proposition).

# 1. Requirements
Let’s start by listing the requirements that the implementation should fulfill. 

- Support for continuous and discrete flows memory layouts
- Support user media buffers (that follow mxl memory layouts)
- Support both Host and Device memory
- Support different providers
    - TCP
    - Verbs (RDMA)
    - EFA 
- Node / Service (ip:port) to establish communication (connected or connection-less)
- Support One-Way transfers (Remote Write)
- Support Two-Way transfers (Send/Recv) as fallback (if One-Way transfers are not supported)
- Support TX/RX message size limits
- Support of using scatter-gather feature while considering scatter-gather list size limits (sge_max).
- Least amount of memory copies possible (ideally zerocopy)

From a user perspective, here’s the workflow to follow when using the Fabrics API:

The target has “media buffers” that it exposes to an initiator. That initiator also has “media buffers” that it will copy to the target. The user setup the target which will generate a `TargetInfo`. That `TargetInfo` will be shared with the initiator through any out-of-band mechanism. The user setup the initiator and add the target using the `TargetInfo`. The initiator can start transferring grains or samples to the target. When transfers are completed, the target receives a notification with the required information to retrieve which part of the ring buffer was modified. It can use that information to commit to the media buffers. 
![alt](url)