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