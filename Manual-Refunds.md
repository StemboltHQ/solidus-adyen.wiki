Some payments (Sofort directEbanking) are non-refundable from the Solidus admin. These payments **must** be refunded manually.

Sofort transactions can be cancelled up to 48 hours after the transaction has been made. This can be because of a number of reasons but the most common are lack of funds in the customer's account, customer removing funds before Sofort collects the funds from their bank account or going directly to their bank. For this reason you must wait 3 days after the creation date before attempting a refund.

Sofort refunds are implemented on Adyen's side as a bank transfer from the merchant to the customer. You will have to contact an Adyen customer representative in order to complete the refund.

To make this process a bit easier there a few features in the Solidus backend to help you.

####Example
Say I would like to refund order #R269288170.

First I would go to the order tab, and find the order.
![selecting order](http://imgur.com/Dkgn0Uu.png)
*Order #R269288170 pictured as the order in the third row*

If I go to look at order #R269288170's payments, I see that it has one payment, and where the payment action buttons for refund and cancel typically are there aren't any.
![order #R269288170's payments](http://imgur.com/9aEnfzK.png)

When I click on the link in the `identifier` column I can view the history of this payment. This page shows the history of the payment as a conversation between Adyen (on the left), and the Solidus store (on the right). Messages from Solidus are requests to modify the payment and messages from Adyen are responses to the request.

The first message from Solidus is just an acknowledgement that the payment has been authorized.
![payment was previously captured](http://i.imgur.com/Wf6InTr.png)

We can see that this was a directEbanking (Sofort) payment, which is nonrefundable from the admin, explaining why there was no cancel button on the previous page.

Now we go to order checkout, or shipment, page and click the `Cancel Order` button.
![clicking order's cancel button](http://i.imgur.com/Zu1pRH4.png)

After canceling the order the order state is `cancelled`, as we would expect, but that payment state is still `credit owed`! Also there is a big, alarming button instructing us that a "manual refund is required", more on that later. Let's go back to the payment to see what happened.

![order is cancelled, with credit due and manual refund required](http://i.imgur.com/ihYt0Sh.png)

The new notification lets us know that the refund couldn't be completed automatically and that we're going to have to do it ourselves.
![payment's logs show explanation](http://i.imgur.com/TiOdpCR.png)

At this point point we're going to have to get in contact with someone at Adyen to manually refund the payment. If we want to see all the payment's that are associated with this order that we're going to need to refund we can click on the the big red "manual refund required" button.

Clicking the button will take us from the store to Adyen and search for all payment's relating to this order (you'll probably have to log in first).
![clicking "manual refund required" button takes you to Adyen Customer area, showing all payments for the order](http://i.imgur.com/lr1zltl.png)
