# -- Data Carving --
* Add a folder inside the output folder with the device name which will contains all device partitions 
(Completed)

# -- Data Acquisition --
prepare one iOS device image with the following content:
* call history
* sms history
* contact list
* calendar history
* some multimedia (photo, video)
* some social apps 
* googlemap

Useful links regarding iOS image preparation & file system:
* http://wenku.baidu.com/link?url=7dc8jNQiBZm9FFEecTTbkI70P2ZzIm0oArVLry4ROwIlNtczKgMpxTSOv9b-M-fxgwxdR6uPaaMXj3D1GrELAozpb4vXIdgdFAwEBxSf9s_
* http://bbs.intohard.com/thread-264778-1-1.html
* http://www.pcpop.com/doc/0/700/700011.shtml


# -- UI Design --
* automate UI layout 
* put side panel into plugin instead as part of the main window?? Some views may not need filter. Also it's easier to put filter together with the view in plugin.
* add progress bar to all process which requires waiting. eg: analyze, reading, writing ...
* change color scheme from black into normal
* Do Validation for UI and Backend for Unique Device Name and Valid Path Name
(Completed for Unique Device Name and Empty Fields. Valid Path Name have to go through carving stage before validation thus unable to do it during importing)

# -- Data Base --
* Include the device folder path in database and include get and set function.
(Completed)

# -- Plugin --
* more file viewer
  * .pdf
  * .sql
  * .gif
* more analyzer
  * googlemap analyzer
  * facebook analyzer
  * photo/audio/video analyzer
  * and more...
* HFSX extractor (after get the iOS image)
* Take into account of timezone in timestamp
* create separtate plugin interfaces for different types of plugins.

# -- Multi-platform --
* test software on Windows/Linux/Mac OS