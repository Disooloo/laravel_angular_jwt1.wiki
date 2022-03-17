
<hr>

1. Инициализация проекта `Laravel new nameProject` если Laravel не установлен глобально пиши `composer create-project laravel/laravel nameProject`
2. Привязка к БД. Зайди в папку .env и заполни
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravelmigration
DB_USERNAME=root
DB_PASSWORD=
```
3. После успешного подключение к БД нужно сделать первую миграция `php artisan migrate`
> Laravel изначально создает 4 миграции `database/migrations` <br> 1 фабрику для user `database/factories` <br> 1 модель User `app/Models/User.php`
4. Создание миграции. `php artisan make:model Post -m`
> Обычное создание миграции  `php artisan make:migration create_flights_table` <br>
> Тут важно прописать Create_Название_table <br>
> Лучший вариант создание модели с миграцией `php artisan make:model Post -m` <br>
> Тут Создаем модель с флагом м. Можно использовать несколько флагов одновременно <br>
>  -м миграция <br> -f фабрика <br>
> Выглядеть будет так `php artisan make:model Post -mf` <br>
> Почитать по фабрикам можно <a href="https://habr.com/ru/post/645055/"> тут </a> <br>

```
В консоль должно написать. `При условии, что создали модель с миграцией`

Model created successfully.
Created Migration: 2022_03_17_202405_create_posts_table

```
5. Переходим в созданную миграцию `2022_03_17_202405_create_posts_table` `database/migrations` 

Код миграции выглядит так. Но нам нужна функция up()

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreatePostsTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('posts');
    }
}

```
6. Создадим пару таблиц 

$table->id(); // id со свойством автоинкремент. <br>

$table->timestamps(); // Тут лежит создание записи и последнее изменения <br>

$table->string('title'); // string помещает в себя текст до 255 симвалов. И если не передавать после ('title') нечего. То будет `required` <br>

()->nullable(); // разрешает получать null


```
  public function up()
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->text('description')->nullable();
            $table->boolean('isValid')->default(0);
            $table->integer('Like');
            $table->timestamps();
        });
    }
```

Для примера я создал еще одну миграцию с `catigories`

('title')->unique(); // Принимает только уникальное значение. 

$table->foreignId('post_id')->constrained()->onDelete('cascade'); // Ищет модель Post и в этой таблице id. Это нужно для связей (один к одному, один к многим, много к многим). 


```
 Schema::create('categories', function (Blueprint $table) {
            $table->id();
            $table->string('title')->unique();
            $table->foreignId('post_id')->constrained()->onDelete('cascade');
            $table->timestamps();
        });
```

7. Теперь можно прописать в терминале `php artisan migration`
8. Если перейти в phpMyAdmin можно увидеть созданные таблицы.
9. Еще предлагаю посмотреть Models `app/models/Post.php`

```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasFactory;
    
    protected $guarded = [];
    protected $fillable = ["title","description"];
}

```

> Я прописал protected <br>
> $guarded - Это черный список. Те таблицы которые туда написать. Они не будут запрещены к записи. <br>
> $fillable - Это белый список. Разрешенные к записи.

> Данная процедура нужна не всегда. Мне она понадобилась только когда писал <a href="https://laravel-livewire.com">LiveWire</a>

# Откат миграции

```
php artisan migrate:rollback // Откат последних действий
php artisan migrate:rollback --step=5 // На 5 действий назад 
php artisan migrate:fresh // перезаписать все миграции 
php artisan migrate // Провести миграцию
```
