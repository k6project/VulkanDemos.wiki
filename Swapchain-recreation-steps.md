1. Create new swapchain (referencing old one, the old one can be deleted only after new one has been created)
1.1 Deleting old one implies: delete image views for old swapchain, then delete old swapchain itself
2. For every image in the new swapchain create image view
3. Render passes can be kept, as surface format of the swapchain remains the same (although, if it did change, then passes need to be recreated)
4. Pipelines that have viewport as part of dynamic state, can be preserved
5. Primary command buffers need to be re-written, as viewport is set within command