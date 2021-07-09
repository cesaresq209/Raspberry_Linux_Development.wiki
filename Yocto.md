**Roles:**
- Application Development
- Core Development (Operating System Image):
	- Kernel
	- Image Configuration
- BSP Development
- Build Engineer
- Test Engineer
- QA

**Tips:**
- Use Git as version control system.
- Use a pre-built toolchain that contains the software stack itself.
- Keep your cross-development toolchains updated.
- Keep the core system unchanged as much as possible and do your work in layers on top of the core system.
- Your system should have at least 50 Gbytes of free disk space for building images.

**Commands:**
- bitbake-layers create-layer "layer-name": Create a new layer with basic folder and recipe examples.
- IMAGE_INSTALL += " package ": Add packages into an image.
- IMAGE_INSTALL_append = " package" (Space before quote is required): Appends something to IMAGE_INSTALL
- IMAGE_FEATURES: Pre setup groups of settings and packages that can be installed in an image.

**Links**
- Quick Build: https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html 
- Create and Add Recipe: https://www.wolfssl.com/docs/yocto-openembedded-recipe-guide/
- Developer´s Screencast: https://vimeo.com/36450321 
- Development Tasks Manual: https://docs.yoctoproject.org/dev-manual/index.html
- Overview and Concepts Manual: https://docs.yoctoproject.org/overview-manual/index.html 
- BSP Developer´s Guide: https://docs.yoctoproject.org/bsp-guide/index.html 
- Presentations and Videos: https://www.yoctoproject.org/learn/presentation-videos/
- Transitioning to a custom environment for systems development: https://docs.yoctoproject.org/transitioning-to-a-custom-environment.html#transitioning-to-a-custom-environment-for-systems-development
- NXP Yocto Guide: https://www.nxp.com/docs/en/user-guide/IMXLXYOCTOUG.pdf 
- Yocto Repositories: https://git.yoctoproject.org/cgit/cgit.cgi/ 
- Layers:
    * Open Embedded: https://layers.openembedded.org/layerindex/branch/master/layers/
    * Yocto Compatible Layers: https://www.yoctoproject.org/software-overview/layers/
    * Yocto Project Layers: https://git.yoctoproject.org/cgit/cgit.cgi/