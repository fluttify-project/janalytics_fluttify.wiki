欢迎使用极光统计Flutter插件！如有未完善的内容，请参考[极光官方参考文档](https://docs.jiguang.cn/janalytics/guideline/intro/).

### 插件除了由Fluttify生成的原生接口绑定外，主要分为3个文件
- `janalytics.dart`: 极光统计核心类，所有的功能接口都在此文件中；
- `models.dart`: 存放所有的模型类；
- `page_analyzer.dart`: 页面自动分析类，传入`MaterialApp`的`navigatorObservers`参数中，可以自动对页面进行统计；