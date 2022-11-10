Welcome to the webman wiki!

This is webman with the following changes:

* added webman/console
* added yzh52521/webman-lock

- Getting Started Guide

  - [webmanwhat is](README.md)
  - [Programming Notes](attention.md)
  - [Q&A Community](help.md)

- Quick Start

  - [Install](install.md)
  - [directory structure](directory.md)
  - [Simple example](tutorial.md)

- Basic Features

  - [Request](request.md)
  - [Response](response.md)
  - [controller](controller.md)
  - [Routing](route.md)
  - [Middleware](middleware.md)
  - [view](view.md)
  - [Static File](static.md)
  - [sessionManage](session.md)
  - [Exception Handling](exception.md)
  - [log](log.md)
  - [Multi-application](multiapp.md)

- Database

  - [Quick Start](db/tutorial.md)
  - [Configure database](db/config.md)
  - [Query Constructor](db/queries.md)
  - [Model](db/model.md)
  - [Model association](db/relationships.md)
  - [Pagination](db/paginator.md)
  - [Database Migration](db/migration.md)
  - [Redis](db/redis.md)
  - [Cache](db/cache.md)
  - [MongoDB](db/mongo.md)
  - [ThinkORM](db/thinkorm.md)
  - [ThinkCache](db/thinkcache.md)
  - [Medoo](db/medoo.md)

- Message Queue
  - [RedisQueue](queue/redis.md)
  - [Stomp](queue/stomp.md)

- Common components
  - [Validator](components/validation.md)
  - [Pagination Components](components/paginator.md)
  - [Multi-language](components/translation.md)
  - [Image Processing](components/image.md)
  - [Captcha](components/captcha.md)
  - [EventEvent](components/event.md)
  - [envEnvironment variables component](components/env.md)
  - [CrontabTimed Tasks](components/crontab.md)
  - [ExcelForm](components/excel.md)
  - [microsoftSDK](components/wechat.md)
  - [PaymentSDK](components/payment.md)
  - [Casbin SDK](components/casbin.md)
  - [Unit test](components/unitest.md)
  - [Error Code Generation](components/generate_error_code.md)
- Plugins
  - [About Plugins](plugin.md)
  - [Basic Plugins](plugin/base.md)
  - [Application Plugin](plugin/app.md)
  - [Command Line](plugin/console.md)
  - [Plugin Marketplace](plugin/market.md)
  - [Submit base plugin](plugin/create.md)
- Advanced Advanced
  - [Custom Processes](process.md)
  - [Dependency Injection](di.md)
  - [AOP](aop.md)

- Unlinked
  - [casbin](casbin.md)
  - [pay](components/pay.md)
  - [others](db/others.md)
  - [event](event.md)
  - [Home](Home.md)
  - [push](plugin/push.md)
  - [require](require.md)
  - [what-can-do](what-can-do.md)

- Other
  - [Security](others/security.md)
  - [Custom Scripts](others/scripts.md)
  - [Custom404 500](others/custom-error-page.md)
  - [Upgrade method](others/upgrade.md)
  - [nginxProxy](others/nginx-proxy.md)
  - [pharpack](others/phar.md)
  - [Startup process](others/process.md)
  - [Lifecycle](others/lifecycle.md)
  - [memory leak](others/memory-leak.md)
  - [Business initialization](others/bootstrap.md)
  - [Autoload](others/autoload.md)
  - [Performance](others/performance.md)

- Upgrade
  - [1.4](upgrade/1-4.md)
- [Acknowledgements](thanks.md)


# webman/console docs

