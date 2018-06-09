# BaseReceiver
接收者基类，如果您需要一个非视图的组件，可继承自BaseReceiver。

## 方法释义
```java
------------------------------------------------------------

//当Receiver被添加到ReceiverGroup时该方法会被调用。建议视图类中View的初始化在此方法中进行。
void onReceiverBind();

------------------------------------------------------------

//当Receiver被从ReceiverGroup中移除时调用。可以在此方法中进行一些释放、销毁操作等。
void onReceiverUnBind();

------------------------------------------------------------

//获取ReceiverGroup中的共享数据池。关于GroupValue，下文有讲解。
GroupValue getGroupValue();

------------------------------------------------------------

//获取播放状态获取器
PlayerStateGetter getPlayerStateGetter();

------------------------------------------------------------

//发送一个针对Receiver的事件，通过此方法发送的事件，所有Receiver都能收到。
void notifyReceiverEvent(int eventCode, Bundle bundle);

------------------------------------------------------------

//发送一个针对特定Receiver的事件，此方法发送的事件只有指定的Receiver能收到。
notifyReceiverPrivateEvent(String key, int eventCode, Bundle bundle);

------------------------------------------------------------

//收到的私有事件，即通过notifyReceiverPrivateEvent发送的事件。
Bundle onPrivateEvent(int eventCode, Bundle bundle);

------------------------------------------------------------

//获取上下文
Context getContext();

------------------------------------------------------------

//所有的播放器相关事件都会被回调到此方法中
void onPlayerEvent(int eventCode, Bundle bundle);

------------------------------------------------------------

//错误事件接收
void onErrorEvent(int eventCode, Bundle bundle);

------------------------------------------------------------

//非特定的Receiver事件都会被回调到此方法中
void onReceiverEvent(int eventCode, Bundle bundle);

------------------------------------------------------------
```

# BaseCover

# ReceiverGroup

# GroupValue

# StateGetter