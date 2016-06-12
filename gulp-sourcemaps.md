##[gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps)
**作用：**
在将文件压缩、合并等操作之后，调试看到的是编译后的代码，会导致无法和源码位置对应，不利于我们的调试。此插件会生成一个.map文件，文件底部会有`/*# sourceMappingURL=maps/filename.css.map */`，为了方便在调试的时候，会直接显示映射的源码，而不是编译后的代码。<br>
所有能由gulp-sourcemaps支持的[插件](https://github.com/floridoo/gulp-sourcemaps/wiki/Plugins-with-gulp-sourcemaps-support)都在sourcemaps.init()和sourcemaps.write()之间
```
gulp.task('javascript', function() {
  gulp.src('src/**/*.js')
    .pipe(sourcemaps.init())
      .pipe(plugin1())
      .pipe(plugin2())
    .pipe(sourcemaps.write())
    .pipe(gulp.dest('dist'));
});
```