struct pass
{
	VkFramebuffer pass_framebuffer;
	VkSemaphore pass_begin, pass_end;
	VkCommandBuffer commands;
	VkSubmitInfo &submitInfo;
	
	UpdateSubmitInfo();
}

struct viewport_pass
{
	pass passes[NUM_IMAGES];
}

VkSubmitInfo submissions[NUM_PASSES + 1];
...
viewport_pass.UpdateSubmitInfo(imgIndex);