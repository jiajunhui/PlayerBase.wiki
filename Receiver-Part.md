# BaseReceiver
接收者基类，如果您需要一个非视图的组件，可继承自BaseReceiver。

## 方法释义
```java
//
void onReceiverBind();
//
void onReceiverUnBind();
//
GroupValue getGroupValue();
//
PlayerStateGetter getPlayerStateGetter();
//
void notifyReceiverEvent(int eventCode, Bundle bundle);
//
notifyReceiverPrivateEvent(String key, int eventCode, Bundle bundle);
//
Bundle onPrivateEvent(int eventCode, Bundle bundle);
//
Context getContext();
//
void onPlayerEvent(int eventCode, Bundle bundle);
//
void onErrorEvent(int eventCode, Bundle bundle);
//
void onReceiverEvent(int eventCode, Bundle bundle);
```

# BaseCover

# ReceiverGroup

# GroupValue

# StateGetter