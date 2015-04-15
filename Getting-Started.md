##Getting Started##

In this section we are going to see quick overview of Notifynder base components such as **Categories and Builder**.

####Quick Overview####

The first step to use Notifynder is to understand the easy responsibility of the **categories**.
The categories are like the `body` of the notification, they are `unique` by a name and they hold the actual `text` of the notification. Every notification must have a category attached to it, (they will make your notifications more organised).

So first step is to create your first category. While you are developing you'll probably want to have a short way to create one. Notifynder has an `artisan` command for it:

~~~
php artisan notifynder:create:category "name.category" "Text of your category"
~~~ 

Now your database is populated with a new category!

> **Tip:** I strongly suggest to `namespace` your categories if the amount of categories is higher then 10.
> That's because it will just help you to keep clean and organised your intention. Quick example: If i have
> X number of notifications that are targeting the user, then namespace it `user.follow` or `user.alert` etc...

##### Builder #####
The builder compose the array that Notifynder has to store in the database in a elegant and simple way.
It has a lots others beneficial such as it checks that the data passed to NotifynderSenders is appropriated or it decorate the data/array letting you avoid repeating values.
The builder methods can be accessible from the main Notifynder class.

> **Tip:** use always (except exceptional cases) the builder to store the notifications.