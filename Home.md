## vue3-pdf-embed-lazy
 在vue-pdf-embed的基础上，增加了懒加载，初始化只渲染几页，极大的提高了pdf渲染的流畅度。 

## 用法
* 直接引入`import VuePdfEmbed from '@/components/vue-pdf-embed/src/index.js';`
* 其他同 vue-pdf-embed

## 实现
* 默认加载所有的外面一层div，内层canvas和textlayer 在滚动时会判断当前加载到哪个了，然后加载；
* 主要是用了vueuse 的useIntersectionObserver, 来判断当前哪个元素在视口内，然后加载哪页的canvas；

## 注意
* 需要配置pdf worker的路径，pdf.GlobalWorkerOptions.workerSrc = 'pdfjs-dist-res/pdf.worker.js';`
  (pdf.worker.js 是找pdf对应版本的pdf.worker.js的cdn文件，放在了 public/pdfjs-dist-res/pdf.worker.js)，可能会导致线上pdf不渲染

## 缺陷
* 在滚动指定页数的pdf时，可能导致页数显示不正确，在渲染完第一页时，给外层每个div加一个宽度、高度，要注意，每页的pdf宽度、高度是极有可能不一样的，有竖着的，横着的，在渲染完pdf时，要重新给外层div赋值一下宽度、高度（目前没加，需要的话，自己加一下）





