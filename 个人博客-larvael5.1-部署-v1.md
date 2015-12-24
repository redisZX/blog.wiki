这是个人博客的部署阶段，很多东西都在摸索阶段，收获也挺大的，下面这一段是收获的东西。
﻿一，环境需求
	Laravel 框架对系统环境有一些要求。当然，所有这些要求在 Laravel Homestead 虚拟机中都是预装好的：
- PHP >= 5.5.9 - OpenSSL PHP 扩展 - PDO PHP 扩展 - Mbstring PHP 扩展 - Tokenizer PHP 扩展
	1. Composer（Composer 中文）来管理其自身的依赖包。因此，在使用 Laravel 之前，请务必确保在你的机器上已经安装了 Composer 。
	   ubuntu15 安装 Composer
           首先使用  curl -sS https://getcomposer.org/installer | php 失败再使用readfile
           php -r "readfile('https://getcomposer.org/installer');" | php
           mv composer.phar /usr/local/bin/composer 全局安装

        1.将 .env.example 改成 .env 这里配置数据库 缓存 的配置信息，还可以自定义自己的常量
		APP_ENV=local
		APP_DEBUG=true
		APP_KEY=x7EotfOINfiLGCg6Dl29UY0mZYnyyFwb   //加密数据的key 如果通过Composer  Laravel 安装器安装的 会自动生成key

		DB_HOST=localhost
		DB_DATABASE=homestead
		DB_USERNAME=homestead
		DB_PASSWORD=secret

		CACHE_DRIVER=file
		SESSION_DRIVER=file
		QUEUE_DRIVER=sync

		MAIL_DRIVER=smtp
		MAIL_HOST=mailtrap.io
		MAIL_PORT=2525
		MAIL_USERNAME=null
		MAIL_PASSWORD=null
		MAIL_ENCRYPTION=null
		#url
		STATIC_URL=http://zhaoxin.com/ 自定义常量
	 	2.美化链接（url重写）
		  apache 
			Options +FollowSymLinks
			RewriteEngine On

			RewriteCond %{REQUEST_FILENAME} !-d
			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteRule ^ index.php [L]	
		nginx
			location / {
	    			try_files $uri $uri/ /index.php?$query_string;
			}

	 2.路由 app/Http/routes.php
		//分组将分为前台or 后台
	    a.	Route::group(['prefix'=>'Home', 'namespace' => 'Home'], function(){

		    Route::get('index', 'IndexController@index'); //首页控制器

		    Route::get('login', 'IndexController@login');//登录控制器

    			//Route::controller('index', 'IndexController');方法里必须指定get getIndex 首页 

		});

		//表示创建一个路由组
	    b.	Route::group(['prefix' => 'admin', 'namespace' => 'Admin'], function()
		{
  			Route::get('/', 'AdminHomeController@index');
		});

	    
	    c.Route::get('/move',function(){  ///usr/share/nginx/html/blog/app/Http/Middleware/VerifyCsrfToken.php   Csrf 拦截 CSRF (跨网站请求伪造) 攻击。
	       	   return 'cccc'
                })

            d.Route::match(['get', 'post'], '/move', function()  // move请求 get post 都支持。（match 支持 http多种请求方式）
	     {
    		return 'Hello World';
	     });


	    e.Route::any('foo', function()  //支持http 所有请求
	     {
    		return 'Hello World';
	     });
		
	    //路由支持带参数 ，并且进行限制
	    f. Route::get('user/{name?}', function($name = null)
	       {
    			return $name;
	       })	
	    g.使用条件限制数组
		Route::get('user/{id}/{name}', function($id, $name)
		{
		    //
		})
		->where(['id' => '[0-9]+', 'name' => '[a-z]+'])


	    /usr/share/nginx/html/blog/app/Providers/RouteServiceProvider.php 全局限制参数类型
	    
	    public function (Route $route){
	    	$router->pattern('id', '[0-9]+');  全局限制参数

	    }
	   h//取得参数取得路由参数
	   如果需要在路由外部取得其参数，使用 input 方法：
	   
三.如果命名空间一样可以使用相同的前缀
	
                        控制器

路由

最后得到参数 可以得到参数


1.action('已经命名方法') 可以得到命名的完整路径

使用controller 路由 必须指定方法 的请求方式



1.获取get POST 参数
   public function getIndex(Request $request)
        {
            $id = $request->get('id');
            return $id;


        }
2.分配模板数据
   return view('Home.Index.index',[
            'title'=>'我好想你。。。。。。。。。',

        ]);
3.建立自己的函数库和公共的函数类依赖与自己本地的库方法
php -r "readfile('https://getcomposer.org/installer');" | php
mv composer.phar /usr/local/bin/composer
1. 创建文件 app/helpers.php

<?php

// 示例函数
function foo() {
    return "foo";
}


2. 修改项目 composer.json
{
    ...

    "autoload": {
        "files": [
            "app/helpers.php"
        ]
    }
    ...
}

composer dump-autoload
然后就可以再自己的框架目录进行随意的使用自定义函数库了。



{
    "name": "laravel/laravel",
    "description": "The Laravel Framework.",
    "keywords": ["framework", "laravel"],
    "license": "MIT",
    "type": "project",
    "require": {
        "php": ">=5.5.9",
        "laravel/framework": "5.1.*"
    },
    "require-dev": {
        "fzaninotto/faker": "~1.4",
        "mockery/mockery": "0.9.*",
        "phpunit/phpunit": "~4.0",
        "phpspec/phpspec": "~2.1"
    },
    "autoload": {
        "classmap": [
            "database"
        ],
        "files" : [
            "app/Functions/common.func.php"  //简历自己的函数库
        ],
        "psr-4": {
            "App\\": "app/"
        }
    },
    "autoload-dev": {
        "classmap": [
            "tests/TestCase.php"
        ]
    },
    "scripts": {
        "post-install-cmd": [
            "php artisan clear-compiled",
            "php artisan optimize"
        ],
        "pre-update-cmd": [
            "php artisan clear-compiled"
        ],
        "post-update-cmd": [
            "php artisan optimize"
        ],
        "post-root-package-install": [
            "php -r \"copy('.env.example', '.env');\""
        ],
        "post-create-project-cmd": [
            "php artisan key:generate"
        ]
    },
    "config": {
        "preferred-install": "dist"
    }
}
