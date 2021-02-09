## General

This is a quick guide for how to create packages of H3D API and
H3DViewer for different platforms using CPack.

## H3DViewer

### OSX Bundle

To package H3DViewer as a OSX bundle(.app) follow the following steps.

  - In CMake set GENERATE\_H3DVIEWER\_CPACK\_PROJECT to true.
  - Run configure
  - Set CPACK\_BINARY\_BUNDLE to true(set the reset of the
    CPACK\_BINARY\_\* variables to false unless you want to generate
    other packages as well)
  - Run configure.
  - If you want all the shared libraries used by H3DViewer included in
    the bundle you will have to modify the
    H3DViewer/build/OSXCPackLibraries.txt file to point to all the
    libraries you are using and set the
    H3DVIEWER\_CPACK\_INCLUDE\_LIBRARIES to true and run configure.
  - Update H3DViewer/build/Info.plist to latest information.
  - Run configure and generate.
  - Run make
  - Run make package.
  - A H3DViewer-?.?.?-Darwin.dmg should now have been generated
    containing the new bundle.
