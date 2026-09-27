### Q: Are the w77* secure flash devices pin-compatible with standard flash?  
A: Yes. The w77* devices are designed to be drop-in replacement, which means compatability with both SPI pinout and standard flash commands.

### Q: How are the w77* devices programmed?  
A: The w77* devices are compatible with standard flash commands. This means that all the standard flash tools will be able to program the w77* devices. For example, flashrom ( [www.flashrom.org](http://www.flashrom.org/) ) which is one of the popular tools.

### Q: How are the w77* devices "secured"?  
A: The w77* devices initially function as standard flash devices. When a user requires security features, he enables the adequate security configurations. At this point the devices become secured and will function according to the configured security policies.  

### Q: I want to implement qlib callbacks on my specific platform. Where can I see examples for such implementation?  
A: Please see [spi-bridge](https://github.com/winbond-secure-flash/spi-bridge) repository. It implements spi callback interface in several ways over linux os.
