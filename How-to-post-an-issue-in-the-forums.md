#How to post an issue in the forums

Here you have some guidelines to post your issue in our [forum](http://ebizmarts.com/mailchimp-for-magento-support) in a way we can help you.

* Before creating an issue, please search the forum for a response for the same situation like yours.
* If you found something similar to your problem, please evaluate follow the same thread (this help other users to find solutions).
* Post your Magento and Mailchimp4Magento exact version (please don't say something like "the last", specify your exact versions).
* Let us know your extension configuration. The extension has a lot of options who changes the behavior, so is important to us know your configuration (please, attach an image of your configuration with your sensitive data protected) 
* Before post your issue enable both, the Magento general log and the Mailchimp4Magento extension log and take a look at the logs (the logs are in the var/log directory under your Magento root directory).
* Before post your issue take a look at your apache/nginx error logs (typically they are under /var/log directory). If your don't know where this files are, ask to your support team or server provider.
* Keep in mind, the logs are useful, try to attach it if your consider that would be useful.
* Take your time, explain deeply and clearly your issue. The more specific and explained you are, the more help we can give you. (please don't post something like a screenshot with the syncs statistics, or saying 'the sync doesn't work', this doesn't help us)
* If you have issues with the sync follow this steps:
 * open a ssh console
 * go to your magento root directory
 * then go to the directory var/log
 * on this directory you have files in the for xxxxxx.Request.log (if you has the Mailchimp4Magento log enabled). Where xxxxxx is an id of each Mailchimp batch.
 * if you don't know the id of your register with problems run `grep XXX *.Request.log`, where XXX is
    * ORD if you have issues with the orders
    * QUO if you have issues with the carts
    * PRO if you have issues with the products
    * CUS if you have issues with the customers
 * if know the id of your register with problems run `grep 'XXX.*YYY' *.Request.log`, where YYY is the id of your register and XXX is the same that above
 

