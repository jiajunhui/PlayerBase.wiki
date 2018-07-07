**BaseVideoView、WindowVideoView、RelationAssist、AVPlayer用哪个合适？**
* BaseVideoView用于最普通的播放，类似于系统的VideoView。
* WindowVideoView用于window模式的播放，VideoView的window形式。
* RelationAssist用于带有无缝切播功能的播放组件，比如列表切全屏、跨页面无缝续播等。
* AVPlayer单纯的解码器，适合用于音乐播放器。

**PlayerEvent、ReceiverEvent、ProducerEvent、GroupValue使用场景及使用技巧**
* PlayerEvent主要来自解码器的事件，DataProvider的事件也会在其中体现。
* ReceiverEvent均发自BaseReceiver的子类，用户自定义的Cover和Receiver发出的事件均为ReceiverEvent。
* ProducerEvent事件生产者（EventProducer）所发出的事件，比如框架内部的NetworkEventProducer。
* GroupValue一个带监听数据变更的共享数据池，用于Receiver组件间的数据通信。