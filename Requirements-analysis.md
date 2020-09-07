The following document is an analysis of the code on [last commit](https://github.com/raaaahman/notification-center/commit/af086175c661586f691947886a519f8b550a6f5d) against the version 1 of the [WP Notify requirements document](https://docs.google.com/document/d/1SoIaFqXkXiVzq5mizbZQafMfL36bD0WKj8iwYM823MI/)

## The notification model

![The WPNotify_BaseNotification class is composed of a WPNotify_RecipientCollection class, a WPNotify_BaseMessage class and a WPNotify_BaseSender class](images/notification_class.png)

The notification is implemented as a **composition** of three components:

- A collection of recipients, which will receive the notification
- A message to be displayed
- Information about the sender

### Uses cases application

The composition principle would be key for implementing our uses cases while **keeping code duplication** minimal as we could reuse behaviors from one notification type to another. 

![The different notification types are composed of two variations of recipients collection and messages types.](images/notification_implementations.png)

The example above shows how we could implement the `WPNotify_RecipientCollection` and `WPNotify_Message` interface only twice, and to compose our five uses cases by combining these two **separate behaviors**.

This would also ease the changes if our cases evolve during the project life-cycle.

### Requirements observations

- 5.1.A: Because the `WPNotify_Notification` interface extends both `JsonSerializable` and `WPNotify_JsonUnserializable` interfaces, we have a guarantee that any notification instance could be serialized.
- 5.1.B: The `Recipient` interface is implemented as a `RoleRecipient` and a `UserRecipient`, and a `CapabilityRecipient` could be implemented as well to validate 4.2 - Backend.B.
- 5.1.C: The `status` property is actually tied to the `WPNotify_Notification`. So we either have to duplicate a notification for each of its recipients, or store the status in the recipients instead.
- 5.1.D: This could be done by creating a persistence layer for recipients, but is out of the scope of this code. The sender information could be a factor to select these different notifications, but:
	+ It is [hardcoded](https://github.com/schlessera/notification-center/blob/af086175c661586f691947886a519f8b550a6f5d/includes/Factory.php#L43) in the current state of the code.
	+ It will require plugins and theme authors to play 'by-the-book' and registers their own senders.

## Two levels of API

5.3.A: The [draft for the (unimplemented) API](https://github.com/schlessera/notification-center/blob/master/docs/internal-api.md) defines a very easy to use interface for entry-level programmers:

```php
/**
 * @param int|string|array|WPNotify_Recipient $recipients can be a user ID, a role string, an array of user IDs or role strings, or an instance of an object implementing the WP_Notification_Recipient interface.
 * @param string|WPNotify_Message $message can be string or an instance of an object implementing the WP_Notification_Message interface.
 **/
wp_notify( $recipients, $message )
```

![The procedural API calls to the aggregate notification factory, that allows plugins to register their own notification factories](images/factory_class.png)

5.3.C: My guess is that this function is intended to use a `WPNotify_Factory` behind the scenes, or more precisely, the `WPNotify_AggregateFactory`, that may allow each plugin to registers its own `WPNotify_Factory` to tailor the notification creation to its needs, or just to identify its own notifications.

## Persistence

4.2 Backend C: The [WPNotify_NotificationRepository](https://github.com/schlessera/notification-center/blob/master/includes/persistence/NotificationRepository.php) defines an interface to implement the different persistence mechanism, although it not defined how it should interface with the rest of the code at the moment.