[use](https://www.workerman.net/plugin/1#%E4%BD%BF%E7%94%A8)
------------------------------------------------------------

**Instructions**\
`./webman 命令` or `php webman 命令`。\
E.g `./webman version` or `php webman version`

[Supported commands](https://www.workerman.net/plugin/1#%E6%94%AF%E6%8C%81%E7%9A%84%E5%91%BD%E4%BB%A4)
------------------------------------------------------------------------------------------------------

### [version](https://www.workerman.net/plugin/1#version)

**print webman version number**

### [route:list](https://www.workerman.net/plugin/1#route%3Alist)

**print the current routing configuration**

### [make:controller](https://www.workerman.net/plugin/1#make%3Acontroller)

**Create a controller file**\
E.g `./webman make:controller admin`will create a `app/controller/Admin.php`\
E.g `./webman make:controller api/user`will create a `app/api/controller/User.php`

### [make:model](https://www.workerman.net/plugin/1#make%3Amodel)

**Create a model file**\
E.g `./webman make:model admin`will create a `app/model/Admin.php`\
E.g `./webman make:model api/user`will create a `app/api/model/User.php`

### [make:middleware](https://www.workerman.net/plugin/1#make%3Amiddleware)

**Create a middleware file**\
E.g `./webman make:middleware Auth`will create a `app/middleware/Auth.php`

### [make:command](https://www.workerman.net/plugin/1#make%3Acommand)

**Create custom command file**\
E.g `./webman make:command db:config`will create a `app\command\DbConfigCommand.php`

### [plugin:create](https://www.workerman.net/plugin/1#plugin%3Acreate)

**Create a plugin project**\
E.g `./webman plugin:create foo/admin`will create `config/plugin/foo/admin` and `vendor/foo/admin`two directories\
See [Creating Plugins](https://www.workerman.net/doc/webman/plugin.html)

### [plugin:export](https://www.workerman.net/plugin/1#plugin%3Aexport)

**Export plugin project**\
E.g `./webman plugin:export foo/admin`\
See [Creating Plugins](https://www.workerman.net/doc/webman/plugin.html)

[custom command](https://www.workerman.net/plugin/1#%E8%87%AA%E5%AE%9A%E4%B9%89%E5%91%BD%E4%BB%A4)
--------------------------------------------------------------------------------------------------

Users can define their own commands, for example the following is the command to print the database configuration

-   implement `./webman make:command config:mysql`
-   Open `app/command/ConfigMySQLCommand.php`Modified as follows

```
<?php

namespace app\command;

use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Helper\Table;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;

class ConfigMySQLCommand extends Command
{
    protected static $defaultName = 'config:mysql';
    protected static $defaultDescription = '显示当前MySQL服务器配置';

    protected function execute(InputInterface $input, OutputInterface $output)
    {
        $output->writeln('MySQL配置信息如下：');
        $config = config('database');
        $headers = ['name', 'default', 'driver', 'host', 'port', 'database', 'username', 'password', 'unix_socket', 'charset', 'collation', 'prefix', 'strict', 'engine', 'schema', 'sslmode'];
        $rows = [];
        foreach ($config['connections'] as $name => $db_config) {
            $row = [];
            foreach ($headers as $key) {
                switch ($key) {
                    case 'name':
                        $row[] = $name;
                        break;
                    case 'default':
                        $row[] = $config['default'] == $name ? 'true' : 'false';
                        break;
                    default:
                        $row[] = $db_config[$key] ?? '';
                }
            }
            if ($config['default'] == $name) {
                array_unshift($rows, $row);
            } else {
                $rows[] = $row;
            }
        }
        $table = new Table($output);
        $table->setHeaders($headers);
        $table->setRows($rows);
        $table->render();
        return self::SUCCESS;
    }
}
```

[test](https://www.workerman.net/plugin/1#%E6%B5%8B%E8%AF%95)
-------------------------------------------------------------

command line run `php webman config:mysql`

The result is similar to the following:

```
+-------+---------+--------+-----------+------+----------+----------+----------+-------------+---------+-----------------+--------+--------+--------+--------+---------+
| name  | default | driver | host      | port | database | username | password | unix_socket | charset | collation       | prefix | strict | engine | schema | sslmode |
+-------+---------+--------+-----------+------+----------+----------+----------+-------------+---------+-----------------+--------+--------+--------+--------+---------+
| mysql | true    | mysql  | 127.0.0.1 | 3306 | mysql    | root     | ******   |             | utf8    | utf8_unicode_ci |        | 1      |        |        |         |
+-------+---------+--------+-----------+------+----------+----------+----------+-------------+---------+-----------------+--------+--------+--------+--------+---------+
```

[More information reference](https://www.workerman.net/plugin/1#%E6%9B%B4%E5%A4%9A%E8%B5%84%E6%96%99%E5%8F%82%E8%80%83)
-----------------------------------------------------------------------------------------------------------------------

[symfony/console docs](http://www.symfonychina.com/doc/current/components/console.html)


# yzh52521/webman-lock docs

[use](https://www.workerman.net/plugin/56#%E4%BD%BF%E7%94%A8)
-------------------------------------------------------------

```
<?php

namespace app\controller;

use yzh52521\WebmanLock\Locker;

class Cash {
    public function changeCash()
    {
        $lock = Locker::lock($key);
        if (!$lock->acquire()) {
            throw new \Exception('操作太频繁，请稍后再试');
        }
        try {
            // 修改用户金额
        } finally {
            $lock->release();
        }
        return 'ok';
    }
}
```

More operation reference: [symfony/lock ](https://symfony.com/doc/current/components/lock.html)documentation
