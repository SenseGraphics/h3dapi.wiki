## H3DAPI

H3DAPI depends on other libraries. Some of them are required for H3DAPI
to compile others are optional. The build system used by H3DAPI will
detect which libraries are installed on the system and only enable the
features that the system can support. For Windows most libraries are
included. Those missing must be downloaded, compiled and installed on
the system used if that feature is desired. H3DAPI also depends on the
libraries that HAPI use, see [ below](Dependencies#HAPI "wikilink") for
more information.

### Required Libraries

Without these H3DAPI will not build.

  - [GLEW](http://glew.sourceforge.net) - Extended OpenGL functions.
  - [OpenGL](http://www.opengl.org) - Installed on all systems. Used to
    render graphics.
  - [Pthreads](http://sources.redhat.com/pthreads-win32) - Included with
    Windows distribution, most probably installed on other systems.
  - [Freeglut](http://freeglut.sourceforge.net) - Could also use GLUT
    but Freeglut is a better choice. Must be compiled with -fexceptions
    as a compiler flag to allow c++ exceptions.

### Optional Libraries

Without these some features of H3DAPI will be disabled and some of the
distributed examples will not work.

  - [Xerces](http://xml.apache.org/xerces-c) - For parsing X3D-files.
  - [FTGL](https://sourceforge.net/projects/ftgl/) - For rendering fonts
    in OpenGL.
  - [OpenAL](https://www.openal.org/downloads/) - For sound in H3DAPI.
  - [libcurl](https://curl.haxx.se/libcurl/c/) - Used for handling urls.
  - [libaudiofile](http://www.68k.org/~michael/audiofile) - For reading
    sound files.
  - [libvorbis](http://xiph.org/downloads) - To read more sound files.
  - [libogg](http://xiph.org/downloads) - Ogg vorbis sound file support.
  - [Python](http://www.python.org) - For python scripting support.
  - [wxWidgets](http://www.wxwidgets.org) - Needed for H3DViewer.
  - [FreeImage](http://freeimage.sourceforge.net) - Used to read images.
  - [FreeType](http://www.freetype.org) - Used by text nodes.
  - [3dxware](http://www.3dconnexion.com) - Used to communication with
    3dxware devices. Used by SpaceWareSensorNode.
  - [Cg](http://developer.nvidia.com/object/cg_toolkit.html) - Shading
    language for NVIDIA.
  - [Oculus SDK (OVRsdk)](https://developer.oculus.com/downloads/) -
    Used to add support for oculus rift.
  - [Sixense SDK](https://www.sixense.com/platform/software/) - Used to
    support razer hydra.
  - [zlib](https://www.zlib.net) - To read packaged files
  - [nrrd](http://teem.sourceforge.net/nrrd/index.html) - Used to read
    files in the nrrd format.
  - [DICOM Toolkit](https://dicom.offis.de/dcmtk.php.en) - Used to read
    files in the DICOM format.
  - [OpenEXR](http://www.openexr.com) - Used to read files in the
    OpenEXR format.

## HAPI

HAPI depends on other libraries. Some of them are required for HAPI to
compile others are optional. The build system used by HAPI will detect
which libraries are installed on the system and only enable the features
that the system can support. For Windows most libraries are included.
Those missing must be downloaded, compiled and installed on the system
used if that feature is desired. Note that not all haptics libraries
does exists for all operating systems.

### Required Libraries

Without these HAPI will not build.

  - [Pthreads](http://sources.redhat.com/pthreads-win32) - Included with
    Windows distribution, most probably installed on other systems.

### Optional Libraries

Without these some features of HAPI will be disabled and some of the
distributed examples will not work.

  - [wxWidgets](http://www.wxwidgets.org) - Needed for the example
    HAPIDemo distributed with HAPI.
  - [OpenGL](http://www.opengl.org) - Installed on all systems. When
    using OpenGL for graphics rendering this feature should be on in
    HAPI to make programming easier. Needed for the example
    FeedbackBufferCollectorExample distributed with HAPI.
  - [Freeglut](http://freeglut.sourceforge.net) - Could also use GLUT
    but Freeglut is a better choice. Must be compiled with -fexceptions
    as a compiler flag to allow c++ exceptions. Used by the example
    FeedbackBufferCollectorExample distributed with HAPI.
  - [OpenHaptics](https://www.3dsystems.com/haptics-devices/openhaptics)
    - For support of devices from SensAble. Obtained through SensAble.
    OpenHaptics is not open source.
  - [DHD-API/DRD-API](http://www.forcedimension.com/products/sdk/overview)
    - For support of devices from ForceDimension. Obtained through
    ForceDimension.
