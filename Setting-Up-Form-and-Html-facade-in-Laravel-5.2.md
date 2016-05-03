<h1>Welcome to the laravel-Learners wiki!</h1>``

Here we are going to discuss about using forms and requests in Laravel 5.2

Inorder to Setup your Form and Html Facade in laravel 5.2

 1. Open Command Prompt
 2. go to your project example  <>  cd myProject <>`****************`
 3. type command   <> composer require illuminate/html <>
 4. Afterwards type command   <> composer require laravelcollective/html <>
 5. When composer gets updates successfully Open your laravel project on your text editor example sublimetext/webstorm
 6. Now go to your composer.json file and check your require field
    If it has 

        "illuminate/html": "^5.0",
        "laravelcollective/html": "5.2.*",

in your required field then move to next step 7 . otherwise add the above lines of code in you required field and in your command prompt run command    composer update

 7. After this move to 'config folder' then move to 'app.php'

 8.In app.php in your service providers ( providers=> ) add
   
  <> Collective\Html\HtmlServiceProvider::class, <>

 9.And in your aliases ('aliases' => )  add

  <> 'Html' => Collective\Html\HtmlFacade::class, 
   'Form' => Collective\Html\FormFacade::class, <>

 10.There you go.Now you can use forms , requests and fom facades in you laravel project.

   
 
