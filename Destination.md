Destinations in workflows process the list of users derived from the `Event` and handle dispatching notifications. Built in examples include email, dashboard and slack destinations.

You can create additional custom integrations by registering your own destinations.

Destination callbacks are run in a background process, as it's possible there may be a significant number of users to process.

**Note**: Users can opt out of receiving notifications for a destination via their profile page.

## Static Methods

### `register( string $id, callable $handler ) : Destination`

Creates and returns a `Destination` object instance that can be referenced later.

```php
$destination = Destination::register( '<id>', function ( array $recipients, array $message, array $ui_data ) {
  foreach ( $recipients as $recipient ) {
    wp_mail( $recipient->get( 'email' ), $message['subject'], $message['text'] );
  }
} );
```

### `get( string $id ) : Destination | null`

Retrieves a registered `Destination` object by its `id`.

```php
$event = Destination::get( '<id>' );
```

### `remove( string $id ) : void`

Removes a registered `Destination`.

```php
Destination::remove( '<id>' );
```

## Default Destinations
The following default destinations exist and are visible in the UI.

### `dashboard`
Sends a notification to the dashboard.

### `email`
Sends an email notification.

### `slack`
Sends a notification to Slack.

## Public Methods

### `set_handler( callable $handler ) : Destination`

An optional method to override the current destination handler.

### `add_ui( string | UI $ui ) : Destination`

Adds the destination to the admin UI. If using a string this should describe what the handler does succinctly, for example "Email".

### `get_ui() : UI`

Retrieves the `UI` object for the destination if one was added.

