There are four main states recognized by RAFT
* `Neutral`
* `Self Reporting`
* `Sensed Affect`
* `Confirmation`

These four states are controlled by `FeedbackStateController`, which contains the logic to switch between states when necessary. Each state is triggered for the reasons outlined below:

### `Neutral`
* initialization
* returned after `Confirmation` state (automatic by time)
* `Self Reporting` received 'Cancel' input (the user did not select an emotion to report)
* `Sensed Affect` did not receive input (the time limit for input expired)

### `Self Reporting`
* Interaction with `Neutral State`
* `Sensed Affect` received 'No' input (the sensed emotion was deemed incorrect by the user)

### `Sensed Affect`
* `FeedbackStateController` receives "information from the server" that a hypothesis was made

### `Confirmation`
* `Sensed Affect` received 'Yes' input (the sensed emotion was deemed correct by the user)
* `Self Reporting` received input from the user selecting their current affect