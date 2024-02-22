**Est. Time: 3 mins - Difficulty: Easy**
***

Cooker 7 brings sweeping major changes to how scripts are compiled, embedded and rendered. In order to upgrade to Cooker 7 from Cooker 6, you will need to make these changes.

We've ranked these in order of most likely to impact working down to least likely to impact.

If you find you are having issues outside what is described here, please open a discussion on the repo and we'd be glad to point you in the right direction

***

### Cooker embed helper syntax change - Likelihood Of Impact: High
Cooker has now replaced the old syntax for embedding files on a blade file with a new Blade directive based approach.

For the sake of making it easy to see which views in your application are impacted, a new warning will show at the top of your application instead of the file being rendered, making it easy to see where your application needs work.

Please note this PHP style function will be totally removed in Cooker 8 in favour of the new directive approach.

To update this syntax, please replace instances of the following:
```
{!! cooker_helper('file') !!}
```
to the new syntax:
```
@cooker('file')
```
where `file` is the filename, so `app.js` or `app.css` if using the default namespace.

***

### Config changes - Likelihood of Impact: High
Cooker now requires new additions made to the `config/cooker.php` file in order to support the new functionality.

At the top of the config file, Add the following new parameters:
```
'autoRunIntelliPath' => env('COOKER_AUTO_RUN_INTELLI_PATH', true),
'frameworks' => [],
```

***

### Cooker cook command change - Likelihood of Impact: Low
Cooker has now changed the `php artisan` command for building resources in favour of a shorter structure.

The new syntax replaces:
```
php artisan cooker:cook
```
to the new syntax:
```
php artisan cook
```
with any arguments remaining the same. If you have any scripts in your IDE that fires this command on save, please make adjustments accordingly.