# 作用
**SuperContainer**内部承载了渲染视图**Render**、所有的**Receiver**组件**ReceiverGroup**、以及所有的事件生产者**EventProducer**组件**ProducerGroup**、以及**事件的分发（包含播放事件、错误事件、组件事件、Touch事件）**的分发等。

**BaseVideoView**以及**RelationAssist**均有方法**getSuperContainer()**，能获取到**SuperContainer**的对象引用，如有需要可对其进行相关设置。

# 方法释义
```java
------------------------------------------------------------

//设置是否开启手势，默认开启
void setGestureEnable(boolean enable);

------------------------------------------------------------

//设置是否开启滑动手势，默认开启
void setGestureScrollEnable(boolean enable);

------------------------------------------------------------

//设置渲染视图
void setRenderView(View view);

------------------------------------------------------------

//分发播放事件
void dispatchPlayEvent(int eventCode, Bundle bundle);

------------------------------------------------------------

//分发错误事件
void dispatchErrorEvent(int eventCode, Bundle bundle);

------------------------------------------------------------

//设置组件事件监听器
void setOnReceiverEventListener(OnReceiverEventListener onReceiverEventListener);

------------------------------------------------------------

//添加一个事件生产者
void addEventProducer(BaseEventProducer eventProducer);

------------------------------------------------------------

//移除指定的事件生产者
boolean removeEventProducer(BaseEventProducer eventProducer);

------------------------------------------------------------

//设置一个接收者组
void setReceiverGroup(ReceiverGroup receiverGroup);

------------------------------------------------------------

//销毁SuperContainer
void destroy();

------------------------------------------------------------
```

