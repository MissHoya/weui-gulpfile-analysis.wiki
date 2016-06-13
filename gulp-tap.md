###最简单打通管道的方法
**作用:**
官方案例如下：
```
gulp.src("src/**/*.{coffee,js}")
    .pipe(tap(function(file, t) {
    	//path.extname获取文件的后缀名，即'.'之后
        if (path.extname(file.path) === '.coffee') {
            return t.through(coffee, []);
        }
    }))
    .pipe(gulp.dest('build'));
```
用gulp.src()遍历指定的那些文件，对文件进行操作