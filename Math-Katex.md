enable Katex in **theme** configuration

```yml
katex:
  enable: true
```

then install the plugin to your **hexo** project. (uninstall the old plugin)
```bash
npm un hexo-renderer-marked --save 
npm un hexo-renderer-kramed --save 
npm i hexo-renderer-markdown-it --save 
npm install katex @renbaoshuo/markdown-it-katex 
```

then enable the plugin `markdown-it-katex` in your **hexo** configuration
```yml 
markdown:
  plugins:
    - '@renbaoshuo/markdown-it-katex'
```