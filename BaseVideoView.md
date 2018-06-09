## 使用步骤示例
* 初始化BaseVideoView

BaseVideoView可以写到布局中
```java
<com.kk.taurus.playerbase.widget.BaseVideoView
        android:id="@+id/videoView"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        android:layout_margin="2dp"
        android:background="#000000"
        />
```
当然，也可以通过Java代码创建
```java
BaseVideoView videoView = new BaseVideoView(context);
```
* 为BaseVideoView设置一个ReceiverGroup（如果您只需要播放并不需要视图组件，可忽略此步骤）

```java
ReceiverGroup receiverGroup = new ReceiverGroup(groupValue);
receiverGroup.addReceiver(KEY_LOADING_COVER, new LoadingCover(context));
receiverGroup.addReceiver(KEY_CONTROLLER_COVER, new ControllerCover(context));
receiverGroup.addReceiver(KEY_GESTURE_COVER, new GestureCover(context));
receiverGroup.addReceiver(KEY_COMPLETE_COVER, new CompleteCover(context));
receiverGroup.addReceiver(KEY_ERROR_COVER, new ErrorCover(context));
videoView.setReceiverGroup(receiverGroup);
```
* 设置事件监听器、事件处理器（非必须，如果需要就设置）

```java
videoView.setOnPlayerEventListener(new OnPlayerEventListener() {
    @Override
    public void onPlayerEvent(int eventCode, Bundle bundle) {
        //...
    }
});
videoView.setOnReceiverEventListener(new OnReceiverEventListener() {
    @Override
    public void onReceiverEvent(int eventCode, Bundle bundle) {
        //...
    }
});
videoView.setOnErrorEventListener(new OnErrorEventListener() {
    @Override
    public void onErrorEvent(int eventCode, Bundle bundle) {
        //...
    }
});
videoView.setEventHandler(new OnVideoViewEventHandler(){
    @Override
    public void onAssistHandle(BaseVideoView assist, int eventCode, Bundle bundle) {
        super.onAssistHandle(assist, eventCode, bundle);
        //...
    }
});
```
* 设置数据提供者（非必须，如果需要就设置）

关于DataProvider，请参阅wiki中的DataProvider讲解。
```java
MonitorDataProvider dataProvider = new MonitorDataProvider();
videoView.setDataProvider(dataProvider);
```
* 设置数据启动播放

```java
videoView.setDataSource(new DataSource("http://url..."));
videoView.start();
//如果需要定点播放，请调用下面的方法并传入时间点（毫秒值）
//如下，从15秒处起播
videoView.start(15000);
```
* 暂停与恢复播放

```java
//暂停
videoView.pause();
//恢复
videoView.resume();
```
* 销毁播放器

```java
videoView.stopPlayback();
```
## 方法释义
```java
//获取到SuperContainer对象，对SuperContainer进行一些设置，关于SuperContainer见wiki中对其专门的讲解。
SuperContainer getSuperContainer();

```







