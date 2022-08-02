If you've been using Cooker 4 in your projects you will need to make some changes to your `/config/cooker.php` file in order to benefit from the new changes.

First, You will need to change the `silent` option at the top of your cooker config to this:
```
'silent' => false,
'notifications' => true,
'canSpeedyCook' => true,
```
This adds the new `notifications` option which denotes if you want to receive desktop notifications based on the outcome of your cook, The new `canSpeedyCook` option which denotes if Cooker can quickly build your files based on what has changed as well as the normal `silent` option which skips output to the terminal and desktop notifications.

Next, You will need to add the following to each oven you have in your config file:
```
'name' => 'Example File',
```
The field `Example File` can be altered as necessary and is used to refer in plain english to what the job means to you. For example, Frontend resources, Admin Javascript etc.

Finally add the following boolean to any oven running the `Genericmilk\Cooker\Ovens\Js` oven:
```
'toolbelt' => true
```
This denotes whether Cooker should import the new toolkit of tools into your generated javascript files giving you a quick overview of if the job ran in production etc.

When these have been carried out, You can run `php artisan cook` to verify that the upgrade has worked correctly. New `.speedy` index files will be created in the `/public/build` folder after upgrade which are used in the Speedy Cook process.