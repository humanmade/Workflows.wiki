The `Workflow` object is the engine that ties together [`Event`](Event)s and [`Destination`](Destination)s. It is responsible for passing data between the `Event` and it's message tags and custom recipient handlers.

The `Workflow` object provides a fluent interface to chain configuration steps together.

## Static methods

### `register( string $id ) : Workflow`

Creates a `Workflow` instance that can be referenced using the same ID at a later point in the code.

```php
$workflow = Workflow::register( '<id>' );
```

### `get( string $id ) : Workflow | null`

Retrieve a `Workflow` by its `id`. Returns `null` if the `Workflow` does not exist.

```php
$workflow = Workflow::get( '<id>' );
```

### `remove( string $id ) : void`

Removes a `Workflow` by id, has no return value.

```php
Workflow::remove( '<id>' );
```

## Methods

### `when( string|array|callable|Event $event ) : Workflow`

This method sets the `Event` on the `Workflow` object. It can accept an `Event` in various forms, if anything other than an `Event` object is passed the value will be used to create a new `Event` object with the same `id` as the `Workflow`.

#### `string`

Treated as an existing action hook within WordPress such as `update_option_{$option}` or `publish_post`.

#### `array`

This is useful if you need to pre-process data returned by an action hook or control the priority and number of accepted arguments the action passes. The keys should be as below:

* **action**: _Required._ An action hook name.
* **callback**: _Optional._ A function to run on the action hook - any data returned here is passed to message tag callbacks, message actions and recipient handlers. If omitted the data passed by the `action` is passed on. In addition returning `null` will prevent the event from triggering.
* **priority**: _Optional._ Allows you to control the priority you listen to on the action hook. Default is 10.
* **accepted_args**: _Optional._ Number of args to expect from the action hook. Default is 1.

Below is a more complex example of pre-processing the action data, and number of args to accept:

```php
Workflow::register( 'archiving_live_post' )
  ->when( [
    'action'   => 'transition_post_status',
    'callback' => function ( $new_status, $old_status, WP_Post $post ) {
       if ( $new_status === 'archive' && $old_status === 'publish' ) {
         return $post; // Pass the post object to message tags & recipient handlers.
       }
       return null; // Stop event from firing.
    },
    'accepted_args' => 3,
  ] );
```

### `what( string|callable $subject, string|callable $text, array $actions = [] ) : Workflow`

This method allows you to directly modify the subject line and message text sent by the `Workflow`. This allows you to use the same `Event` to be used to send different messages to different places or people. The `$subject` and `$text` can either a string or a callable and work the same way:

#### `$subject` and `$text` as a `string`

This can be a static string eg. "X just happened.". If the `Workflow`'s `Event` object has message tags available they will be interpolated. For example, "%title% has just been published by %author%" where `%title%` and `%author%` are replaced by dynamic data from the `Event` action.

#### `$subject` and `$text` as a `callable`

This is an additional way of customising the final message using the data returned by the action hook. This can be useful if you don't want to create an `Event` object and would rather configure everything inline.

```php
Workflow::register()
  ->when( 'publish_post' )
  ->what( function ( $post_id ) { 
    return sprintf( '%s has just been published', get_the_title( $post_id ) );
  } );
```

#### `$actions`

This allows you to add message actions (follow up actions eg. "view post") without creating an `Event` object directly or adding some extra actions in certain situations. See the [`Event` object's `add_message_action()` method for more information](Event#add_message_action).

To pass actions via the `what()` method use the following syntax:

```php
Workflow::register()
  ->when( 'publish_post' )
  ->what(
    function ( $post_id ) { 
      return sprintf( '%s has just been published', get_the_title( $post_id ) );
    },
    '', // Empty message text
    // Message actions should be a keyed array of arrays defining the parameters 
    // passed to `Event()->add_message_action()` eg:
    [
      // Top level key is the action ID string
      'view_post' => [
        'text' => __( 'View post' ),
        'callback_or_url' => function ( $post_id ) {
          return get_the_permalink( $post_id );
        },
        'args' => function ( $post_id ) {
          return [
           'post_id' => $post_id,
          ];
        },
        'schema' => [
          'post_id' => 'intval',
        ]
      ]
    ]
  );
```

### `who( array|int|string|callable $who ) : Workflow`

This method dictates who (or what) receives the message. It can also take a few forms:

#### `array`

An array of any of the following: recipient handler IDs, user IDs, usernames, user roles, email addresses or callbacks.

#### `int`

A valid user ID.

#### `string`

Can be a recipient handler ID (see the [`Event` object's `add_recipient_handler` method](Event#add_recipient_handler), a username, user role or an email address associated with a WordPress user.

#### `callable`

If a callback is found it will be passed the arguments returned by the action hook. These are useful for determining recipients dynamically. For example:

```php
Workflow::register( 'post_has_been_published' )
  ->when( 'publish_post' )
  ->who( function ( $post_id ) {
    $post = get_post( $post_id );
    return $post->post_author;
  } );
```

### `where( string|Destination $destination ) : Workflow`

The final piece of the puzzle is where to send the messages, or process them.

#### `string`

If a string is passed it must be the ID of an existing `Destination` object. Built in `Destination`s are 'email', 'slack', and 'dashboard'.

#### `Destination`

A [`Destination`](Destination) object can be passed directly.