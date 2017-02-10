1. Create new swapchain (referencing old one, the old one can be deleted only after new one has been created)
1.1 Deleting old one implies: delete image views for old swapchain, then delete old swapchain itself
2. For every image in the new swapchain create image view
3. 