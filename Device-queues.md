Whenever we need a VK::Device, we submit VK::DeviceRequest to VK::Instance. Among other things, this object contains data on device queues we would like to create.

Current implementation of the framework is limited to having one queue per queue functional purpose. Those purposes are exposed as QueueID enum:
```cpp
enum QueueID : std::uint32_t
{
    GRAPHICS_QUEUE, // Queue for rendering commands
    PRESENT_QUEUE,  // Queue for submitting swap chain images to present
    COMPUTE_QUEUE,  // Queue for compute commands
    TRANSFER_QUEUE, // Queue for data transfer commands
    NUM_QUEUES      // Max. amount of device queues     
};
```
Accordingly, VK::DeviceRequest structure contains an array Queues of size NUM_QUEUES and type QueueRequest:
```cpp
enum QueueRequest : std::int32_t
{
    QUEUE_DONT_CREATE    = -1,
    QUEUE_ANY_COMPATIBLE =  0,
    QUEUE_DEDICATED      =  1
};
```
Index in the Queues array of VK::DeviceRequest corresponds to QueueID value, and the value of the item means the following:
* QUEUE_DONT_CREATE: queue at this index should not be created, and its handle should be set to VK_NULL_HANDLE;
* QUEUE_ANY_COMPATIBLE: this queue is needed to be created, but it is not required to be distinct - if there is another queue which is capable of that task, it should be re-used (otherwise, creation of a distinct queue should be attempted). If the queue, after all, was not created, this would NOT mean error (for example, some mobile chips have not transfer-capable queues, while desktop chips mostly do - for the sake of robustness we should be able to carry on even if we failed to acquire transfer queue);
* QUEUE_DEDICATED: this queue is always distinct, no matter of other queues capabilities (if there is a compatible queue in the list, new queue will still be allocated). If, by any means, queue was not created, this would result in error.