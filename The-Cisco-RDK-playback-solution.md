Cisco’s RDK solution does NOT use the RMF client to playback content. We exclusively use CGMI and in rare cases go directly to gstreamer elements.  At this time we leverage the open source plugin gst-dlna-src:

https://github.com/cisco/gst-plugin-dlnasrc

To playback content from a DLNA source but more importantly we use it to playback from the RDK server / RMF Streamer.  Even inside the box we still connect to the RMF streamer.
For playback of HLS content Live and VOD assests we use the cisco open source plugin gstHLS:

https://github.com/cisco/ciscohls

To playback from any additional source or container MOV, MKV, etc depends exclusively on the   gstreamer plugins that are installed on the box.  That being said adding new functionality only requires new plugins to be placed into the build no code work has to change because the pipeline is autoplugged.  This is the MAJOR difference between what CGMI offers and what RDK offers.  This allows quicker development and execution.
