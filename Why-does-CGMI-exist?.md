# Why does CGMI exist?
CGMI was developed for the RDK platform, specifically when RDK 1.3 was released.  We found the following weaknesses that the playback portion of RMF possessed.  Instead of completely re writing RMF ( and take the chance that Comcast would not accept the changes back to the mainline) we developed CGMI.

# RMF Short Comings
# # API Code Morph
* There is no "high-level" RMF code for an application to write to. RMF components are not modular.
*    While there are core functions that are the basis for each "plugin," for each input/output you'd like to support, a specific header must be included.
*     Each input/output must be compiled into the RMF library.  This presents problems for code maintenance and for a modular build systems.
* * When dealing with multiple products, different recipes will be needed for RMF instead of simply disabling certain components at the recipe level.
# # In Process Only
* The RMF code because of it's C++ templates and code inheritance and the lack of a high level API requires that the RMF be linked in and run in process with the application.  In most cases this is Webkit.
* In the use case where we use RMF to do DVR recordings if the application causes a crash this will cause gaps in the recordings.  
* In a truly robust implementation Webkit should be able to go down and restart and not cause an issue with current playback or recordings.
* In use cases where multiple processes will need to communicate with the media player, there appears to be no IPC to notify the processes what each other is doing.
Elementary GStreamer manipulation code.
* The code that controls the gstreamer components and links them is very introductory.  
* The gstreamer community has tools such as get-parse-launch that handle all the signaling of adding pads.
* Autoplugging is possible and should be used however it is not used at all and all pipelines and bins are manually put together.
* This is fine on handling 1 or 2 different containers or sources, however as your support for different media increase this becomes very limiting
* * IE adding HLS with vermatrix and or regular AES decryption.  
