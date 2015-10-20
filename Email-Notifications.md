## Email notifications

I found very easy to send **normal notification** and **email notifications** in one go.

Create a `sendWithEmail()` custom method, like following:

~~~php
use Fenos\Notifynder\Contracts\Sender;
use Fenos\Notifynder\Contracts\NotifynderSender;
use Illuminate\Mail\Mailer;

class EmailNotificationSender implements Sender
{

    protected $notifications;

    protected $mailer;

    public function __construct($notifications,Mailer $mailer) 
    {
        $this->notifications = $notifications;
        $this->mailer = $mailer;
    }

    public function send(NotifynderSender $sender)
    {
        $notificationSent = [];
        foreach($this->notifications as $notification) {
        	$notificationSent[] = $sender->sendOne($notification);
        }

        $this->sendEmails($notificationSent);
    }

    public function sendEmails($notificationsSent) {
    	foreach($notificationsSent as $notification) {

    		$view = 'emails.notification';
        	$user = $notification->receiver;
        	$data['user'] = $user;
        	$data['notification'] = $notification;

        	$this->mailer->send($view, $data, function($message) use ($user) {
                
                return $message->to($user->email)
                    ->subject('Email Notification');
            });
        }
    }
}
~~~

Let's register the **custom sender** we just created

`app/Providers/NotificationServiceProvider.php`

~~~php
public function boot() {

    Notifynder::extend('sendWithEmail', function($notifications,$app) {
         return new EmailNotificationSender($notifications,$app['mailer']);
    });
}
~~~

Now we are ready to notify our users with a internal notification and an email that will be delivered into their inbox.

Everywhere you wish to notify the users
~~~php
$users = User::all();
$this->notifynder->loop($users, function(NotifynderBuilder $builder, $user) {

       $builder->category('sayhello')
           ->from(1)
           ->to($user->id)
           ->url('http://localhost')
           ->extra(compact('period_day')); 

})->sendWithEmail();
~~~
