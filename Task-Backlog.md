###Upload of data to GPU

General ideas: Uploading data which is not used yet (for example, vertex data for newly-loaded meshes), can be carried out out-of-sync with rendering (using a dedicated command queue).

WARNING! Staging buffer approach is valid only for devices with data transfer queue capability. Mobile hardware (like Adreno 418 or 530 GPUs) has none (means buffer mapping only)

Following steps should be taken on a separate thread:

1. Create and fill data buffers in main memory (write values to uniform structure or to vertices array);
2. Copy data into staging VkBuffer(s) (create/map/un-map);
3. Pre-bake data transfer command buffer;
4. Reset a fence for entire data transfer task;
5. Wait for fence; (rendering thread kicks in)
6. Destroy command buffer, staging buffer(s) and a fence

Now, on the rendering thread, within frame-rendering function:

1. If no data transfer task present, render as usual. Otherwise:
2. Submit transfer command buffer to transfer queue, specify fence to signal
3. Continue rendering (data is updated, cleanup is being taken care of)
