Welcome to the Test_RequireJS wiki!


#BaseUrl 
The baseUrl is normally set to the same directory


#data-main Entry Point
<!--when require.js loads it will inject another script tag
    (with async attribute) for scripts/main.js-->
<script data-main="scripts/main" src="scripts/require.js"></script>

This means that you cannot assume that the load and execution of your data-main script will finish prior to other scripts referenced later in the same page.

data-mainが終わるまで次のスプリクトは読まれないよー。

 