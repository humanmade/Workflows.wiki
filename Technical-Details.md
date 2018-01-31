## Technical Implementation

A workflow should be definable in code but also through a user interface. In addition to this the code that handles answering the questions should be extensible so custom handlers can be added by developers.

The base plugin should be a lightweight framework and ship with thee most commonly required and useful hooks:

- When: Post status change
- What: Message text with placeholders
- Who: User selection, post author, or post assignee
- Where: Email, dashboard

### Defining a workflow as data

A workflow should be definable as a config that can be stored in the database or defined in code.

It might look like this:

```php
[
  ‘name’ => ‘Notify editors’,
  ‘when’ => ‘draft_to_pending’,
  ‘what’ => [
    ‘message’ => ‘%title% is ready to be published’,
    ‘actions’ => []
  ],
  ‘who’   => ‘editor’,
  ‘where’ => [ ‘email’, ‘slack’ ]
]
```

See the WorkFlow object docs for the available types. In order to make event listeners (when), actions (what), recipients (who) and destinations (where) more reusable and dynamic they should be able to be registered using a WorkFlow object.

Registered items will have the advantage of being able to define their UI and the options available for each stage of the workflow.
