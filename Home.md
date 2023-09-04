## vue3-pdf-embed-lazy
 在vue-pdf-embed的基础上，增加了懒加载，初始化只渲染几页，极大的提高了pdf渲染的流畅度。 

## 用法
* 直接引入`import VuePdfEmbed from '@/components/vue-pdf-embed/src/index.js';`
* 其他同 vue-pdf-embed

## 实现
* 主要是用了vueuse 的useIntersectionObserver, 来判断当前哪个元素在视口内，然后加载哪页的canvas；

## 注意
* 需要配置pdf worker的路径，pdf.GlobalWorkerOptions.workerSrc = 'pdfjs-dist-res/pdf.worker.js';`
  (pdf.worker.js 是找pdf对应版本的pdf.worker.js的cdn文件，放在了 public/pdfjs-dist-res/pdf.worker.js)，可能会导致线上pdf不渲染





