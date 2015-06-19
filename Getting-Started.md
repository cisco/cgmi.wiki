The easiest way to get started with CGMI is to play around with the CLI application that comes with the CGMI source code.  This is the same CLI that we use internally to test and also run test / regression scripts on.  It can be linked directly to CGMI so that everything runs in single process mode or it can be linked to the cgmiClient.so file so that the CLI and the CGMI pipeline will each run in there own process.

Here is an example configure line to configure CGMI to build and link with the CLI in single process mode for gstreamer api 1.0

`configure --prefix=${PREFIX} --with-gstreamer-api=1.0 --enable-cli-noipc`

All the configure options are documented with `configure –help`

With the CLI running with the command:
`./cgmi_cli-1.0`  
can play all sorts of url’s.  Basically if gstreamer can play it on your implementation than CGMI can play it.  As an example you can choose a local file or a file from an http source:

## Play Content
`cgmi> play http://localhost/testfile.mp4`

or you can play something from youtube (an MP4 file ):

'cgmi> play' [http://r1---sn-5uaeznl6.googlevideo.com/videoplayback?key=yt5&upn=9XlvRog9kaY&mime=video/mp4&mm=31&mn=sn-5uaeznl6&nh=IgpwcjAxLmF0bDAxKgkxMjcuMC4wLjE&ipbits=0&ratebypass=yes&ms=au&mt=1434463869&mv=u&pl=22&expire=1434485742&signature=421C8F4005FEE806B06650647120E20717F05520.133B74D99FEC61F8006D35DD41225A446C67E84F&sparams=dur,id,ip,ipbits,itag,lmt,mime,mm,mn,ms,mv,nh,pl,ratebypass,source,upn,expire&ip=31.170.160.83&itag=18&lmt=1429509148753302&id=o-ADb5oEIyllLEwXXsn4Rh-pSz-RHHyRkLz36xVM-_fY2F&dur=801.622&sver=3&source=youtube&fexp=9407141,9408142,9408420,9408710,9408941,9413321,9413503,9414703,9415304,9415333,9415350,9415635,9416126,9416443&signature=&title=Lip-Sync-Battle-with-Will-Ferrell-Kevin-Hart-and-Jimmy-Fallon](http://r1---sn-5uaeznl6.googlevideo.com/videoplayback?key=yt5&upn=9XlvRog9kaY&mime=video/mp4&mm=31&mn=sn-5uaeznl6&nh=IgpwcjAxLmF0bDAxKgkxMjcuMC4wLjE&ipbits=0&ratebypass=yes&ms=au&mt=1434463869&mv=u&pl=22&expire=1434485742&signature=421C8F4005FEE806B06650647120E20717F05520.133B74D99FEC61F8006D35DD41225A446C67E84F&sparams=dur,id,ip,ipbits,itag,lmt,mime,mm,mn,ms,mv,nh,pl,ratebypass,source,upn,expire&ip=31.170.160.83&itag=18&lmt=1429509148753302&id=o-ADb5oEIyllLEwXXsn4Rh-pSz-RHHyRkLz36xVM-_fY2F&dur=801.622&sver=3&source=youtube&fexp=9407141,9408142,9408420,9408710,9408941,9413321,9413503,9414703,9415304,9415333,9415350,9415635,9416126,9416443&signature=&title=Lip-Sync-Battle-with-Will-Ferrell-Kevin-Hart-and-Jimmy-Fallon)

## Length of Media
Some additional features include the ability to get duration and to seek in the file by time.

`cgmi> getduration`
_Duration: 801.000000, SessionType: FIXED_

## Seek
To do a seek you can use the set position command:

`cgmi> setposition 30`

Setting position to 30.000000 (30)

Setting position to 30000001024.000000 (ns), pipeline state: 4

## Unloading the media
To unload the video just call the unload command 
`cgmi> unload`


## Quit the CLI
finally to quit the application type: quit
`cgmi> quit`
