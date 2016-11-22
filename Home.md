### 1 package.json文件里面不能写注释 否则会报错
### 2 PostCSS，我们使用PostCSS来为CSS代码自动添加适应不同浏览器的CSS前缀
### 3 Hot Module Replacement（HMR）也是webpack里很有用的一个插件，它允许你在修改组件代码后，自动刷新实时预览修改后的效果。
### 4 webpack优化插件
  * OccurenceOrderPlugin :为组件分配ID，通过这个插件webpack可以分析和优先考虑使用最多的模块，并为它们分配最小的ID
  * UglifyJsPlugin：压缩JS代码；
  * ExtractTextPlugin：分离CSS和JS文件，需要安装
OccurenceOrder 和 UglifyJS plugins 都是内置插件

### 5 webpack可以把一个哈希值添加到打包的文件名中，使用方法如下,添加特殊的字符串混合体（[name], [id] and [hash]）到输出文件名前

### 6 loader
看loaders的书写方式，test里面包含一个正则，包含需要匹配的文件，loaders是一个数组，包含要处理这些程序的loaders，这里我们用了css和style，注意loaders的处理顺序是从右到左的，这里就是先运行css-loader然后是style-loader.

### 7  处理图片和其他静态文件
它可以根据你的需求将一些图片自动转成base64编码的，为你减轻很多的网络请求。
{
        test: /\.(png|jpg)$/,
        loader: 'url?limit=40000'
      }

注意后面那个limit的参数，当你图片大小小于这个限制的时候，会自动启用base64编码图片。

### 8  问题解决：
webpackJsonp is not defined？
原因：是没有引入CommonsChunkPlugin生成了公共文件导致的
解决：
顺序一定得是这种：
<script type="text/javascript" src="init.js"></script>公共文件
<script type="text/javascript" src="bundle.js"></script>自己写的文件
