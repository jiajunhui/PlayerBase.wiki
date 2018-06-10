# 作用
**SuperContainer**内部承载了渲染视图**Render**、所有的**Receiver**组件**ReceiverGroup**、以及所有的事件生产者**EventProducer**组件**ProducerGroup**、以及**事件的分发（包含播放事件、错误事件、组件事件、Touch事件）**的分发等。

# 方法释义
```java
//
void setGestureEnable(boolean enable);

//
void setGestureScrollEnable(boolean enable);

//
void setRenderView(View view);

//
void dispatchPlayEvent(int eventCode, Bundle bundle);

//
void dispatchErrorEvent(int eventCode, Bundle bundle);

//
void setOnReceiverEventListener(OnReceiverEventListener onReceiverEventListener);

//
void addEventProducer(BaseEventProducer eventProducer);

//
boolean removeEventProducer(BaseEventProducer eventProducer);

//
void setReceiverGroup(ReceiverGroup receiverGroup);

//
void destroy();
```

