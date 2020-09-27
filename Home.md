欢迎使用极光统计Flutter插件！

### 插件除了由Fluttify生成的原生接口绑定外，主要分为3个文件
- `janalytics.dart`: `AmapView`是主要的负责显示地图的widget。
- `models.dart`: `AmapController`会在地图创建完成的回调中传给dart端，此时可以通过调用`AmapController`来控制地图。
- `models.dart`: 存放所有与地图无直接联系的功能，比如说转换坐标。