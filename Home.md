Welcome to the Test_RequireJS wiki!


#BaseUrl 
The baseUrl is normally set to the same directory

##module ID
path
RequireJS will automatically add it when translating the module ID to a path. 

#data-main Entry Point
<!--when require.js loads it will inject another script tag
    (with async attribute) for scripts/main.js-->
<script data-main="scripts/main" src="scripts/require.js"></script>

This means that you cannot assume that the load and execution of your data-main script will finish prior to other scripts referenced later in the same page.

data-mainが終わるまで次のスプリクトは読まれないよー。

#config()
requirejs.config({
    //By default load any module IDs from js/lib
    baseUrl: 'js/lib',//ライブラリと、your app code 分けてたほうが楽じゃね？ということ。。。
    //except, if the module ID starts with "app",
    //load it from the js/app directory. paths
    //config is relative to the baseUrl, and
    //never includes a ".js" extension since
    //the paths config could be for a directory.
    paths: {
        app: '../app'
    }
});

 